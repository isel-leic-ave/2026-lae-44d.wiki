# Metaprogramação: Naive Mapper com Tipo Referência e Listas

## Mapper Dinâmico com Tipo Referência e Listas

- Código do baseline **com** tipo referência e listas:
  - Tipo referência: mapeamento `Country` → `State`, como exemplo.
  - Lista de `Songs` para lista de `Tracks`, como exemplo.

- Código da interface `Mapper` inclui um método chamado `mapFromList` que usa `mapFrom` para mapear cada elemento da lista:
```kotlin
interface Mapper<in T, out R> {
  fun mapFrom(src: T): R

  fun mapFromList(src: List<T>): List<R> {
    // call the mapProm function for each element of the source list.
    return src.stream().map { src: T -> this.mapFrom(src) }.toList()
  }
}
```

### Baseline

- O _baseline_ em **Java** para gerar os _bytecodes_ necessários corresponde a:

```java
public class ArtistSpotify2ArtistBaseline implements Mapper<ArtistSpotify, Artist> {
    
    private static Map< Pair< Class<?>, Class<?> >, Mapper<?, ?> > mappers = Map.ofEntries(
        entry(new Pair<>(Country.class, State.class), new Country2StateBaseline()),
        entry(new Pair<>(Song.class, Track.class), new Song2TrackBaseline())
    );

    private static <T, R> Mapper<T, R> loadMapper(Class<T> srcType, Class<R> destType) {
        return (Mapper<T, R>) mappers.get(new Pair<>(srcType, destType));
    }

    @Override
    public Artist mapFrom(ArtistSpotify src) {
        return new Artist(
            src.getName(),
            src.getKind(),
            src.getId(),
            loadMapper(Country.class, State.class).mapFrom(src.getCountry()),
            loadMapper(Song.class, Track.class).mapFromList(src.getSongs())
        );
    }
}

class Country2StateBaseline implements Mapper<Country, State> {

    @Override
    public State mapFrom(Country src) {
        return new State(src.getName(), src.getIdiom());
    }
}

class Song2TrackBaseline implements Mapper<Song, Track> {

    @Override
    public Track mapFrom(Song src) {
        return new Track(src.getName(), src.getYear());
    }
}
```
- **Apenas o método `mapFrom` é relevante para a geração de bytecode**.
- Membros e classes auxiliares:
  - Campo estático `mappers`: é um `Map` que relaciona um par de classes para um Mapper específico para o _baseline_: 
    - (`Country`, `State`) → `Country2StateBaseline()`
    - (`Song`, `Track`) → `Song2TrackBaseline()`
  - Função estática `loadMapper`: serve de apoio a função `loadDynamicMapper`, que retorna um `Mapper` para os novos tipos.
- Note que este _baseline_ é funcional e pode ser testado.
  - Há um teste JUnit para ele.

### Implementação do Dynamic Mapper

- A função `laodDynamicMapper` tem uma papel importante agora:
  - Ela será responsável por retornar um novo `Mapper` conforme os tipos de origem e destino.
  - _e.g._, quando ocorrer o mapeamento do tipo referência `Country` para `State`, o `loadDynamicMapper` deve retornar uma instância `Country2State()`.
    - A classe `Country2State` foi construída previamente através da API Class-file na função `buildMapperByteArray`.
- O código completo está disponível em: [week12/dynamic-mapper/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week12/dynamic-mapper/)
  - A geração de código encontra-se na classe _object_ `DynamicMapper` (conforme mostrado na aula anterior).
