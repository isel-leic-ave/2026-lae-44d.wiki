# Melhoria de Desempenho do Naive Mapper e Microbenchmarking

## Melhorias do Naive Mapper

- Algumas melhorias já foram realizadas nas versões anteriores da classe `NaiveMapper`, como:
  - Preprocessamento dos construtores de destino numa propriedade da classe (no código, `destCtor`);
  - Preprocessamento do mapeamento entre parâmetros construtores e propriedades numa propriedade da classe (no código, `args`).
  - Estes preprocessamentos evitam o recálculo destas variáveis dentro das funções.
- Novas melhorias da função `mapFrom(src: Any) : T` de `NaiveMapperEnhanced`:
       1) Uso de preprocessamento para gerar **funções de mapeamento específicas** para cada tipo.
          - Substitui a função `parser` anterior do `NaiveMapper`.
          - Esta tem a melhoria de desempenho mais representativa.
       2) Usa uma **fábrica de instâncias** `NaiveMapperEnhanced`.
          - Esta fábrica (_cache_) armazena os componentes num _map_ que mapeia um par `(src, dest)` para uma instância `NaiveMapperEnhanced`.
          - Isto evita que os construtores e argumentos para o `callBy()` sejam recalculados.

### Melhoria do Naive Mapper: Geração de Funções de Parser Específicas

- Ter um `data class` para representar as informações de uma propriedade:
```kotlin
data class PropInfo(
    val srcProp: KProperty<*>,
    val destParam: KParameter,
    val mapPropValue: (Any?) -> Any?, // specific parser
)
```
- Definição de uma lista de informações de uma propriedade:
  - Com o propósito de computar apenas uma vez quando o Mapper é instanciado.

```kotlin
    private val propInfoList: List<PropInfo> = args.map { (param, prop) ->
        // prop is KProperty<*>?, but we know it's not null due to args' filter
        val parseProp = buildParseProp(prop!!.returnType, param.type)
        PropInfo(prop, param, parseProp)
    }
```

- Função de construção do mapeamento específico de uma propriedade:
  - É similar à função `parser` anterior, mas agora retorna uma função de mapeamento específica para os tipos do argumento.
```kotlin
    private fun buildParseProp(propType: KType, paramType: KType): (Any?) -> Any? {
        val propKlass = propType.classifier as KClass<*>
        val paramKlass = paramType.classifier as KClass<*>
    
        // Primitive or String case
        if(propKlass.java.isPrimitive || paramKlass == String::class) {
            return { propValue -> propValue }
        }
        // List case:
        if (propKlass == List::class && paramKlass == List::class) {
            val propElemKlass = propType.arguments[0].type!!.classifier as KClass<*>
            val paramElemKlass = paramType.arguments[0].type!!.classifier as KClass<*>
            val mapper = mapper(propElemKlass, paramElemKlass)
            return { propValue ->
                (propValue as List<*>).map {
                    it?.let { mapper.mapFrom(it) }
                    //if(it == null) null else mapper.mapFrom(it) // The same
                }
            }
        }
        // Reference case:
        val mapper = mapper(propKlass, paramKlass)
        return { propValue -> propValue?.let { mapper.mapFrom(it) } }
        //return { propValue -> if(propValue == null) null else mapper.mapFrom(propValue) } // The same
        // TODO: Other cases (e.g., Array, Maps, Enum) need to be implemented
    }
```

#### Novo Funcionamento do `mapFrom()`

- Uso da lista `propInfoList` para criar os argumentos do `callby` sobre o `src`.
    - Esta lista deve ser percorrida para gerar o _Map_ para todos os parâmetros construtores da classe de destino.

```kotlin
fun mapFrom(src: Any) : T {
    val arguments: Map<KParameter, Any?> = propInfoList.associate {
        val propValue = it.srcProp.call(src)
        it.destParam to it.mapPropValue(propValue)
    }
    return destCtor.callBy(arguments)
}
```

### Melhoria do Naive Mapper: Fábrica de `NaiveMapper`

- A melhoria é implementada através dum `companion object`.
- O objeto estático `mappers` armazena um mapa dum par `(src, dest)` para uma instância `NaiveMapperEnhanced`.
- Sempre que houver um mapeamento de um tipo `src` para um tipo `dest`, o objeto `NaiveMapperEnhanced` já estará instanciado.
  - E também com os argumentos usados pela função `mapFrom()` já computados (o que antes era custoso).
```kotlin
class NaiveMapperEnhanced<T : Any> private constructor(val srcType: KClass<*>, val destType:KClass<T>) {
    companion object {
        private val mappers = mutableMapOf< Pair<KClass<*>, KClass<*>>, NaiveMapperEnhanced<*> >()

        fun <T : Any> mapper(srcType: KClass<*>, destType: KClass<T>): NaiveMapperEnhanced<T> {
            return mappers.getOrPut(srcType to destType) {
                NaiveMapperEnhanced(srcType, destType)
            } as NaiveMapperEnhanced<T>
        }
    }
    // ...
}
```

