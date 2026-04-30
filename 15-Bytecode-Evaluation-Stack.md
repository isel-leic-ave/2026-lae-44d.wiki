# Bytecode: _Evaluation Stack_ 

- _Evaluation Stack_ faz parte do _frame_ de execução na Pilha JVM.
  - O _frame_ diz respeito ao método em execução.
- _Evaluation Stack_ é a pilha de execução do bytecode dum método.
  - Tem acesso às variáveis locais, a _constant pool_, objetos na _heap_, a outros frames na pilha através do retorno, ...
- A ferramenta `javap` nos permite analisar o **bytecode** dum método.
  - Além de metadados e outras informações relevantes para a execução na JVM (conforme já visto em aulas passadas).

## Análise do Bytecode com javap

- Com o comando `javap -v -p pt.isel.SimpleClassKt`, pode-se ver as informações adicionais do bytecode.
    - O argumento `-v` indica _verbose_, para mostrar informações adicionais;
    - O argumento `-p` indica _private_, para mostrar informações de todos os membros, incluindo os privados.
- Informações que podem ser vistas:
    - _Runtime Constant Pool_ de uma classe;
    - Códigos (em bytecode) dos métodos de uma classe;
    - Campos da classe;
    - Variáveis locais de um método;
    - Tamanho máximo do _Evaluation Stack_.
- Considere o seguinte código em Kotlin:
    ```kotlin
    package pt.isel
    
    class SimpleClassKt {
        fun sayHello() {
            println("Hello")
        }
    }
    ```

### Constant Pool

- Contém constantes necessárias para correr o código.
    - Ajudam a reduzir a redundância no código.
    - _e.g._, nomes qualificados de classes, métodos e campos usados na classe, strings dos códigos dos métodos.
- Saída do `javap -v pt.isel.SimpleClass` (parte do _Constant Pool_):
```text
Constant pool:
   #1 = Utf8               pt/isel/SimpleClass
   #2 = Class              #1             // pt/isel/SimpleClass
   #3 = Utf8               java/lang/Object
   #4 = Class              #3             // java/lang/Object
   #5 = Utf8               <init>
   #6 = Utf8               ()V
   #7 = NameAndType        #5:#6          // "<init>":()V
   #8 = Methodref          #4.#7          // java/lang/Object."<init>":()V
   #9 = Utf8               this
  #10 = Utf8               Lpt/isel/SimpleClass;
  #11 = Utf8               sayHello
  #12 = Utf8               Hello
  #13 = String             #12            // Hello
  #14 = Utf8               java/lang/System
  #15 = Class              #14            // java/lang/System
  #16 = Utf8               out
  #17 = Utf8               Ljava/io/PrintStream;
  #18 = NameAndType        #16:#17        // out:Ljava/io/PrintStream;
  #19 = Fieldref           #15.#18        // java/lang/System.out:Ljava/io/PrintStream;
  #20 = Utf8               java/io/PrintStream
  #21 = Class              #20            // java/io/PrintStream
  #22 = Utf8               println
  #23 = Utf8               (Ljava/lang/Object;)V
  #24 = NameAndType        #22:#23        // println:(Ljava/lang/Object;)V
  #25 = Methodref          #21.#24        // java/io/PrintStream.println:(Ljava/lang/Object;)V
```

- `#n` é a referência numérica.
- Algumas possíveis entradas são:

| Nome                 | Descrição                                                                                   |
|----------------------|---------------------------------------------------------------------------------------------|
| `Utf8`               | Um fluxo de bytes na codificação UTF8 de caracteres                                         |
| `NameAndType`        | Descreve um par nome e tipo, separados por dois pontos `:`.                                 |
| `Class`              | Nome completo da classe.                                                                    |
| `Fieldref`           | Define um campo através do par `Class` e `NameType`, separados por ponto.                   |
| `Methodref`          | Define um método através do par `Class` e `NameType`, separados por ponto.                  |
| `InterfaceMethodref` | Define um método de uma interface através do par `Class` e `NameType`, separados por ponto. |
| `String`             | Uma constante string. Refere-se a uma entrada `Utf8` que contém caracteres.                 |
| `Integer`            | Uma constante inteira de 4 bytes.                                                           |
| `Float`              | Uma constante em ponto flutuante de 4 bytes.                                                |
| `Long`               | Uma constante inteira de 8 bytes.                                                           |
| `Double`             | Uma constante em ponto flutuante com precisão dupla de 8 bytes.                             |

### Descritores de Tipos

