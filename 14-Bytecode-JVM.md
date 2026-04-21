# Bytecode: Arquitetura da JVM

- Representação intermédia: entre código-fonte e código nativo (linguagem de máquina, _e.g._ x86).
- Diferenças relativamente à linguagem de máquina:
    - Não usa registos;
    - _Type safety_: algumas operações devem ser realizadas sobre valores de tipos compatíveis.
    - Tem funcionalidades orientadas a objeto.
- Bytecode é formado por OpCode + argumentos (ou operandos).
    - Opcode é representado por um byte: por isso o nome "bytecode".
    - Argumentos podem ser:
        - Estáticos: fixos, diretamente no _.class_.
        - Dinâmicos: argumento é obtido do _Evaluation Stack_.
- Documentação: [Especificação da JVM](https://docs.oracle.com/javase/specs/jvms/se23/jvms23.pdf) (_Java SE 23 Edition_).

## A. Subsistema _Class Loader_

- **Carregamento**:
    - O _Class Loader_ carrega ficheiros _.class_ (que contêm bytecode) para a memória.
    - Existem três tipos de carregadores de classe: _Bootstrap_, _Extension_ e _Application_.
    - Carregam classes fundamentais do Java (_Bootstrap_), classes extensões do Java e classes da aplicação.
- **Vinculação** (_linking_):
    - Verificação: garante que o bytecode é compatível e seguro.
      - _e.g._, regras sintáticas de código-fonte, estouro de pilha, violação de memória.
    - Preparação: aloca memória para variáveis estáticas e as inicializa com valores padrão 
      - _e.g._, `0`, `0.0`, `false`, `null`.
    - Resolução: substitui referências simbólicas por referências diretas na memória.
      - _e.g._, nome de classe é substituído pelo ponteiro na memória.
- **Inicialização**:
    - Atribui valores iniciais às variáveis estáticas e executa blocos de inicialização estáticos.


## B. Áreas de Dados em Tempo de Execução

- A JVM define várias áreas de dados utilizadas durante a execução de um programa.
- Algumas destas áreas de dados são criadas no arranque da JVM e são destruídas apenas quando ela termina.
- Outras áreas de dados são por thread (_per-thread_).
    - As áreas de dados por thread são criadas quando um thread é criado e destruídas quando o thread termina.
1. **Registos PC** (_per-thread_):
    - Cada thread tem a seu próprio registo PC (_program counter_), que rastreia a instrução atual.
2. **Pilhas JVM** - JVM _Stacks_ (_per-thread_):
    - Cada _thread_ tem a sua própria pilha, que armazena _frames_ de pilha.
    - Um _frame_ de pilha é a estrutura de dados que compõe cada elemento da pilha JVM.
    - Pilha é LIFO (_Last-in First-out_) com operações básicas de _push_ (empilhar) e _pop_ (desempilhar).
3. **_Heap_**:
    - Armazena objetos e as suas variáveis de instância.
        - Quando a palavra reservada `new` é usada no código, por exemplo.
        - O objeto é armazenado na heap e uma referência a ele é armazenada na pilha JVM.
    - É partilhada por todos os _threads_.
    - É gerida pelo _Garbage Collector_.
4. **Área de Método**:
    - Armazena metadados de classe (e.g., nome totalmente qualificado, modificadores de acesso), variáveis estáticas e código de método (bytecode).
    - Partilhada por todos os _threads_.
    - Aloca o **_Runtime Constant Pool_**: uma tabela para encontrar nomes de classes, métodos, campos e constantes literais durante a execução.
5. **Pilhas de Método Nativo** (_per-thread_):
    - Semelhante às pilhas da JVM, mas para métodos nativos (escritos em outras linguagens, como C e C++).
        - Também chamado de _C Stack_.
    - Cada _thread_ tem a sua pilha de método nativo.

### _Frames_ de Pilha da JVM

- Um _frame_ é alocado a partir da pilha JVM do _thread_ que o cria.
- Um _frame_ é utilizado para:
    - armazenar dados e resultados parciais,
    - executar as ligações dinâmicas (_dynamic linking_),
    - retornar valores para os métodos,
    - despachar exceções.
- **Um novo _frame_ é criado cada vez que um método é invocado**.
- Um frame é destruído quando a invocação do método é concluída.
    - Quer seja de forma normal ou abrupta (gera uma exceção não detetada).
- Cada _frame_ contém:
    - o seu próprio conjunto de **variáveis locais**,
    - a sua própria _**Evaluation Stack**_ (ou _Operand Stack_),
    - uma **referência ao _Runtime Constant Pool_** da classe do método atual.

### Resumo Geral das Áreas de Dados em Tempo de Execução

![Imagem SVG que mostra as áreas de dados em tempo de execução da JVM.](./images/jvm-memory-areas.svg)

### Exemplo de Código

- A seguir, um exemplo prático de código para ilustrar o que vai em cada área de dados da JVM durante a execução de um método específico.

```kotlin
class LampSmart(val room: String, private val powerWatts: Int = 10) {
    private var isOn = false
    private var intensity = 0 // 0 to 100
    private var lastUseTimestamp = 0L

    companion object {
        const val OPERANTION_MODE = "Eco-Friendly"
        var totalConsumptionWatts = 0
    }

    fun on(level: Int): Int {

        this.isOn = true
        this.intensity = if (level > 100) 100 else level
        totalConsumptionWatts += (powerWatts * (intensity / 100.0)).toInt()
        
        this.lastUseTimestamp = System.currentTimeMillis()

        return intensity
    }
}

fun main() {
    val lampKitchen = LampSmart("Kitchen", 15)  // Specific power
    val lampBedroom = LampSmart("Bedroom")      // Default power: 10W

    lampKitchen.on(80)
}
```

- Assumindo o momento em que `lampKitchen.on(80)` está a ser processado:

| Área de Dados                    | Subcategoria            | Exemplo Prático do Código                                                                                                     |
|----------------------------------|-------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| Heap                             | Objetos (Instâncias)    | Os dados das instâncias `lampKitchen` e `lampBedroom`.                                                                        |
|                                  | Atributos de Instância  | Os valores específicos de cada objeto: `room`, `powerWatts`, `isOn`, `intensity` e `lastUseTimestamp`.                        |
| Frame de Pilha JVM (Método `on`) | Variáveis Locais        | `this` (referência ao objeto no Heap), `level`.                                                                               |
|                                  | Valor de Retorno        | O valor final de `intensity`.                                                                                                 |
|                                  | Evaluation Stack        | Onde ocorrem os cálculos: _e.g._: empilhar `powerWatts` e `intensity`, dividir por 100.0, multiplicar.                        |
| Área de Método                   | Metadados               | Informações da classe, superclasse (`Any`), e a lista de métodos disponíveis (classe e supertipos), modificadores.            |
|                                  | Campos (_Fields_)       | Definições de tipo: `isOn` é Boolean, `powerWatts` é Int, etc.                                                                |
|                                  | Variáveis Estáticas     | `totalConsumptionWatts`                                                                                                       |
|                                  | _Runtime Constant Pool_ | a string `"Eco-Friendly"`, literais como `100.0`, e nomes de métodos, campos e classes usadas no método.                      |
|                                  | Bytecode                | As instruções compiladas de `on(nivel: Int)` em bytecode.                                                                     |
| Pilha de Método Nativo           | Código Nativo           | O estado da thread enquanto executa `System.currentTimeMillis()`, que faz uma chamada direta ao relógio do Sistema Operativo. |

## C. _Execution Engine_

- Formado por 3 componentes:
    - **Interpretador**:
        - Lê e executa bytecode linha por linha.
        - Mais lento, mas rápido para código executado poucas vezes.
    - **Compilador JIT**:
        - Compila bytecode frequentemente executado em código nativo.
        - Melhora o desempenho para código executado repetidamente.
    - **_Garbage Collector_**:
        - Libera automaticamente a memória ocupada por objetos sem referência.
        - Ajuda a prevenir vazamentos de memória.

## D. Interface de Método Nativo - JNI (_Java Native Interface_)

- Permite que o código Java chame e seja chamado por bibliotecas e aplicações nativas.
- Usado para acessar recursos específicos do sistema operativo.

## E. Resumo do Fluxo de Execução

1. O Class Loader carrega o bytecode (_.class_) para a memória.
2. O bytecode é verificado, preparado e resolvido.
3. A JVM executa o bytecode usando o interpretador ou o compilador JIT.
   - É neste momento que todas (ou a maioria) as áreas de dados apresentadas são utilizadas.
4. O _Garbage Collector_ gerencia a memória do _Heap_ enquanto o programa corre.
5. O JNI permite a interação com código nativo, se necessário.