- Para a geração das classes do tipo `Mapper`, seguir a mesma metodologia da aula anterior e **adicionar a seguinte função a `DynamicMapper`**:
  ```kotlin
  @JvmStatic
  fun <T : Any, R : Any> loadDynamicMapper(
        srcType: Class<T>,
        destType: Class<R>,
  ) = loadDynamicMapper(srcType.kotlin, destType.kotlin)
  ```
  - Esta função é uma sobrecarga da função `loadDynamicMapper` para aceitar origem e destino do tipo `Class` (_Java Reflection_).
  - Esta função chama então `loadDynamicMapper` com os parâmetros convertidos para `KClass`.
  - **IMPORTANTE**: note que a função precisa da anotação `@JvmStatic` para tornar a função `loadDynamicMapper` capaz de ser chamada pelo `invokestatic`.

### Imitação do Baseline

- **Análise do novo bytecode** com o carregamento de `Mapper` para tipo referência e para elementos de uma lista:
  - Compilação feita a partir do `gradlew` (a partir do subprojeto): `../../gradlew :week12:dynamic-mapper:build` 
  - Análise de bytecode (a partir do subprojeto): `javap -v -p build/classes/java/test/pt/isel/ArtistSpotify2ArtistBaseline.class`
```javap
  public pt.isel.Artist mapFrom(pt.isel.ArtistSpotify);
    descriptor: (Lpt/isel/ArtistSpotify;)Lpt/isel/Artist;
    flags: (0x0001) ACC_PUBLIC
    Code:
      stack=8, locals=2, args_size=2
         0: new           #26                 // class pt/isel/Artist
         3: dup
         4: aload_1
         5: invokevirtual #28                 // Method pt/isel/ArtistSpotify.getId:()I
         8: aload_1
         9: invokevirtual #34                 // Method pt/isel/ArtistSpotify.getName:()Ljava/lang/String;
        12: aload_1
        13: invokevirtual #38                 // Method pt/isel/ArtistSpotify.getKind:()Ljava/lang/String;
        16: ldc           #41                 // class pt/isel/State
        18: ldc           #43                 // class pt/isel/Country
        20: invokestatic  #45                 // Method loadMapper:(Ljava/lang/Class;Ljava/lang/Class;)Lpt/isel/Mapper;
        23: aload_1
        24: invokevirtual #49                 // Method pt/isel/ArtistSpotify.getOrigin:()Lpt/isel/State;
        27: invokeinterface #53,  2           // InterfaceMethod pt/isel/Mapper.mapFrom:(Ljava/lang/Object;)Ljava/lang/Object;
        32: checkcast     #43                 // class pt/isel/Country
        35: ldc           #56                 // class pt/isel/Song
        37: ldc           #58                 // class pt/isel/Track
        39: invokestatic  #45                 // Method loadMapper:(Ljava/lang/Class;Ljava/lang/Class;)Lpt/isel/Mapper;
        42: aload_1
        43: invokevirtual #60                 // Method pt/isel/ArtistSpotify.getSongs:()Ljava/util/List;
        46: invokeinterface #64,  2           // InterfaceMethod pt/isel/Mapper.mapFromList:(Ljava/util/List;)Ljava/util/List;
        51: invokespecial #68                 // Method pt/isel/Artist."<init>":(ILjava/lang/String;Ljava/lang/String;Lpt/isel/Country;Ljava/util/List;)V
        54: areturn
```
- Identificação de partes do bytecode:
  - Criação de objeto novo de destino (aula passada):
    ```javap
      0: new           #26                 // class pt/isel/Artist
      3: dup
    ```
  - Cópia do conteúdo do objeto de origem para o de destino (aula passada):
    ```javap
      4: aload_1
      5: invokevirtual #28                 // Method pt/isel/ArtistSpotify.getId:()I
      8: aload_1
      9: invokevirtual #34                 // Method pt/isel/ArtistSpotify.getName:()Ljava/lang/String;
     12: aload_1
     13: invokevirtual #38                 // Method pt/isel/ArtistSpotify.getKind:()Ljava/lang/String;
    ```
  - Tipo referência:
    ```javap
     16: ldc           #41                 // class pt/isel/State
     18: ldc           #43                 // class pt/isel/Country
     20: invokestatic  #45                 // Method loadMapper:(Ljava/lang/Class;Ljava/lang/Class;)Lpt/isel/Mapper;
     23: aload_1
     24: invokevirtual #49                 // Method pt/isel/ArtistSpotify.getOrigin:()Lpt/isel/State;
     27: invokeinterface #53,  2           // InterfaceMethod pt/isel/Mapper.mapFrom:(Ljava/lang/Object;)Ljava/lang/Object;
     32: checkcast     #43                 // class pt/isel/Country
    ```
  - Lista:
    ```javap
     35: ldc           #56                 // class pt/isel/Song
     37: ldc           #58                 // class pt/isel/Track
     39: invokestatic  #45                 // Method loadMapper:(Ljava/lang/Class;Ljava/lang/Class;)Lpt/isel/Mapper;
     42: aload_1
     43: invokevirtual #60                 // Method pt/isel/ArtistSpotify.getSongs:()Ljava/util/List;
     46: invokeinterface #64,  2           // InterfaceMethod pt/isel/Mapper.mapFromList:(Ljava/util/List;)Ljava/util/List;
    ```
