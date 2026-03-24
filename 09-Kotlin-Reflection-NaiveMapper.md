# Kotlin Reflection: _NaiveMapper_

## Descrição do _NaiveMapper_

- Aplicação de exemplo, chamada `NaiveMapper`, será usada agora para ilustrar mais um uso da Reflexão.
    - Este exemplo inspira-se em bibliotecas como o AutoMapper ou o MapStruct.
    - Faz o mapeamento de dados entre objetos de diferentes tipos.
        - _i.e._, copia valores automaticamente de propriedades/campos de um objeto para propriedades/campos correspondentes de outro objeto.
    - Útil para implementar objetos de transferência de dados (DTO - _data transfer objects_), modelos de domínio ou modelos de visualização.

### Um Exemplo de Motivação

- DTO ArtistMb: objeto que representa um artista em MusicBraiz.
- DTO ArtistSpotify: objeto que representa um artista no Spotify.
- Artist: objeto que representa um artista no domínio Artist.

![Funções toArtist() auxiliares para mapear DTOs para a entidade de domínio Artist](./images/dto-artists.png)

- Mapeamento manual: é preciso especificar cada nome de propriedade ao criar o objeto de domínio `Artist`.
  ````kotlin
  fun ArtistMb.toArtist() = Artist(name, from, /* other properties */)
  // ...
  fun ArtistSpotify.toArtist() = Artist(name, origin, /* other properties */)
  ````
- Precisamos de um mapeamento automático.
    - `val artist = artistMb.mapTo(Artist::class)`
    - `val artist = artistSpotify.mapTo(Artist::class)`

## Objetivos Gerais do NaiveMapper

- **Objetivo**: gerar uma instância da classe domínio (destino) associando os valores do objeto da classe de origem que partilham a mesma propriedade.
- **Etapas de implementação**:
    1) Gerar a instância alvo através de um construtor da classe de destino;
    2) Associar as propriedades relacionadas: copiar os valores da instância da classe de origem para a instância da classe alvo;
    3) Retornar a instância alvo criada com os valores de origem associados.

## Implementação I

- Versão 1: consideram-se as seguintes restrições:
  - O tipo de destino deve ter um construtor sem parâmetros (_i.e._, para usar `createInstance()`);
  - As propriedades de destino são mutáveis.
  - As propriedades de origem e destino partilham o mesmo nome e tipo.
- Implementa a função de extensão `fun <T : Any> Any.mapToProps(dest: KClass<T>) : T`
- Através do uso de propriedades mutáveis, _i.e._ `KMutableProperty`.

- Implementação disponível em [week06/naive-mapper/src/main/kotlin/NaiveMapper-v1.0.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week06/naive-mapper/src/main/kotlin/NaiveMapper-v1.0.kt)
    - Apenas a função de teste `mapArtistSpotifyToArtistMutable` testa a função de extensão `mapToProps`.
    - Este teste faz o mapeamento de `ArtistSpotify` para `ArtistMutable` (onde as propriedades são mutáveis).
- Note o uso do `setter`: é usado para alterar o valor de uma propriedade existente e mutável.
  ```kotlin
  // ...
  if(destProp != null && destProp is KMutableProperty<*>) {
    val srcValue = srcProp.call(this)
    destProp.setter.call(target, srcValue)
  }
  // ...
  ```

## Implementação II

- Versão 2: através do uso de parâmetros construtores.
    - Elimina as restrições 1 e 2 da Implementação I, pois agora cria-se o objeto a partir do construtor com parâmetros (não usa _createInstance_).
        - Logo, o tipo de destino pode ter construtores com parâmetros e as propriedades podem ser imutáveis (exceto pelos parâmetros com nomes diferentes).
    - Chama construtor via função _callBy_: `fun callBy(args: Map<KParameter, Any?>): R`
- Implementa a função de extensão `fun <T : Any> Any.mapTo(dest: KClass<T>) : T`
- `fun callBy(args: Map<KParameter, Any?>): R`
    - Chama o _callable_ (no caso, o construtor) com um mapeamento dos parâmetros (`KParameter`) para os seus valores (`Any?`).
        - No exemplo, esse mapeamento precisa ser gerado.
        - Foram usados apenas os parâmetros obrigatórios (não opcionais).
    - Exemplo de um mapeamento para as classes de exemplo (`NaiveMapperTest.pt`) do domínio _Artist_:
      ```text
      parameter #0 name ... -> Muse
      parameter #2 kind ... -> Band
      ```
- Implementação também disponível em [week06/naive-mapper/src/main/kotlin/NaiveMapper-v2.0.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week06/naive-mapper/src/main/kotlin/NaiveMapper-v2.0.kt)
- Versão 2.1 (melhoria) disponível em:  [week06/naive-mapper/src/main/kotlin/NaiveMapper.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week06/naive-mapper/src/main/kotlin/NaiveMapper.kt)
    - É um exemplo similar, mas com a declaração da classe _NaiveMapper_.
    - Neste caso, o tipo de origem e de destino são parâmetros construtores desta classe.
    - Os argumentos do _callby_ não são recalculados para um mesmo _NaiveMapper_.