| Descritor     | Tipo                                                       |
|---------------|------------------------------------------------------------|
| B             | Byte                                                       |
| C             | Char                                                       |
| D             | Double                                                     |
| F             | Float                                                      |
| I             | Int                                                        |
| J             | Long                                                       |
| L<type name>; | Tipo referência (_e.g._, `Ljava/lang/String;` para String) |
| S             | Short                                                      |
| V             | Void                                                       |
| Z             | Boolean                                                    |
| [             | Array-of                                                   |

### Campos

- Considere a seguinte classe `Point.kt`:
    ```kotlin
    package pt.isel
  
    class Point(val x: Double, val y: Double) {
        fun getDistance(p: Point): Double {
            return (Math.sqrt(Math.pow(p.x - x, 2.0) + Math.pow(p.y - y, 2.0)))
        }
    }
    ```
- Os campos da classe são apresentados da seguinte forma pelo comando `javap -v -p pt.isel.Point`:
    ```text
      private final double x;
        descriptor: D
        flags: (0x0012) ACC_PRIVATE, ACC_FINAL
    
      private final double y;
        descriptor: D
        flags: (0x0012) ACC_PRIVATE, ACC_FINAL
    ```
- O descritor corresponde a `D` (Double), o tipo de cada campo.
- As _flags_ são metadados que indicam a acessibilidade dos campos.

### Código do Método

- São listados os bytecodes dos códigos de todos os métodos, incluindo os construtores.
- O código do método `sayHello()`:
```text
  public final void sayHello();
    descriptor: ()V
    flags: (0x0011) ACC_PUBLIC, ACC_FINAL
    Code:
      stack=2, locals=1, args_size=1
         0: ldc           #13                 // String Hello
         2: getstatic     #19                 // Field java/lang/System.out:Ljava/io/PrintStream;
         5: swap
         6: invokevirtual #25                 // Method java/io/PrintStream.println:(Ljava/lang/Object;)V
         9: return
      LineNumberTable:
        line 5: 0
        line 6: 9
```
- Descritor `()V` indica que método não recebe nenhum parâmetro (`()`) e retorna _void_ (`V`).
- Tem o _Evaluation Stack_ de tamanho máximo 2 (`stack=2`).
- Apenas uma variável local (`locals=1`), que é o `this`, e é também o argumento do método (`args_size=1`).
    - Os argumentos são variáveis locais.
    - Logo, _locals_ sempre será _args_size_ mais algum valor.
- `LineNumberTable` é para propósito de _debug_.
    - Faz a correspondência entre as linhas do código-fonte e as linhas do bytecode.
    - Por exemplo, linha 5 do código-fonte corresponde à linha 0 do bytecode.
    - Por exemplo, linha 6 do código-fonte corresponde à linha 9 do bytecode (o retorno _Void_).

- Para a classe `Point.class`, podemos analisar o bytecode do construtor:
```text
  public pt.isel.Point(double, double);
    descriptor: (DD)V
    flags: (0x0001) ACC_PUBLIC
    Code:
      stack=3, locals=5, args_size=3
         0: aload_0
         1: invokespecial #9                  // Method java/lang/Object."<init>":()V
         4: aload_0
         5: dload_1
         6: putfield      #13                 // Field x:D
         9: aload_0
        10: dload_3
        11: putfield      #16                 // Field y:D
        14: return
      LineNumberTable:
        line 3: 0
```
- `locals=5`: são 5 variáveis locais, `this`, `x`, `y` (campos), `x`, `y` (parâmetros do construtor).
- `args_size=3`: `this`, `x`, `y` (parâmetros do construtor).
- `stack=3`: o construtor tem o _Evaluation Stack_ de tamanho máximo 3.

### Variáveis Locais

- Tabela de variáveis locais: cada variável é armazenada num _slot_.
```text
      LocalVariableTable:
        Start  Length  Slot  Name   Signature
            0      15     0  this   Lpt/isel/Point;
            0      15     1     x   D
            0      15     3     y   D
```
- "Name": nome da variável local;
- "Signature": descritor do tipo;
- "Slot": local de armazenamento da variável local;
    - `this` está sempre no _slot_ 0.
- "Start" e "Length": correspondem ao escopo das instruções do bytecode da variável local;
    - No exemplo, `this` está no escopo da instrução de bytes 0 a 14 (tamanho 15) do bytecode.

## _Evaluation Stack_

- É a pilha de execução de um método.
- Os elementos da pilha correspondem a valores de constantes, variáveis ou campos das instruções do bytecode.
- A pilha é LIFO.
- Note que a _Evaluation Stack_ **não** é o mesmo que a _JVM Stack_.
    - _JVM Stack_ é a pilha de métodos cujo elemento é um _frame_.
    - Cada _frame_ contém uma _Evaluation Stack_.
- Operações realizadas na _Evaluation Stack_: `[out1, ..., outN] → [in1, ..., inM]`
    1) Desempilha `out1, ..., outN` (`N` pode ser 0, _i.e._, não há valores a desempilhar);
    2) Realiza operação (sobre tipicamente os valores desempilhados);
    3) Empilha `in1, ..., inM` (`M` pode ser 0, _i.e._, não há valores a empilhar);