- Para cada parâmetro do construtor, é preciso diferir entre:
  1) tipo simples: primitivos, String;
  2) tipo `List`;
  3) tipo referência (caso _default_).
- **Imitar o carregamento de um tipo referência**:
  - Alterar apenas o `ìnvokeestatic`:
    - Ao invés de chamar o `loadMapper`, irá chamar o `loadDynamicMapper` da classe `pt.isel.DynamicMapper`.
  - Na criação do objeto de destino (_e.g._, `Artist`), carrega-se um `Mapper` para chamar o **método `mapFrom()`**.
    - Os tipos do método são apagados (tipo `Object`).
    - Depois é feito um `checkcast` para o tipo correto (e.g., `Country`).
  - Note que:
    - `srcProp` é a propriedade (`KProperty`) de origem e `destParam` é o parâmetro (`KParamter`) de destino.
    - a função de extensão `descriptor` de um `KClass` devolve o seu descritor. 
  ```kotlin
    // Object Case
    cob.ldc(cob.constantPool().classEntry(srcProp.returnType.descriptor()))
    cob.ldc(cob.constantPool().classEntry(destParam.type.descriptor()))
    cob.invokestatic(
        DynamicMapper::class.descriptor(),
        "loadDynamicMapper",
        MethodTypeDesc.of(
            Mapper::class.descriptor(),
            Class::class.descriptor(),
            Class::class.descriptor()
        ),
    )
    cob.aload(1)
    cob.invokevirtual(
        src.descriptor(),
        srcProp.javaGetter?.name,
        MethodTypeDesc.of(srcProp.returnType.descriptor())
    )
    cob.invokeinterface(
        Mapper::class.descriptor(),
        "mapFrom",
        MethodTypeDesc.of(CD_Object, CD_Object),
    )
    cob.checkcast(destParam.type.descriptor())
  ```
- **Imitar o carregamento de um tipo lista**:
  - Também chamar o método  `loadDynamicMapper` da classe `DynamicMapper` ao invés de `loadMapper` do baseline.
  - Note que:
    - `elemSrcType`: representa o tipo da lista de origem (_e.g._, `Song`);
    - `elemDestType`: representa o tipo da lista de destino (_e.g._, `Track`);
  - Na criação do objeto de destino (_e.g._, `Artist`), carrega-se o `Mapper` para chamar o **método `mapFromList()`**;
    - Este método faz o mapeamento da lista de origem (_e.g._, `List<Song>`) para a lista de destino (_e.g._, `List<Track>`).
    - Portanto, o tipo dos argumentos é `List`.
