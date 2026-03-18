# Kotlin Reflection

## Kotlin Reflection: Exemplo Logger

- _**Logger**_: criar uma função de extensão chamada `Appendable.log(obj: Any)`.
    - Inclui a função `log` a todos os elementos do tipo `Appendable` (_e.g._, `StringBuilder`, `PrintStream`).
    - A função recebe um objeto e adiciona a um `Appendable` informações sobre o tipo do objeto, nome das propriedades e seus respetivos valores.
    - As informações são adicionadas através da função `appendLine()` do próprio `Apeendable`.
    - Exemplo para um objeto `Person("Maria", "Portugal")`:
      ```text
      Object of Type Person
       - country: Portugal
       - name: Maria
      ```

1) Definição da função de extensão:
  ```kotlin
  fun Appendable.log(obj: Any) {
      // To do
  }
  ```
2) Implementação da função:
  ```kotlin
  fun Appendable.log(obj: Any) {
    this.appendLine("Object of Type ${obj::class.simpleName}")
    obj::class.memberProperties.forEach { prop ->
      this.appendLine("  - ${prop.name}: ${prop.call(obj)}")
    }
  }
  ```

3) Algumas propriedades refletidas podem não estar acessível pela JVM (relativo à visibilidade).
    - Para torná-lo acessível para a JVM, pode-se alterar a acessibilidade da propriedade.
    - Propriedade `isAccessible: Boolean` do `KCallable` disponível em `kotlin.reflect.jvm`.
        - Isto altera a acessibilidade apenas para a JVM.

  ```kotlin
  fun Appendable.log(obj: Any) {
    this.appendLine("Object of Type ${obj::class.simpleName}")
    obj::class.declaredMemberProperties.forEach { prop ->
      prop.isAccessible = true
      this.appendLine("  - ${prop.name}: ${prop.call(obj)}")
    }
  }
  ```

- Exemplo está disponível em [week05/logger-basic/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week05/logger-basic/)
    - Este exemplo é um subprojeto Gradle com alguns testes de unidade predefinidos.

### KCallable e KParameter

- `KCallable`: representa um membro "chamável", como função ou propriedade.
    - Algumas propriedades (da classe base `KCallable`):
        - `name`: nome do _callable_.
        - `parameters: List<KParameter>`: lista de parâmetros.
        - `returnType: KType`: corresponde a informações sobre os valores retornados.
            - `KType` possui a propriedade `classifier` que retorna o `KClassifier` do tipo (_i.e._, obtém a classe correspondente ao tipo).
            - `KClassifier` é o tipo base de `KClass`.
- `KParameter`: representa um parâmetro passado a uma função ou a uma propriedade _getter/setter_.
    - Algumas propriedades:
        - `name`: nome do parâmetro declarado no código-fonte.
        - `kind`: categoria a qual o parâmetro pertence, como uma instância (INSTANCE) ou um valor (VALUE).
            - Há também a categoria _extension receiver_ (EXTENSION_RECEIVER)
        - `type`: tipo do parâmetro no sistema de tipos da linguagem.
- Exemplo que mostra tais propriedades: [week05/kparameters-demo/SampleKParameter.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week05/kparameters-demo/SampleKParameter.kt)
  - Compilar: `kotlinc -cp . SampleKParameter.kt`
  - Executar: `kotlin SampleKParameterKt`
- Nota: em Kotlin, funções de instância (não `static`) têm sempre o primeiro argumento implícito representando o `this` (o _receiver_).