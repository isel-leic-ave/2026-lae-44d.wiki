# Sistema de Tipos (parte IV)

- Estas notas de aula cobrem parte do Capítulo 2 do livro base.

## Tipos Base e Tipos Abstratos

- **Classes abstratas** e **interfaces** representam tipos abstratos.
    - Não podem ser diretamente instanciados.
- Comparação de declaração de classes abstratas e interfaces entre Java e Kotlin:
    - Java:
      ```java
      public abstract class A { public abstract void foo(); }
      public interface I { abstract void foo(); }
      ```
    - Kotlin:
      ```kotlin
      abstract class A { abstract fun foo() }
      interface I { fun foo() }
      ``` 

- Principais diferenças entre interfaces e classes abstratas em Java:
    1) Classes abstratas podem ter declarações de campos _per-instance_.
        - Todos os campos declarados numa interface são `static final`.
    2) Todos os métodos de uma interface são abstratos.
        - Logo, não podem ter implementação do corpo.
        - A partir do [Java 8](https://www.oracle.com/java/technologies/javase/8-whats-new.html), existe o modificador de um método de interface chamado `default`.
            - Ele permite incluir o corpo no método.
        - Nas classes abstratas podem existir métodos não abstratos (com corpo).
            - Métodos abstratos devem ter o modificador `abstract`.
    3) Interfaces não podem definir construtores, mas classes abstratas sim.
- Exemplo das diferenças entre classe abstrata e interface:
    - Em Java: [week04/abstract-interface-anonymous-samples/java/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week04/abstract-interface-anonymous-samples/java/)
    - Equivalente em Kotlin: [week04/abstract-interface-anonymous-samples/kotlin/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week04/abstract-interface-anonymous-samples/kotlin/)
- Se inspecionarmos os metadados de uma classe abstrata e de uma interface com a ferramenta `javap -p`, temos que:
    - Na classe abstrata há sempre um construtor, mesmo que ele não seja declarado.
    - Na interface não há construtores, os campos são `public static final` e os métodos não _default_ são `public abstract`.
    - No Kotlin, é criada uma classe com sufixo `$DefaultImpls` para a implementação _default_ do método.

### Instância de um Tipo Abstrato

- Para instanciar um objeto indiretamente de uma classe abstrata, é necessária uma classe que a derive (ou estenda).
    - Herança através da palavra reservada `extends`.
    - Para chamar construtor ou campo da classe base, usar palavra reservada `super`.
- Para instanciar um objeto a partir de uma interface, é necessária uma classe que a implemente.
    - Relação realizada através da palavra reservada `implements`.
- Exemplo em Java:
  ```java
  class CA extends A { public void foo() {}}
  class CI implements I { public void foo() {}}
  ```
- Exemplo em Kotlin:
    - É necessária a anotação com a palavra reservada `override` na declaração das funções.
  ```kotlin
  class CA : A() { override fun foo() {} }
  class CI : I { override fun foo() {} }
  ```
- Se membros da classe base (superclasse) e classe derivada (subclasse) têm mesmo nome, há ambiguidade.
    - Pode-se usar o `super` e `this` na classe derivada para resolver a ambiguidade.
    - No caso de um objeto externo às classes (base e derivadas), o acesso entre os membros difere-se:
        - Os campos resolvem-se pelo tipo base.
        - Os métodos resolvem-se pelo tipo do objeto que foi definido na instanciação.
    - No exemplo em [week04/virtual-methods-sample/App.java](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week04/virtual-methods-sample/App.java):
        - O campo `name` no método `printName(Person obj)` refere-se ao tipo base.
            - No primeiro caso, o tipo do objeto é `Person` e o valor impresso é _Maria_.
            - No segundo caso, o tipo do objeto é `Student` e o valor impresso é _null_ (pois `name` da classe base foi definido como _null_ na classe derivada).
        - O método `print()`, que é sobrescrito, refere-se ao tipo do objeto.
            - No primeiro caso, o tipo do objeto é `Person` e o `print()` corresponde a `Person`.
            - No segundo caso, o tipo do objeto é `Student` e o `print()` corresponde a `Student`.

### Sobrecarga e Sobrescrita de Métodos

- **Parâmetros formais**: definição formal das entradas de um método.
- **Argumentos**: valores associados aos parâmetros de um método.
- **Sobrecarga** (_overload_): métodos podem ter mesmo nome, mas parâmetros formais diferentes.
    - Podem diferir na quantidade de parâmetros e sequência de tipos definidos.
- **Sobrescrita** (_override_): numa herança, métodos da classe derivada podem ter mesmo nome e parâmetros formais e, portanto, sobrescrevem/substituem métodos da classe base.
    - Métodos que sobrescrevem métodos da classe base são chamados **métodos virtuais**.
- No exemplo em [week04/virtual-methods-sample/App.java](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week04/virtual-methods-sample/App.java), o método `print()` é virtual.

## Tipos Anónimos

