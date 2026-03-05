# Sistema de Tipos (parte II)

- Esta nota de aula cobre o Capítulo 2 do livro base.
- Na última aula, foram apresentados os campos (_fields_).
  - São os membros de um tipo responsáveis por armazenar dados.
- Esta aula cobre:
  - Modificadores de acesso. 
  - Modificadores de comportamento.
  - Métodos e construtores.
  - Explorar a ferramenta JOL.

## Membros: Modificadores

### Modificadores de Acesso

- Um acesso é:
  - _field_: obter/alterar seu valor diretamente, através do `.`
  - método: chamar o método.
- Os membros possuem 4 formas diferentes de acesso:
  - `private`: apenas a classe tem acesso.
  - `protected`: apenas a classe e quem herda dela tem acesso.
  - acesso _default_ (sem modificador): apenas as classes que são do mesmo pacote têm acesso.
  - `public`: qualquer classe tem acesso.
- Exemplo para teste de modificadores de acesso: [week03/modifiers-samples](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week03/modifiers-samples)
  - Compilar: `javac Test.java` (já compila as classes necessárias)
  - Execução: `java Test`
  - Experimentar os erros comentados.

### Modificadores de Comportamento: _static_ e _final_

| Modificador  | Contexto    | Comportamento JVM                                                                                                |
|:-------------|:------------|:-----------------------------------------------------------------------------------------------------------------|
| **`final`**  | **Classes** | A classe **não pode ser herdada** (`extends`).                                                                   |
|              | **Métodos** | O método **não pode ser sobrescrito** (*override*) pelas subclasses. Exemplos a seguir.                          |
|              | **Campos**  | Define uma **constante**.                                                                                        |                                                                                          |
| **`static`** | **Classes** | Permite que a classe interna (_nested_) seja instanciada sem uma instância da classe externa. Exemplos a seguir. |
|              | **Métodos** | O método pertence à **classe**, não ao objeto.                                                                   |
|              | **Campos**  | O campo pertence à **classe**, não ao objeto.                                                                    |
- Há ainda outros modificadores específicos, como:
  - `abstract` (classes e métodos): veremos mais tarde;
  - `volatile`, `synchronized`: contexto de threads (não serão vistos nesta UC);
  - entre alguns poucos outros.
- Mais um exemplo com modificadores de acesso e modificadores `static` e `final`:
  - Disponível em: [week03/modifiers-samples/Account.java](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week03/modifiers-samples/apps/Account.java)
  - Teste: [week03/modifiers-samples/TestAccounts.java](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week03/modifiers-samples/apps/TestAccounts.java)
- Compilação no terminal:
  - `javac apps/Account.java`
  - `javac apps/TestAccounts.java`
- Execução:
  - `java apps.TestAccounts`

## Métodos

- Um método é um comportamento identificado por nome que pode ser invocado.
- Componentes gerais de um método em Java:
  - **Modificadores**: acesso e comportamento.
  - O **tipo de retorno**: o tipo de dados do valor devolvido pelo método, ou _void_ se o método não devolver um valor.
  - O **nome** do método.
  - A **lista de parâmetros** entre parênteses: uma lista delimitada por vírgulas de parâmetros de entrada.
    - Cada nome do parâmetro é precedido pelo seu tipo.
    - Se não existirem parâmetros, deverá utilizar parênteses vazios.
  - Uma **lista de exceções** depois do uso da palavra reservada `throws`.
  - O **corpo** do método entre chavetas: o código do método incluindo a declaração de variáveis locais.
  ```java
  public void myMethod(int a, String b) throws Exception {
    System.out.println(a + " , " + b);
  }
  ```

### Métodos Construtores

- Um método construtor deve ser definido de forma similar a um método, exceto por:
  1) O nome do método deve ser o nome da classe;
  2) Não tem tipo de retorno (não há retorno);
  3) Aceita apenas os modificadores (de acesso) `private`, `protected` e `public`.
- Os construtores podem ser parametrizados.
  - Aceita sobrecarga: mais de um construtor, desde que com assinaturas diferentes.

### Método Construtor por Omissão

Toda a classe tem ao menos um membro que é o método construtor.
- Considere novamente o seguinte exemplo (ficheiro [`week03/init-samples/Person.java`](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week03/init-samples/pt/isel/Person.java)):
  ```java
  package pt.isel;
  class Person {}
  ```
- Quando seu `.class` é inspecionado por `javap -p Person.class`, tem-se:
  ```java
  class pt.isel.Person {
    pt.isel.Person();
  }
  ```