```kotlin
  val elemSrcType = srcProp.returnType.arguments[0].type
  val elemDestType = destParam.type.arguments[0].type
  cob.ldc(cob.constantPool().classEntry(elemSrcType?.descriptor()))
  cob.ldc(cob.constantPool().classEntry(elemDestType?.descriptor()))
  cob.invokestatic(
      DynamicMapper::class.descriptor(),
      "loadDynamicMapper",
      MethodTypeDesc.of(
          Mapper::class.descriptor(),
          Class::class.descriptor(),
          Class::class.descriptor()
      ),
  )
  cob.aload(1)
  cob.invokevirtual(
      src.descriptor(),
      srcProp.javaGetter?.name,
      MethodTypeDesc.of(srcProp.returnType.descriptor())
  )
  cob.invokeinterface(
      Mapper::class.descriptor(),
      "mapFromList",
      MethodTypeDesc.of(List::class.descriptor(), List::class.descriptor()),
  )
```
## Microbenchmarking

- Código do _microbenchmarking_ (mapeamento de `ArtistSpotify` com 11 `Songs` para `Artist`):
```kotlin
@BenchmarkMode(Mode.AverageTime) // Measure execution time per operation
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@State(Scope.Benchmark)
open class NaiveMapperBenchmark {
    private val source = ArtistSpotify(1,"Pearl Jam", "Band", State("USA", "English"), listOf(Song("Jeremy", 1991), /*...*/))

    val mapper = NaiveMapperReflect.mapper(ArtistSpotify::class, Artist::class)
    val mapperDynamic = DynamicMapper.loadDynamicMapper(ArtistSpotify::class, Artist::class)
    val mapperBaseline = ArtistSpotify2ArtistBaseline()

    @Benchmark
    fun mapArtistSpotifyToArtistManually(blackHole: Blackhole) {
        val dest = Artist(
            source.id,
            source.name,
            source.kind,
            Country(source.origin.name, source.origin.idiom),
            source.songs.map{ Track(it.name, it.year) }
        )
        blackHole.consume(dest)
    }
    @Benchmark
    fun mapArtistSpotifyToArtistUsingBaselineMapperJava(blackHole: Blackhole) {
      val dest: Artist = mapperBaseline.mapFrom(source)
      blackHole.consume(dest)
    }
    @Benchmark
    fun mapArtistSpotifyToArtistUsingDynamicMapper(blackHole: Blackhole) {
      val dest: Artist = mapperDynamic.mapFrom(source)
      blackHole.consume(dest)
    }
    @Benchmark
    fun mapArtistSpotifyToArtistUsingNaiveMapperReflect(blackHole: Blackhole) {
        val dest: Artist = mapper.mapFrom(source)
        blackHole.consume(dest)
    }
}
```
- Resultado comparativo das seguintes execuções:
1) Mapeamento estático (manual) de um `ArtistSpotify` para um `Artist`;
2) Mapeamento utilizando o baseline de um `ArtistSpotify` para um `Artist`;
3) Mapeamento de um `ArtistSpotify` para um `Artist` com geração dinâmica de código;
4) Mapeamento com reflexão de um `ArtistSpotify` para um `Artist`.

```text
Benchmark                                                             Mode  Cnt     Score    Error  Units
NaiveMapperBenchmark.mapArtistSpotifyToArtistManually                 avgt   10    41.166 ?  0.875  ns/op
NaiveMapperBenchmark.mapArtistSpotifyToArtistUsingBaselineMapperJava  avgt   10    55.556 ?  0.997  ns/op
NaiveMapperBenchmark.mapArtistSpotifyToArtistUsingDynamicMapper       avgt   10    77.129 ?  1.295  ns/op
NaiveMapperBenchmark.mapArtistSpotifyToArtistUsingNaiveMapperReflect  avgt   10  1229.696 ? 40.349  ns/op
```

- Resultado de tempo do mapeamento com geração dinâmica de código é muito próximo do mapeamento estático (diretamente através classe específica) e do baseline.
  - Ainda há um pouco de reflexão na função `loadDynamicRepo` (e.g., conversão de `Class` para `KClass`), mas a execução é satisfatoriamente rápida.