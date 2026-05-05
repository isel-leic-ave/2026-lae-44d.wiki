# Metaprogramação: Dynamic Mapper

## Naive Mapper Dinâmico

- Usar uma interface `Mapper` (mesma estratégia do `Couter` da aula anterior).
```kotlin
interface Mapper<in T, out R> {
    fun mapFrom(src: T): R

    fun mapFromList(src: List<T>): List<R> {
        // call the mapProm function for each element of the source list.
        return src.stream().map { src: T -> this.mapFrom(src) }.toList()
    }
}
```
- Note que esta interface poder ser implementada pelo `NaiveMapper`.
- Note que é uma interface que trabalha com tipos genéricos.
  - Os tipos genéricos são definidos como `Object` (_type erasure_ da JVM).

### Versão sem Tipo Referência

- Para simplificação, esta versão considera apenas o caso de mapeamento de tipos com campos primitivos ou String.
  - Não considera tipos referência ou listas (próxima aula).
  - Exemplo:
    ```kotlin
    class Artist(
       val id: Int,
       val name: String,
       val kind: String
    )
    ```
- **Objetivo**: escrever uma classe que gera código de mapeamento de um tipo para outro (_mapper_).
- **Metodologia de desenvolvimento**:
  1) Criar uma classe que pode ser um simples `object DynamicMapper`.
  2) Esta classe implementa as seguintes funções:
     - `fun <T : Any, R : Any> loadDynamicMapper(srcType: KClass<T>, destType: KClass<R>): Mapper<T, R>`: função que carrega uma instância de um `Mapper<T, R>`.
       - Ela delega o loadClass para a função `buildMapperClassFile`: será útil quando precisar carregar outros _mappers_ (_e.g._, tipo referência, listas).
     - `private fun <T : Any, R : Any> buildMapperClassFile(src: KClass<T>, dest: KClass<R>): KClass<out Any>`: 
       - função que chama a função de geração do _class-file_ (utilizando Class-file API) e
       - carrega o _class-file_ gerado e retorna o seu `KClass`.
     - `private fun <T : Any, R : Any> buildMapperByteArray(className: String, src: KClass<T>, dest: KClass<R>)`: função que gera o _class-file_.
  3) Implementar a função `buildMapperByteArray`:
     1) Gerar **_baseline_** em Java: _e.g._, `public class ArtistSpotify2ArtistBaseline implements Mapper<ArtistSpotify, Artist>`;
     2) Ver os metadados e bytecode do _baseline_ com `javap -v -p`;
     3) Analisar o que é específico por classe: _e.g._, os parâmetros de construção do objeto a ser mapeado;
     4) Copiar os metadados e bytecode do _baseline_ para a construção do _class-file_ utilizando Class-file API e reflexão para tornar a geração do código generalizada.
- O código está disponível em: [DynamicMapperSimple.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week11/dynamic-mapper-without-reference-type/src/main/kotlin/pt/isel/DynamicMapperSimple.kt)

### Detalhes da Geração do _class-file_

- Código em **Java** do baseline **sem** tipo referência (e listas):
```java
public class ArtistSpotify2ArtistBaseline implements Mapper<ArtistSpotify, Artist> {
    @Override
    public Artist mapFrom(ArtistSpotify src) {
        return new Artist(
                src.getId(),
                src.getName(),
                src.getKind()
        );
    }
}
```

- A seguir, analisar o **bytecode** da classe `ArtistSpotify2ArtistBaseline` (precisa ser compilado antes).
    - Pode ser compilado através do teste `genBytecodeJavaBaselines` no ficheiro [DynamicMapperTest.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main//week11/dynamic-mapper-without-reference-type/src/test/kotlin/pt/isel/DynamicMapperTest.kt).
    - No projeto, os ficheiros _.class_ encontram-se em `week11/dynamic-mapper-without-reference-type/build/classes/java/test`.
    - Comando `javap` no terminal: `javap -v -p ArtistSpotify2ArtistBaseline.class`
- Imitar a criação da classe e dos seus métodos utilizando a API Class-File na função `buildMapperByteArray`.
    - `public ArtistSpotify2ArtistBaseline();`
    - `public java.lang.Object mapFrom(java.lang.Object);`
    - `public pt.isel.Artist mapFrom(pt.isel.ArtistSpotify);`
    - Nesta última, é preciso usar a reflexão para instanciar o objeto a depender do tipo de destino e origem.
- Exemplo para `public pt.isel.Artist mapFrom(pt.isel.ArtistSpotify);`:
    ```javap
      public pt.isel.Artist mapFrom(pt.isel.ArtistSpotify);
        descriptor: (Lpt/isel/ArtistSpotify;)Lpt/isel/Artist;
        flags: (0x0001) ACC_PUBLIC
        Code:
          stack=5, locals=2, args_size=2
             0: new           #17                 // class pt/isel/Artist
             3: dup
             4: aload_1
             5: invokevirtual #21                 // Method pt/isel/ArtistSpotify.getId:()I
             8: aload_1
             9: invokevirtual #25                 // Method pt/isel/ArtistSpotify.getName:()Ljava/lang/String;
            12: aload_1
            13: invokevirtual #28                 // Method pt/isel/ArtistSpotify.getKind:()Ljava/lang/String;
            16: invokespecial #31                 // Method pt/isel/Artist."<init>":(ILjava/lang/String;Ljava/lang/String;)V
            19: areturn
    ```
- Uso da **reflexão**: 
  - Alterar tipo de retorno e parâmetro do método para o descritor das classes de destino e origem respetivamente.
  - `new pt/isel/Artist`: substituir o descritor da classe pelo descritor da classe de destino.
  - O pares `aload_1` e `invokevirtual` correspondem a parte específica que deve ser substituída pela reflexão das propriedades da classe de origem.
    - Usar um `foreach` para cada propriedade na ordem dos parâmetros de construção.
  - `invokespecial`: substituir o descritor da classe pelo descritor da classe de destino.
- Para aproveitar funções da reflexão do `NaiveMapper`, foi criada a classe object `MapperReflectUtils`.
  - A classe `NaiveMapperReflect` corresponde a última implementação do Naive Mapper (`NaiveMapperEnhanced`).
  - Note que esta classe agora implementa a interface `Mapper<T, R>`.