- O método sem parâmetros `pt.isel.Person()` na classe `Person` é conhecido como o construtor por omissão do tipo.
- O construtor por omissão é gerado automaticamente pelo compilador quando uma classe não define explicitamente nenhum construtor.
- Um tipo pode fornecer vários construtores sobrecarregados.
- O construtor é chamado automaticamente pela JVM sempre que um objeto do tipo é instanciado.
- No exemplo da classe `Person`, o construtor recebe o nome da classe proprietária `pt.isel.Person()`.
- Na verdade, o método construtor tem o nome distinto `<init>`.
  - Construtor é um método com o nome `<init>` que retorna `void`.
  - Comando `javap -c Test.class` permite analisar os metadados de uma classe que instancia _Person_.
    - Permite analisar os metadados da chamada do construtor desta classe.
- Inspecionar bytecode para analisar o construtor da classe `Person` (`javap` com _flag_ `-c`):
  - `javap -c Person.class`
  ```bytecode
  Compiled from "Person.java"
  class pt.isel.Person {
     pt.isel.Person();
     Code:
        0: aload_0
        1: invokespecial #1                  // Method java/lang/Object."<init>":()V
        4: return
  }
  ```
- Note o nome especial `<init>` para denotar o nome do construtor no bytecode.

## JVM: Memória

- Cada classe apresenta metadados que são armazenados numa área de memória chamada **Metaspace**.
  - Por classe.
- Quando um objeto é criado, a JVM aloca memória para este objeto numa área de memória específica chamada **Heap**.
  - Por instância.

| Modificador | 	Uso de memória na JVM                                                                                |
|:------------|:------------------------------------------------------------------------------------------------------|
| `static`    | 	O membro é alocado na _Metaspace_. Não pertence a uma instância (_Heap_), mas à definição da classe. |
| `final`	    | O membro é alocado na _Heap_. O JIT pode aplicar otimizações na leitura da constante.                 |
| nenhum	     | O membro é alocado na _Heap_.                                                                         |

### Ferramenta JOL: Java Object Layout

- JOL: ferramenta que permite analisar os esquemas de layout de objetos e estimar os seus tamanhos em memória na JVM.
- Pode ser integrado a IDE (_e.g._, no Intellij, instalar o plugin em _Settings->Plugins_).
- Pode ser descarregado do Maven Central Repository: [JOL jar no repositório do Maven.](https://repo1.maven.org/maven2/org/openjdk/jol/jol-cli/0.9/jol-cli-0.9-full.jar)
  - Execução no terminal: `java -cp .:jol-cli-0.9-full.jar org.openjdk.jol.Main estimates <class qualified name>`
    - No Windows, substituir o separador `:` por `;` no argumento de `-cp`.
- Para acesso à memória geralmente mais eficiciente é usado:
  - Bytes de alinhamento: tipicamente 8 bytes.
    - Para memórias RAM muito grandes, podem ser necessários 16 bytes.
  - _Padding_: bytes são completados artificialmente com algum valor para permitir o alinhamento.
- Cada objeto na JVM começa com um **cabeçalho de objeto** de tamanho fixo.
  - O cabeçalho contém informações sobre o objeto e classe.
  - A estrutura precisa deste cabeçalho pode variar ligeiramente dependendo da implementação e versão da JVM.
- Tamanho de palavras (_word_), do processador, diferentes:
  - 32-bits
  - 64-bits
  - Indicam o tamanho dos ponteiros de referência.
- Compressão de referência (COOPS):
  - Uma técnica de armazenar ponteiros de 64 bits em apenas 32 bits.
    - Requer que todos os campos estejam alinhados.
- Compressão de _class_ num cabeçalho de objeto CCPS:
  - 4 bytes ao invés de 8 bytes.
- Exemplo de saída para a estimativa de tamanho da classe [week03/jol-samples/SavingsAccount.java](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week03/jol-samples/SavingsAccount.java):
  - Comando para compilar a classe no terminal (a partir de `week03/jol-samples`): `javac SavingsAccount.java`
  - Comando no terminal (a partir de `week03/jol-samples`): `java -cp .:jol-cli-0.9-full.jar org.openjdk.jol.Main estimates SavingsAccount`
  ```text
  ***** 64-bit VM: **********************************************************
  SavingsAccount object internals:
   OFFSET  SIZE               TYPE DESCRIPTION                               VALUE
        0    16                    (object header)                           N/A
       16     8               long SavingsAccount.balance                    N/A
       24     8             double SavingsAccount.interestRate               N/A
       32     2              short SavingsAccount.accountCode                N/A
       34     1            boolean SavingsAccount.isActive                   N/A
       35     5                    (alignment/padding gap)                  
       40     8   java.lang.String SavingsAccount.holderName                 N/A
  Instance size: 48 bytes
  Space losses: 5 bytes internal + 0 bytes external = 5 bytes total
  ```