- **Classes anónimas**: classes sem nome são usadas para declarar a classe e instanciar um objeto desta classe ao mesmo tempo.
- Exemplo em Java (usando a classe abstrata `A` e interface `I` dos exemplos anteriores):
  ```java
  public class App {
    public static void main(String[] args) {
      final A ca = new A() {
         public void foo() {}
      };
      final I ci = new I() {
         public void foo() {}
      };
    }
  }
  ```
- Exemplo equivalente em Kotlin:
    - Com o uso de expressões `object`.
  ```kotlin
  fun main() {
    val ca: A = object : A() {
       override fun foo() { }
    }
    val ci: I = object : I {
       override fun foo() { }
    }
  }
  ```
- Exemplos de classes anónimas:
  - Em Java: [week04/abstract-interface-anonymous-samples/java/App.java](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week04/abstract-interface-anonymous-samples/java/App.java)
  - Equivalente em Kotlin: [week04/abstract-interface-anonymous-samples/kotlin/App.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week04/abstract-interface-anonymous-samples/kotlin/App.kt)
- Em Java, para cada classe anónima, o compilador gera as classes referentes a `ca` e `ci`.
    - `App$1.class`
    - `App$2.class`
    - É o nome da classe onde as classes anónimas são definidas com o sufixo `$` e um número cardinal a começar por 1.
-  Em Kotlin, para cada classe anónima, o compilador gera as classes:
  - `AppKt$main$ca$1.class`
  - `AppKt$main$ci$1.class`
  - É similar a Java, mas o nome também inclui o nome da função e das variáveis (constantes, no caso).

## Tipos em Kotlin

- Da perspetiva da JVM, classes em Kotlin são `public` e `final` por omissão.
  - A palavra-reservada `open` permite a herança da classe removendo o `final`.
- Kotlin apresenta tipos nulos (_nullable_):
  - Tipos nulos (_e.g._, `Int?`) são sempre tipos de referência.
  - Tipos não nulos (_e.g._, `Int`), podem ser tipos primitivos na JVM.

### Declarações _top-level_

- As declarações _top-level_ correspondem a membros de uma classe implícita que recebe o nome do ficheiro com o sufixo _Kt_.
  - Neste contexto, os membros são sempre estáticos.
  ```kotlin
  const val DEFAULT_TIMEOUT = 5000
  const val APPLICATION_NAME = "MyApp"
  
  fun isEven(number: Int): Boolean {
      return number % 2 == 0
  }
  ```
- No exemplo acima, o ficheiro é `App.kt`.
  - Exemplo disponível em: [week04/top-level-declarations/App.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week04/top-level-declarations/App.kt)
  - A compilação gerará `AppKt.class`.
- Os membros desta classe são (`javap -p AppKt.class`):
  ```text
  Compiled from "App.kt"
  public final class AppKt {
    public static final int DEFAULT_TIMEOUT;
    public static final java.lang.String APPLICATION_NAME;
    public static final boolean isEven(int);
  }
  ```
- Note que todos os membros são estáticos.
- Neste exemplo, `const` faz o campo ser público.
  - Caso contrário, os campos seriam privados e haveria métodos _getters_.

### Propriedades: Mais detalhes

- Vimos já que as propriedades em Kotlin transformam-se em:
  - campos privados, chamados de _backing field_;
  - com respetivos métodos _accessors_ (_getters_ e _setters_).

#### Sobrescrita de Métodos _Accessors_

- Para sobrescrever, basta definir funções _get_ ou _set_ para a propriedade.
  - A palavra-reservada `field` refere-se ao campo da propriedade.

```kotlin
class Person(name: String) {
    var name: String = name
    set(value) {
        require(value.length <= 70)
        field = value
    }
}
```
- Exemplo disponível em: [week04/properties-samples/Person.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week04/properties-samples/Person.kt)

#### Propriedades sem _backfield_

- Quando propriedade é composição de apenas outras propriedades.
  - No exemplo a seguir, a propriedade `area` tem o método get, mas **não** o _backfield_.
  - Pode ser verificado através dos metadados: `javap -p Rectangle.kt`
  - Exemplo disponível em: [week04/properties-samples/Rectangle.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week04/properties-samples/Rectangle.kt)

```kotlin
class Rectangle(val width: Int, val height: Int) {
    val area get() = width * height
}
```

### Declaração Object

- Kotlin oferece o padrão Singleton através da declaração `object`.
- O padrão Singleton garante que a classe tenha apenas uma **única instância** na aplicação.
- Para a JVM, as regras básicas são:
    - Construtor Privado: impede que outras classes usem o operador `new`.
    - Campo estático privado INSTANCE: armazena a única instância da classe.
    - Método Público Estático (`getInstance`): o ponto de acesso que retorna a instância.
- Exemplo disponível em: [week04/object-sample/Profile.kt](week04/object-sample/Profile.kt)

### Declaração Companion Object

- Companion object é um caso específico de um `object` que está associado à classe (`static`).
  - Pode ser anónimo e os seus membros funcionam de forma similar a membros estáticos de Java.
