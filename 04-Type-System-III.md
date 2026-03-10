# Sistema de Tipos (parte III)

- Esta aula cobre o Capítulo 2 do livro base.

## Membros: Propriedades em Kotlin

- Propriedades em Kotlin permitem armazenar e gerir dados sem a necessidade de escrever funções para acessá-los.
  - Podem ser declarados em classes, _interfaces_, _objects_, _companion objects_, e _top-level_.
- Tipicamente, para a JVM, propriedades em Kotlin são **campos** privados com **métodos _accessors_**.
  - Métodos _accessors_, _getters_ e _setters_, são `public` `final`.
  - O modificador `final` garante que tais métodos não podem ser sobrescritos.
- Declaração `val` (imutável):
  - Compilador do Kotlin gera campos `final` (constantes) privados apenas com métodos _getters_.
- Declaração `var`:
  - Compilador do Kotlin gera campos privados com métodos _getters_ e _setters_.
- Exemplo:
  ```kotlin
  class Person( val name: String, var currentCity: String)
  ```
  - Compilação: `kotlinc Person.kt`
  - Saída de `javap -p Person.class` (a _flag_ `-p` mostra os campos privados):
  ```java
  Compiled from "Person.kt"
  public final class Person {
     private final java.lang.String name;
     private java.lang.String currentCity;
     public Person(java.lang.String, java.lang.String);
     public final java.lang.String getName();
     public final java.lang.String getCurrentCity();
     public final void setCurrentCity(java.lang.String);
  }
  ```
  - Veremos mais detalhes sobre os membros em Kotlin em aulas futuras.

## Fundamentos de Tipo: Tipos Aninhados

