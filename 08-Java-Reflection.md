# Java Reflection

## Java API Reflect

- Descrição da API Java para reflexão.

![Principais classificadores da API de Reflexão de Java](./images/java-reflect.png)

- Correspondente ao `KClass`: `Class`
    - Para obter um objeto `Class` de uma classe: usar `.class`.
        - _e.g._, `MyClass.class`
    - Para obter um objeto `Class` de um objeto: usar o método `getClass()`.
        - Este método faz parte da classe `Object`, que toda a classe herda em Java.
        - _e.g._, `obj.getClass()`
- 3 diferentes implementações dos membros:
    - `Method`: métodos da classe ou interface.
    - `Field`: campos (atributos).
    - `Constructor`: construtores de uma classe (diferente de `Method`).
- Alguns métodos de um objeto `Class`:
    - `String getName()`: nome da classe ou interface.
    - `Field[] getFields()`: obtém um Array de campos públicos (classes e superclasses).
    - `Field[] getDeclaredFields()`: obtém um Array de campos declarados com qualquer visibilidade.
    - `Field getDeclaredField(String)`: obtém um campo declarado a partir de um dado nome.
    - `Method[] getMethods()`: obtém um Array de métodos públicos (classes e superclasses).
    - `Method[] getDeclaredMethods()`: obtém um Array de métodos declarados com qualquer visibilidade.
    - `Method getDeclaredMethod(String, Class[])`: obtém um método declarado a partir de um dado nome e um Array de objetos `Class` correspondente aos parâmetros do método.
- Alguns métodos de um `Field`:
    - `String getName()`: obtém o nome do campo.
    - `Object	get(Object obj)`: obtém o valor de um campo de um objeto específico.
- Alguns métodos de um `Method`:
    - `String getName()`: obtém o nome do método.
    - `int getParameterCount()`: obtém a quantidade de parâmetros do método.
    - `Class<?> getReturnType()`: obtém o objeto Class que representa o valor retornado.
    - `Object	invoke(Object obj, Object... args)`: chama o método para um objeto juntamente aos seus parâmetros e retorna o valor suposto do método.
      - Se o tipo de retorno do método chamado é `void`, então o retorno é `null`.
- Demonstrações de uso da API Reflect Java em: [week05/reflection-java-demo/SampleClass.java](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week05/reflection-java-demo/SampleClass.java)

### Java API Reflect no Kotlin

- A API Reflect do Java pode ser utilizada pelo Kotlin.
- A partir de um objeto `KClass<T>`, pode-se obter a reflexão Java a partir de `.java`
- Exemplo de uso da Java API Reflect no kotlin em: [week05/logger-basic/src/main/kotlin/pt/isel/LoggerJava.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week05/logger-basic/src/main/kotlin/pt/isel/LoggerJava.kt)
  - Objetivo é fazer o mesmo que o Logger de Kotlin, apresentando as propriedades de classes em Kotlin, explorando os campos e os métodos _getters_.

### Exemplo Logger em Java

- Implementação disponível em: [week05/logger-basic/src/main/java/pt/isel/Logger.java](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week05/logger-basic/src/main/java/pt/isel/Logger.java)