- Exemplo 1:
    - opcode: `add`
    - Stack: `[val1, val2] → [res]`
    - Descrição: desempilha `val1` e `val2`, realiza a soma entre `val1` e `val2`, empilha o resultado `res` da soma.
- Exemplo 2:
    - opcode: `dup`
    - Stack: `[refObj] → [refObj, refObj]`
    - Descrição: desempilha `refObj` e empilha `refObj` duas vezes.
- Exemplo de códigos com base no ficheiro [week10/code-for-bytecode-samples/Samples.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week10/code-for-bytecode-samples/Samples.kt):
    - `javap -v -p Samples.class`: método `sum`

| Operação | _Evaluation Stack_       | Descrição                                                                        |
|----------|--------------------------|----------------------------------------------------------------------------------|
| fload_1  | `[] → [val_x]`           | Empilha valor float carregado da variável local 1 (slot 1)                       |
| fload_2  | `[] → [val_y]`           | Empilha valor float carregado da variável local 2 (slot 2)                       |
| fadd     | `[val_x, val_y] → [res]` | Desempilha dois valores, soma-os (float) e empilha o resultado                   |
| freturn  | `[res] → []`             | Desempilha resultado e empilha o resultado no frame anterior (método que chamou) |

- `javap -v -p Samples.class`: método construtor

| Operação         | _Evaluation Stack_ | Descrição                                                                         |
|------------------|--------------------|-----------------------------------------------------------------------------------|
| aload_0          | `[] → [objRef]`    | Empilha a referência do objeto da variável local 0 (slot 0)                       |
| invokespecial #8 | `[objRef] → []`    | Chama o método #8 (`<init>`) com o objRef e retorna o resultado (`void`, no caso) |
| return           | `[] → []`          | Retorna o controlo para o invocador com `void`                                    |

- `javap -v -p Samples.class`: método `modulus`

| Operação         | _Evaluation Stack_          | Descrição da Operação                                                                                                  |
|------------------|-----------------------------|------------------------------------------------------------------------------------------------------------------------|
| fload_0          | `[] → [val_x]`              | Empilha (carrega) o valor float do slot 0.                                                                             |
| fload_0          | `[] → [val_x]`              | Empilha (carrega) novamente o valor float do slot 0, duplicando a referência na pilha.                                 |
| fmul             | `[val_x, val_x] → [res_x]`  | Desempilha os dois valores, multiplica-os e empilha o resultado.                                                       |
| fload_1          | `[] → [val_y]`              | Empilha o valor float do slot 1.                                                                                       |
| fload_1          | `[] → [val_y]`              | Empilha novamente o valor float do slot 1.                                                                             |
| fmul             | `[val_y, val_y] -> [res_y]` | Desempilha os dois `val_y`, multiplica-os e empilha o resultado.                                                       |
| fadd             | `[res_x, res_y] -> [res_f]` | Desempilha os dois resultados, soma-os e empilha o resultado.                                                          |
| f2d              | `[res_f] -> [res_d]`        | Desempilha `res_f`, converte o float para double (alargamento de tipo) e empilha o double.                             |
| invokestatic #12 | `[res_d] -> [res_d2]`       | Chama o método estático (novo _frame_) usando o topo como argumento. Ao terminar, este novo _frame_ empilha o retorno. |
| d2f              | `[res_d2] -> [res_f2]`      | Desempilha o double, converte-o para float (estreitamento de tipo) e empilha o float.                                  |
| fstore_2         | `[res_f2] -> []`            | Desempilha o valor e o armazena na variável local de slot 2.                                                           |
| fload_2          | `[res_f2] -> [res]`         | Empilha o valor da a variável local de slot 2 e a carrega na pilha.                                                    |
| freturn          | `[res] -> []`               | Retorna o float no topo da pilha do _frame_ anterior (método chamador).                                                |