- Classes aninhadas (_nested classes_): Java permite definir classes dentro de outra classe.
  - [Documentação](https://docs.oracle.com/javase/tutorial/java/javaOO/nested.html).
- Dois tipos de classes:
  - estática: **classe estática aninhada** (_static nested class_).
  - não estática: **classe interna** (_inner class_).

  ```java
  class Outer {
      //...
      class Inner {
          //...
      }
      static class StaticNested {
          //...
      }
  }
  ```
- Uma classe aninhada (no exemplo acima, `Inner` ou `StaticNested`) é um membro da sua classe envolvente (no exemplo acima, `Outer`).
- As classes **internas não estáticas** (_inner_) têm acesso a outros membros da classe envolvente.
  - Mesmo que sejam declarados como privados.
- As classes **aninhadas estáticas** (_static nested_) não têm acesso a outros membros da classe envolvente.
- Uma classe aninhada pode ser declarada como `private`, `public`, `protected` ou omissão (_default_).
- As classes externas ao aninhamento só podem ser declaradas como públicas ou omissão (_default_).
  - E não podem ser estáticas.
- Exemplos em Java disponíveis em: [week03/nested-types-samples/java/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week03/nested-types-samples/java/)
  - Compilar a classe de teste: `javac Test.java` (já compila todas as classes envolvidas).
  - Analisar as classes `Outer.class`, `'Outer$Inner.class'` e `'Outer$StaticNested.class'` com os comandos:
    - `javap -p <class>`, para ver os membros.
    - `javap -p -v <class>`, _verbose_ dos metadados e bytecode.
- Notas importantes:
  1. **Nomes das classes aninhadas** são compostos pelo nome da classe externa separado por `$`.
  2. A **relação entre as classes** para a classe externa é vista ao fim da saída do comando `javap -p -v Outer.class`:
  ```text
  NestMembers:
    Outer$StaticNested
    Outer$Inner
  InnerClasses:
    static #24= #19 of #8;                  // StaticNested=class Outer$StaticNested of class Outer
    #25= #21 of #8;                         // Inner=class Outer$Inner of class Outer
  ```
  3. A **relação entre as classes** para a classe _inner_ também pode ser vista através do comando `javap -p 'Outer$Inner.class'.class`:
      - Membros `final Outer this$0;` e `Outer$Inner(Outer);` usados para criar instância da classe externa antes de criar instância da classe _inner_.

- Exemplo similar em Kotlin disponíveis em: [week03/nested-types-samples/kotlin/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week03/nested-types-samples/kotlin/)
  - Toda a classe aninhada é `static` por omissão.
  - Classes _inner_: precisa da palavra `inner` para acessar membros da classe externa.

## Conversões e _Casting_

1. Conversões numéricas de tipos primitivos,
2. _Casting_ de tipos referência,
3. _Boxing_ e _unboxing_

### Conversões numéricas de tipos primitivos

| Tipo de Conversão | Direção | Risco de Perda de Dados | Necessita de Cast? |
| :--- | :--- | :--- | :--- |
| **Widening** (Alargamento) | Menor $\rightarrow$ Maior | Nenhum | Não (Automática) |
| **Narrowing** (Estreitamento) | Maior $\rightarrow$ Menor | Sim (Truncamento) | Sim (Explícita) |

- Exemplos em Java:
  ```java
  int i = 7;
  long k = i; // widening conversion
  int j = (int) k; // narrowing conversion
  ```

- Em Kotlin, as conversões numéricas são explícitas, mas produz bytecode similar ao Java.
  - Usa mesmo opcode de conversão, como `l2i` (_long to int_).
  - Veremos os opcodes da JVM com mais detalhes em aulas futuras.
- Exemplo equivalente em Kotlin:
  ```kotlin
  val i: Int = 7
  val l: Long = i.toLong()
  val j: Int = l.toInt()
  ```
- Exemplos em Java e Kotlin disponíveis em: [week03/primitive-conversions-samples/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week03/primitive-conversions-samples/)
  - Compilar:
    - `javac Test.java`
    - `kotlinc Test.kt`
  - Verificar a similaridade dos bytecodes comparando as saídas de:
    - `javap -c Test.class` (Java)
    - `javap -c TestKt.class` (Kotlin)

### _Casting_ de tipos referência

- _**Upcast**_: de um tipo derivado para um tipo base (_e.g._, de String para Object). 
  - É **implícita** e **segura** (_safe_).
- _**Downcast**_: de um tipo base para um tipo derivado (_e.g._, de Object para String).
  - É **explícita** (através de _casting_) e **verificado** em tempo de execução.

- Exemplo em Java:
```java
String s = "ISEL";
Object obj = s; // implicit upcast
String s2 = (String) obj; // downcast, checked at runtime successfully
// Integer n = (Integer) obj; // downcast, throws ClassCastException at runtime
```
- Exemplo em Kotlin:
```kotlin
val s: String = "ISEL"
foo(s) // implicit upcast

fun foo(obj: Any) : Int{
    val s: String= obj as String // explicit downcast, checked at runtime
    // val n: Int? = obj as? Int // explicit downcast, returns null on failure
    return s.length
}
```

- Exemplos em Java e Kotlin disponíveis em:  [week03/reference-casting-samples/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week03/reference-casting-samples/)
  - Compilar: 
    - `javac Test.java`
    - `kotlinc Test.kt`
  - Observar a presença do opcode _checkcast_ no bytecode de cada classe referente ao downcast explícito.
    - `javap -c Test.class` (Java)
    - `javap -c TestKt.class` (Kotlin)

#### Tipo _Erasure_ e _checkcast_

- Na JVM, tipos genéricos são apagados (_erased_) em tempo de execução.
  - Por exemplo, `List<String>` equivale então a `List<Object>`.

  ```java
  List<String> names = new ArrayList<>();
  List raw = names;
  raw.add(123); // unchecked operation
  String first = names.get(0); // runtime cast check occurs here
  ```

- A JVM usa o opcode `checkcast` para converter o tipo Object para o tipo String (que foi apagado).

  ```kotlin
  val names = mutableListOf<String>()
  val raw = names as MutableList<Any> // warning unchecked cast
  raw.add(123)
  // unchecked operation
  val first = names[0] // runtime cast check occurs here
  ```

- Exemplos em Java e Kotlin disponíveis em:  [week03/reference-casting-samples/erasure-samples/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week03/reference-casting-samples/erasure-samples/)

### Boxing e Unboxing

- _Boxing_: processo de copiar um valor de um tipo primitivo para um objeto de tipo de referência correspondente.

| Tipo primitivo | Classe _wrapper_ |
|----------------|------------------|
| boolean        | Boolean          |
| byte           | Byte             |
| char           | Character        |
| float          | Float            |
| int            | Integer          |
| long           | Long             |
| short          | Short            |
| double         | Double           |

- Cada classe _wrapper_ tem um método explícito para fazer _boxing_ (tipo primitivo -> tipo referência).
  - `static Boolean valueOf(boolean p)`
  - `static Integer valueOf(int p)`
  - `static Double valueOf(double p)`
  - ...
- _Unboxing_: é o processo inverso, onde um objeto de tipo referência é convertido para um valor do tipo primitivo.
  - Acontece, por exemplo, no caso de uma operação aritmética.
  - O método explícito de conversão de um objeto de tipo referência para seu respetivo tipo primitivo é:
    - `boolean booleanValue()`
    - `int intValue()`
    - `double doubleValue()`
    - ...
- _Autoboxing_: processo implícito de conversão de valor de tipo primitivo para objeto duma classe _wrapper_ correspondente.
  - Java e Kotlin, por exemplo, têm esse comportamento.
  - Cenários em que ocorre o _autoboxing_:
    - Quando um valor primitivo é passado como parâmetro para um método que espera um objeto ou uma instância da classe _wrapper_ correspondente. 
    - Quando um valor primitivo é atribuído a uma variável do tipo objeto ou ao _wrapper_ correspondente classe.
- Exemplos disponíveis em: [week03/boxing-unboxing-samples/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week03/boxing-unboxing-samples/)
  - Em Java e Kotlin.