- A função estática `mapper` implementa a fábrica de instâncias:
  - Ela **obtém ou insere** uma instância `NaiveMapperEnhanced` de/para um par `(src, dest)`.
  - Note que a classe `NaiveMapperEnhanced` não deve permitir a criação de instâncias externamente, sendo o **construtor privado**.


## Microbenchmarking Comparativo

- Comparação dos _benchmarks_ de 3 soluções:
    1) `fun <T : Any> Any.mapTo(dest: KClass<T>) : T`: função de extensão de `Any`, para mapear um objeto origem _src_ para o destino _dest_.
        - Problema de desempenho:
    2) função `mapFrom(src: Any) : T` de uma classe `NaiveMapper`: para cada instância do `NaiveMapper`, selecionam-se os construtores e geram-se os argumentos para o `callBy()`.
        - `callBy()` é responsável por gerar o objeto de destino, o que é feito recursivamente.
    3) M da função `mapFrom(src: Any) : T` de `NaiveMapperEnhanced`:
       1) Uso de preprocessamento para gerar funções de mapeamento específicas para cada tipo.
       2) Usa uma **fábrica** (_cache_) de instâncias `NaiveMapperEnhanced`.

### Ficheiro de Benchmark das 3 Soluções

```kotlin
@BenchmarkMode(Mode.AverageTime) // Measure execution time per operation
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@State(Scope.Benchmark)
open class NaiveMapperBenchmark {
    private val source = ArtistSpotify("Pearl Jam", "Band", Country("USA", "English"), listOf(
            Song("Jeremy", 1991),
            Song("Alive", 1991),
            Song("Daughter", 1993),
            // ...
        )
    )
    val mapper = NaiveMapper(ArtistSpotify::class, Artist::class)
    val mapperEnhanced = NaiveMapperEnhanced.mapper(ArtistSpotify::class, Artist::class)

    @Benchmark
    fun mapArtistSpotifyToArtistMapTo(blackhole: Blackhole) {
        val dest = source.mapTo(Artist::class)
        blackhole.consume(dest)
    }
    @Benchmark
    fun mapArtistSpotifyToArtistNaiveMapper(blackhole: Blackhole) {
        val dest: Artist = mapper.mapFrom(source)
        blackhole.consume(dest)
    }
    @Benchmark
    fun mapArtistSpotifyToArtistNaiveMapperEnhanced(blackhole: Blackhole) {
        val dest: Artist = mapperEnhanced.mapFrom(source)
        blackhole.consume(dest)
    }
}
```

- Note que apenas as funções de mapeamento são medidas.
  - Os objetos iniciais são instanciados externamente aos _benchmarks_.
- O código dos _benchmarks_ está disponível em [week09/naive-mapper-bench/](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week09/naive-mapper-bench/).
- Compilação dos _benchmarks_ no terminal (a partir de `week09/naive-mapper-bench/`):
```bash
../../gradlew :week09:naive-mapper-bench:clean :week09:naive-mapper-bench:jmhJar
```
- Execução dos _benchmarks_ em linha de comando (a partir de `week09/naive-mapper-bench/`):
```bash
java -jar build/libs/sample18-naivemapper-jmh-jmh.jar -f 1 -i 10 -r 2 -wi 4 -w 1
```

- Exemplo da parte final de uma saída do _benchmark_ (teste mapeando 1 `ArtistSpotify` com 11 músicas):
```text
Benchmark                                                         Mode  Cnt      Score      Error  Units
NaiveMapperBenchmark.mapArtistSpotifyToArtistMapTo                avgt   10  73702.390 ? 2014.686  ns/op
NaiveMapperBenchmark.mapArtistSpotifyToArtistNaiveMapper          avgt   10  61490.196 ? 2232.809  ns/op
NaiveMapperBenchmark.mapArtistSpotifyToArtistNaiveMapperEnhanced  avgt   10   1220.640 ?   43.723  ns/op
```
  - `mapArtistSpotifyToArtistMapTo` é a primeira solução completa utilizando a função de extensão `mapTo()`.
  - `mapArtistSpotifyToArtistNaiveMapper` é a segunda solução completa utilizando a função `mapFrom()` da classe `NaiveMapper`.
  - `mapArtistSpotifyToArtistNaiveMapperEnhanced` é a última solução completa utilizando a função `mapFrom()` da classe `NaiveMapperEnhanced`.
    - Esta versão foi de aproximadamente 50 vezes mais rápida que a solução `NaiveMapper`,
    - e aproximadamente 60 vezes mais rápida que a solução `mapTo()` para o exemplo testado.