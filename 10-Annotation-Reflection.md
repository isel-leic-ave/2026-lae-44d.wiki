# Anotações e Reflection

## Anotações

- As anotações em Kotlin e Java são uma forma de adicionar metadados ao código-fonte.
- Elas são utilizadas para fornecer informações adicionais que podem ser processadas em tempo de compilação ou em tempo de execução por _frameworks_, bibliotecas ou ferramentas de análise.
    - _e.g._, JUnit (testes), Spring (_framework_ para aplicações Java Enterprise).
- Anotações de Kotlin são compatíveis com anotações do Java.
    - Cada anotação é uma instância de um tipo que herda de `java.lang.annotation.Annotation`.
    - Exemplo da classe correspondente à anotação `@Test` do JUnit:
      ```kotlin
      public interface org.junit.Test extends java.lang.annotation.Annotation { … }
      ```
    - `org.junit.Test` é um tipo que herda diretamente da interface `java.lang.annotation.Annotation`

### Anotações Built-in

- Algumas anotações comuns no Kotlin incluem:
    - `@JvmField`: Gera um campo público sem métodos de acesso (_getters/setters_).
        - [Documentação sobre interoperabilidade entre Kotlin e Java.](https://kotlinlang.org/docs/java-to-kotlin-interop.html#properties)
    - `@JvmStatic`: Faz com que um membro de uma classe possa ser referenciado como um método estático (método pertence à classe e não à instância).
    - `@Deprecated`: Indica que um elemento não deve ser utilizado.

### Definição de Anotações pelo Utilizador

- Em Kotlin, usa-se a palavra-chave `annotation class` seguida do nome da anotação.
  - Declara-se apenas a classe de anotação sem corpo.
- Exemplo (simples): anotação Tag.
  ```kotlin
  annotation class Tag
  ```
- Exemplo: anotação de autoria de uma função.
  ```kotlin
  @Retention(AnnotationRetention.RUNTIME)
  @Target(AnnotationTarget.FUNCTION)
  annotation class Autor(val nome: String, val data: String)
  ```
- Em Java, usa-se `@interface` seguido do nome da anotação.
  ```java
  @Retention(RetentionPolicy.RUNTIME)
  @Target(ElementType.METHOD)
  public @interface Autor {
    String nome();
    String data();
  }
  ```
- Exemplo, em Kotlin, da definição de uma anotação chamada `MapProp` para o domínio _Artist_.
    - Objetivo é mapear o nome de propriedades.
  ```kotlin
  @Retention(AnnotationRetention.RUNTIME)
  @Target(AnnotationTarget.PROPERTY)
  annotation class MapProp(val name: String)
  ```

### Componentes da Anotação

- `@Target`: define os tipos de elementos que podem usar a anotação (_e.g._: CLASS, FUNCTION, PROPERTY, VALUE_PARAMETER, FIELD).
    - [Lista completa dos possíveis _targets_](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.annotation/-annotation-target/).
    - Por omissão, o alvo é quase todos.
- `@Retention`: especifica se a anotação é armazenada nos ficheiros de classe compilados e se é visível por reflexão em tempo de execução.
    - `RUNTIME`: anotações estão disponíveis em tempo de execução permitindo o uso de API de reflexão.
      - É o valor por omissão.
    - `SOURCE`: estão disponíveis apenas no código-fonte.
        - Usado para geração de código ou ferramentas de análise estáticas.
    - `CLASS/BINARY`: anotações são incluídas no _bytecode_, mas não estão disponíveis em tempo de execução.
- **Parâmetros**: as anotações podem ter parâmetros com valores por omissão.
  - Alguns tipos permitidos: primitivos, String, KClass, Enum, outras anotações, Array (de qualquer destes tipos). 
  - Exemplo:
    ```kotlin
    annotation class CustomConfig(
      val id: Int,                      // Primitivo
      val name: String = "Default",     // String com valor por omissão
      val target: KClass<*>,            // Classe
      val mode: RenderMode,             // Enum
      val tags: Array<String>,          // Array
      val info: SecondaryAnnotation     // Outra anotação
    )
    ```

### Uso de Anotações

- As anotações podem ser aplicadas em diversas partes do código.
- Exemplo de uso da anotação de autoria de uma **função** como dois parâmetros:
  ```kotlin
  class Teste {
      @Autor(nome = "Maria", data = "05/03/2025")
      fun metodoImportante() {
          // Implementação
      }
  }
  ```
- Exemplo de uso da anotação de uma **propriedade** no domínio _Artist_:
  ```kotlin
  class ArtistSpotify(
      val name: String,
      @MapProp("country") val origin: String,
      val kind: String
  )
  ```

### Reflexão

- `KAnnotatedElement` representa um elemento que pode ser anotado.
    - `KClass`, `KCallable`, `KParameter`, `KType` herdam de `KAnnotatedElement`.
- Algumas funções e propriedades de um elemento:
    - `annotations: List<T>`: retorna todas as anotações do elemento.
    - `findAnnotation(): T?`: retorna uma anotação de tipo especificado do elemento (ver exemplo).
    - `hasAnnotation(): Boolean`: indica se há uma anotação para um elemento.
- Exemplo: retornar a anotação "Autor" dos métodos que a possuem.
  ```kotlin
  import kotlin.reflect.full.findAnnotation
  
  fun main() {
      val metodos = Teste::class.members
      for (metodo in metodos) {
          val autor = metodo.findAnnotation<Autor>()
          if (autor != null) {
              println("Método: ${metodo.name}, Autor: ${autor.nome}, Data: ${autor.data}")
          }
      }
  }
  ```

### Exemplo NaiveMapper: Implementação III

- Eliminar a última restrição: as propriedades de origem e destino partilham o mesmo nome e tipo.
  - Todos os parâmetros podem ser imutáveis agora.
- A ideia é criar uma anotação para mapear os nomes da propriedade.
    - As propriedades `origin` e `country`.
- Por exemplo, a classe ArtirtSpotify contém a anotação `@MapProp("country")` para a propriedade `origin`.
    - Ao obter esta anotação, sabe-se então que `origin` é o mesmo que `country`.
- No código do NaiveMapper, basta então substituir a verificação do nome, na Implementação II, de:
  ```kotlin
  destParam.name == it.name && destParam.type == it.returnType
  ```
- Para:
  ```kotlin
  ( destParam.name == (it.findAnnotation<MapProp>()?.paramName ?: it.name)
    && destParam.type == it.returnType )
  ```
    - `it` corresponde ao objeto de origem, no caso, do tipo `ArtistSpotify`.
    - `destParam` corresponde ao **parâmetro do construtor** da classe de destino, no caso, `Artist`.
- Implementação completa está disponível em [week06/naive-mapper-annotations/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week06/naive-mapper-annotations/)
    - Inclui testes com JUnit agora comparando todas as propriedades.
    - Note que agora a classe de destino `Artist` tem todos os parâmetros obrigatórios (sem inicialização).

### Alvos Use-site

- As anotações podem variar consoante o tipo de elemento.
    - _e.g._, propriedade, parâmetro do construtor, campos (_fields_), entre outros.
- Pode-se, portanto, especificar o alvo _use-site_ (_use-site target_) para um elemento.
    - Uso do alvo antes da anotação com a seguinte sintaxe: `@alvo:Anotacao`.
    - Dois exemplos de alvos:
        - `property`: propriedade,
        - `param`: parâmetro do construtor.
    - Por exemplo, uma anotação que deve ser aplicada apenas à propriedade quando o elemento corresponde também a um parâmetro do construtor:
      ```kotlin
      class Account(
          @property:Color("Blue") @Color("Yellow") var balance: Long,
      )
      ```
- Por omissão, a ordem de aplicação dos alvos é:
    - `param`,
    - `property`
- Acompanha um aviso do compilador: `warning: this annotation is currently applied to the value parameter only, but in the future it will also be applied to property.`
- No Exemplo apresentado:
    - A anotação `Color("Blue")` é aplicada à propriedade `balance` (acessível ao `memberProperties`).
    - A anotação `Color("Yellow")` é aplicada ao parâmetro do construtor (acessível ao `constructors`).
- Por exemplo, considere o seguinte código:
  ```kotlin
  Account::class
    .declaredMemberProperties
    .forEach { prop ->
        prop.annotations.forEach { annot ->
            println("${prop.name} has $annot")
        }
    }
  ```
    - A saída é apenas: `balance has @pt.isel.annotations.Color(label="Blue")` pois corresponde às anotações da propriedade `balance`.
        - A anotação `Color(label="Yellow")` corresponde ao parâmetro do construtor `balance`.
    - Mais exemplos com a classe de exemplo `Account` e a anotação `Color` estão disponíveis em: [week06/annotations-demo/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week06/annotations-demo/)
        - Com vários tipos de testes para compreender vários aspetos de anotações na API de Reflexão do Kotlin.