## Opcodes e Operações

- Bytecode = opcode (mnemónico) + argumentos
- Opcode: 1 byte.
- Argumentos: podem ser de 1 byte, 2 bytes, 3 bytes.
- No verbose do javap, a numeração antes das operações bytecode refere-se ao offset de bytes.
    - Por exemplo, `aload_1` ocupa apenas 1 byte;
    - `ldc #ref` ocupa 3 bytes (1 para o opcode e 2 para os argumentos).
- Os principais grupos de operações são:
    - Constante (_e.g._, `iconst_1`, `ldc`)
    - Load (_e.g._, `aload_0`, `iload`)
    - Store (_e.g._, `fload_2`, `sstore`)
    - gestão do _Evaluation Stack_ (_e.g._, `swap`, `dup`)
    - Lógica e aritmética (_e.g._, `ladd`, `ior`)
    - Conversão de tipo (_e.g._, `i2b`, `d2i`)
    - Comparação (_e.g._, `lcmp`, `ifgt`)
    - Controlo de fluxo (_e.g._, `dreturn`, `goto`)
    - Referência a objeto (_e.g._, `new`, `putfield`, `invokespecial`)

- Lista completa com descrição completa: ver [especificação da JVM](https://docs.oracle.com/javase/specs/jvms/se23/jvms23.pdf).
  - Secção 6.5.

## Exemplos Comuns

### Instanciação de Objeto

- (`new`, `dup`, `invokespecial`)

```kotlin
fun testNewAccount() {
	val account1 = Account()
}
```

```javap
public static final void testNewAccount();
    Code:
       0: new           #8     // class Account (Reserva espaço de instância no Heap)
       3: dup                  // Duplica a referência; um para o init, outro para a variável local
       4: invokespecial #12    // Method Account."<init>":()V (Chama o construtor)
       7: astore_0             // Guarda a referência na variável local 'account1' (slot 0)
       8: return               // Encerra o método e limpa o Frame da Pilha
```

- Exemplo disponível em: [week10/code-for-bytecode-samples/TestAccount.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week10/code-for-bytecode-samples/TestAccount.kt)

### Acesso a Campos de Instância

- (`getfield`, `putfield`)

```kotlin
class Account {
    var balance: Int = 100

    fun addBalance(value: Int) {
        balance += value  // getfield and putfield
    }
}
```

```javap
public final void addBalance(int);
Code:
0: aload_0          // Empilha 'this' para o getfield (slot 0)
1: aload_0          // Empilha 'this' novamente (será usado depois pelo putfield)
2: getfield     #12 // Field balance:I (Lê do Heap para a Pilha)
5: iload_1          // Empilha o parâmetro 'value' (slot 1)
6: iadd             // Soma os dois valores no topo da Pilha
7: putfield     #12 // Field balance:I (Escreve o resultado no Heap no objeto 'this')
10: return          // Encerra o método e limpa o Frame da Pilha
```

- Exemplo disponível em: [week10/code-for-bytecode-samples/TestAccount.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week10/code-for-bytecode-samples/TestAccount.kt)

### Acesso a Campos Estáticos 

- (`getstatic`, `putstatic`)

```kotlin
class Account {
    companion object {
        private var total = 0
    }

    private fun addTotal() {
        total += 1 // putstatic and getstatic
    }
}
```

```javap
private final void addTotal();
    Code:
       0: getstatic     #25     // Field total:I (Copia o valor 'total' da Área de Método para a Pilha)
       3: iconst_1              // Empilha o número 1 (constante).
       4: iadd                  // Desempilha os dois valores no topo da Pilha, soma-os e empilha o resultado.
       5: putstatic     #25     // Field total:I (Desempilha e grava o resultado de volta na Área de Método)
       8: return                // Encerra o método e limpa o Frame da Pilha. 
```

- Exemplo disponível em: [week10/code-for-bytecode-samples/TestAccount.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week10/code-for-bytecode-samples/TestAccount.kt)

### Chamada de Métodos de Instância

- `invokevirtual`:
  - Desempilha a referência do objeto e os argumentos. 
  - Realiza o despacho dinâmico (polimorfismo) buscando na Heap o método baseado na classe real do objeto (classe ou superclasses).
    - Note que Java só permite herança única de classe.
  - Empilha o retorno no _frame_ anterior.
  - Para métodos _public_ and _protected_.
- `invokespecial`:
  - Desempilha a referência e argumentos para chamar métodos que não requerem busca dinâmica: 
    - construtores (`<init>`), 
    - métodos privados ou 
    - métodos da superclasse (super).
- `invokeinterface`:	
  - Desempilha a referência e argumentos. 
  - Semelhante ao `invokevirtual`, mas pode precisar buscar método em mais de uma interface.
    - Note que Java permite que uma classe possa implementar mais de uma interface.

```kotlin
interface PaymentMethod {
  fun process(value: Float)
}

class CreditCard : PaymentMethod {
  override fun process(value: Float) {
    println("Processing $value via Credit...")
  }
}

fun makePayment(p: PaymentMethod, c: CreditCard) {
  c.process(50.0F)
  p.process(100.0F)
}
```

```javap
public static final void makePayment(PaymentMethod, CreditCard);
   Code:
      12: aload_1                  // Carrega a referência 'c' (CreditCard) no slot 1
      13: ldc           #18        // float 50.0f (Carrega a constante Float 50.0 para a Pilha)
      15: invokevirtual #24        // Method CreditCard.process:(F)V (Busca método na tabela de métodos virtuais da classe CreditCard)
      18: aload_0                  // Carrega a referência 'p' (PaymentMethod) no slot 0
      19: ldc           #25        // float 100.0f (Carrega a constante Float 100.0 para a pilha)
      21: invokeinterface #28,  2  // InterfaceMethod PaymentMethod.process:(F)V (Busca método na tabela de interface)
      26: return
```

- O opcode `ldc` carrega a constante do _Runtime Constant Pool_ (Área de Método) para a Pilha.
- Exemplo disponível em: [week10/code-for-bytecode-samples/TestPayment.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week10/code-for-bytecode-samples/TestPayment.kt)

### Chamada de Métodos Estáticos

- `invokestatic`:
  - Desempilha apenas os argumentos (não há _objref_). 
  - Invoca um método de classe (estático). 
  - O método é resolvido via _Constant Pool_ (não vai a _Heap_) e o resultado é empilhado no frame anterior.

- As funções declaradas em top-level são chamadas por um `invokestatic`.
```kotlin
fun testPrintTotal(){
  // ...
}
fun main(){
  testPrintTotal()
}
```

```javap
  public static final void main();
    Code:
         0: invokestatic  #59                 // Method testNewAccount:()V
         3: return

  public static void main(java.lang.String[]);
    Code:
         0: invokestatic  #62                 // Method main:()V
         3: return
```

- **Métodos num _companion object_**:
  - São traduzidos para métodos de uma instância _singleton_ do _Companion_.
  - Logo, **não são métodos estáticos**.
  - Exemplo:
  ```kotlin
  class Account {
    // ...
    companion object {
        private var total = 0
        fun printTotal() { println(total) }
    }
  }
  fun testPrintTotal(){
    // It's not use invokestatic. Uses an invokevirtual.
    Account.printTotal()
  }
  ```
  - Os campos estáticos podem ter um **método de acesso estático**.
    - Neste caso, o `invokestatic` é usado.
    - Exemplo de um `invokestatic` de `access$getTotal$cp()` pode ser visto na classe `Account$Companion` através do comando `javap -c -p Account$Companion.class`.
- Exemplo disponível em: [week10/code-for-bytecode-samples/TestAccount.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week10/code-for-bytecode-samples/TestAccount.kt)

### Chamada de Lambda

- `invokedynamic`:
  - Utiliza um _bootstrap method_ para determinar o alvo da chamada em tempo de execução. 
  - Introduzido para dar suporte a linguagens dinâmicas e Lambdas no Java.
    - Desde a versão 2 do Kotlin.

```kotlin
fun testLambda() {
    // invokedynamic example:
    val f = { y: Int -> 5 + y }
    f(5)
}
```

```javap
public static final void testLambda();
    Code:
         0: invokedynamic #44,  0             // InvokeDynamic #0:invoke:()Lkotlin/jvm/functions/Function1;
         5: astore_0
         6: aload_0
         7: iconst_5
         8: invokestatic  #50                 // Method java/lang/Integer.valueOf:(I)Ljava/lang/Integer;
        11: invokeinterface #54,  2           // InterfaceMethod kotlin/jvm/functions/Function1.invoke:(Ljava/lang/Object;)Ljava/lang/Object;
        16: pop
        17: return
```

- Exemplo disponível em: [week10/code-for-bytecode-samples/TestAccount.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week10/code-for-bytecode-samples/TestAccount.kt)