- Ver o exemplo disponível em: [week04/companion-object-sample/User.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week04/companion-object-sample/User.kt)
  - Note que foram geradas dois ficheiros de class:
    - `User.class`: contém referência para o objeto singleton (tal como INSTANCE de um `object`) do tipo `User$Companion`.
    - `User$Companion.class`: contém a definição **pública** do companion object.
    - A variável declarada dentro do companion object é `static`.

### Tipos _Function_

- O tipo _Function_ em Kotlin tem uma lista de tipos parâmetros e um tipo de retorno.
  - Exemplo de notação: `(A, B) -> C`
  - `A` e `B` são pos tipos parâmetros e **C** é o tipo retorno.
  - A lista de tipos parâmetros pode ser vazia: `() -> C`
  - O retorno pode ser Unit, mas não pode ser omitido: `(A, B) -> Unit`
- Categorias de funções:
  - Kotlin pré-define interfaces no pacote `kotlin.jvm.functions` com nomes `Function#`.
    - `#` indica o número de argumentos da função.
    - Exemplo de interface: `Function3<P1, P2, P3, R>`
      - Neste exemplo, são 3 argumentos mais o retorno.
    - Estão disponíveis até 22 parâmetros na interfaces.
- Declaração de função lambda:
  - Exemplo 1: `val isEven: (Int) -> Boolean) = {n -> n % 2 == 0 }`
    - Equivalente sem anotação de tipo: `val isEven = { n: Int -> n % 2 == 0 }`
    - Interface Kotlin: `Function1<Int, Boolean>`
  - Exemplo 2: `val sum: (Int, Int) -> Int = { a, b -> a + b }`
    - Equivalente sem anotação de tipo: `val sum = { a: Int, b: Int -> a + b }`
    - Interface Kotlin: `Function2<Int, Int, Int>`
- Declaração de função anónima:
  - Exemplo 1: `val isEven = fun(n: Int): Boolean { return n % 2 == 0 }`
  - Exemplo 2: `val sum = fun(a: Int, b: Int): Int { return a + b }`
- Declaração de função lambda com _receiver_:
  - Exemplo 1: `Int.() -> Boolean = { -> this % 2 == 0 }`
  - Exemplo 2: `Int.(Int) -> Int = { b -> this + b }`
- Declaração de função anónima com _receiver_:
  - Exemplo 1: `fun Int.(): Boolean { return this % 2 == 0 }`
  - Exemplo 2: `fun Int.(b: Int): Int { return this + b }`
  - Exemplos disponíveis em: [week04/type-function-sample/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week04/type-function-sample/)
    - Análise dos metadados com `javap -p FunctionTypeSamples.class`
    ```text
    Compiled from "FunctionTypeSamples.kt"
    public final class FunctionTypeSamples {
      private final kotlin.jvm.functions.Function1<java.lang.Integer, java.lang.Boolean> isEven1;
      private final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> sum1;
      private final kotlin.jvm.functions.Function1<java.lang.Integer, java.lang.Boolean> isEven2;
      private final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> sum2;
      private final kotlin.jvm.functions.Function1<java.lang.Integer, java.lang.Boolean> isEven3;
      private final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> sum3;
      public FunctionTypeSamples();
      public final kotlin.jvm.functions.Function1<java.lang.Integer, java.lang.Boolean> isEven1();
      public final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> getSum1();
      public final kotlin.jvm.functions.Function1<java.lang.Integer, java.lang.Boolean> isEven2();
      public final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> getSum2();
      public final kotlin.jvm.functions.Function1<java.lang.Integer, java.lang.Boolean> isEven3();
      public final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> getSum3();
      private static final boolean isEven1$lambda$0(int);
      private static final int sum1$lambda$0(int, int);
      private static final boolean isEven2$lambda$0(int);
      private static final int sum2$lambda$0(int, int);
      private static final boolean isEven3$lambda$0(int);
      private static final int sum3$lambda$0(int, int);
    }
    ```
    - Note os tipos dos campos listados que foram associados a cada função declarada:
      - `kotlin.jvm.functions.Function1<java.lang.Integer, java.lang.Boolean>`, para `isEven`.
      - `kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer>`, para `sum`.
    - Note também os métodos privados criados que implementam as funções:
      - Cada método contém o bytecode da respetiva função lambda/anónima.
      - Eles usam o nome da função concatenado a `$lambda$0`, como em `sum1$lambda$0(int, int)`, por exemplo.
      - Esses métodos são chamados internamente pela JVM para executar o bytecode da função.
    - Note também que são criados os métodos públicos de acesso correspondentes: `isEven` e `getSum`.
  - Análise do bytecode: 
    - Comando: `javap -c FunctionTypeSamples.class`
    - No construtor, note o uso do opcode `invokedynamic`.
    - Ele é usado para efetivamente chamar os métodos privados (com sufixo `$lambda$0`) com o bytecode da função.
  