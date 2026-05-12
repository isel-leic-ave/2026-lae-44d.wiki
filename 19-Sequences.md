# Sequências

## Introdução a Sequências

- _Collection Pipeline_: padrão de programação em que se organiza alguma computação como uma sequência de operações.
  - Cada operação produz uma coleção que alimenta a seguinte.
  - Em Kotlin, há as coleções tradicionais (interface `Collection` que herda de um `Iterable`; _e.g._, `List` herda de `Collection`)
  - Em Kotlin, há também as sequências (interface `Sequence`)
  - Em Java, os _Streams_ (interface `Stream`)
- **Sequência**: é um tipo de _Collection Pipeline_ com algumas características diferentes das coleções tradicionais.
    - Elas **produzem** cada elemento apenas no momento em que ele é solicitado durante a iteração.
- A maioria das bibliotecas de linguagens de programação que provêem **sequências** concordam em ter:
    - **Geradores**: funcionalidades para gerar os elementos.
    - Primitiva **_yield_**: para inserir um elemento.
- Em Kotlin, _Sequences_ são implementadas via funções suspensas.
    - Uso de co-rotinas: _suspend functions_
- Documentação em Kotlin: [_Sequences_](https://kotlinlang.org/docs/sequences.html)

## Características de Sequências

- A seguir, serão apresentadas as principais características de **sequências**.
  - Legibilidade,
  - Nome das operações,
  - Avaliação _eager_ _vs._ _lazy_,
  - Extensibilidade (próxima aula),
  - Abordagem de acesso: _pull_ _vs._ _push_ (próxima aula).

- Serão também apresentados exemplos de códigos utilizando a _API World Weather Online_ disponível em http://api.worldweatheronline.com
    - Esta API provê um histórico do clima de diversas cidades pelo mundo, com informações como:
        - temperatura,
        - descrição do clima,
        - humidade,
        - precipitação,
        - velocidade do vento,
        - cobertura de nuvens.
    - Os dados podem ser obtidos diretamente da API _online_ ou de uma _cache_ local (armazenada em ficheiro na diretoria _resources_).
    - A classe de dados [Weather.kt](week12/sequences/src/main/kotlin/pt/isel/weather/Weather.kt) contém os principais dados selecionados da API.
        - Além de duas propriedades sem _backing field_: _isSunny_ e _isRainy_, implementadas como funções _getter_.
        - Contém também uma função de extensão de uma `String` que faz o _parser_ de uma linha dum CSV e gera um objeto `Weather`.
    - A classe [WeatherWebApi.kt](week12/sequences/src/main/kotlin/pt/isel/weather/WeatherWebApi.kt) contém métodos para:
        - acessar a API Web;
        - gravar dados da API Web em ficheiro (_cache_ local);
        - acessar a API Web e fazer _parser_ dos dados para uma lista de Weather (`List<Weather>`);
        - acessar dados da cache local (ficheiro) e fazer _parser_ dos dados para uma lista de Weather (`List<Weather>`).

### Legibilidade

- Os **pipelines de sequências** permitem que os programadores encadeiem transformações nos dados.
    - A saída de cada cálculo se torna a entrada para a etapa seguinte (pipeline).
    - Isto permite uma boa **legibilidade** com código.
- Exemplo de um pipeline de sequência em Kotlin que obtém 5 temperaturas de dias ensolarados.
    ```kotlin
    val top5temps = pastWeather
        .filter(Weather::isSunny)
        .map(Weather::celsius)
        .take(5)
    ```
- Comparação de legibilidade com a abordagem imperativa:
  ```kotlin
  val top5temps = mutableListOf<Int>()
  for (w in pastWeather) {
      if (w.isSunny) {               // <=> filter
          top5temps.add(w.celsius)   // <=> map
          if (top5temps.size >= 5) { // <=> take
              break
          }
      }
  }
  ```

### Nomes de Operações

- Os nomes das operações das sequências tendem a ter diferentes terminologias entre as diferentes linguagens de programação que implementam _Sequences_.
- Exemplo em C#:
    ```cs
    var top5temps = pastWeather
        .Where(weather => weather.IsSunny)
        .Select(weather => weather.Celsius)
        .Take(5)
    ```
    - Onde:
        - `Where` faz o filtro (filter);
        - `Select` faz o mapeamento (map).

### _Composability_ (Componibilidade): encadeamento de métodos _vs._ funções aninhadas

- Os exemplos de sequências apresentados até então são encadeamento de métodos (_method chaining_).
    - O objeto recetor é implicitamente passado como um argumento a cada método _call_ seguinte.
    - Cada método retorna um objeto que será o objeto recetor do próximo _call_, permitindo o encadeamento.
- Existe também a abordagem das _funções aninhadas_ (_nested functions_).
- Linguagens como Scheme e Closure utilizam essa abordagem.
- Exemplo de um pipeline de sequências em Closure:
  ```closure
  (take 5
      (map :celsius
          (filter :isSunny pastWeather)))
  ``` 

### Avaliação _eager_ _vs._ _lazy_

#### Abordagem _eager_
- Cada função produz o seu resultado _in-memory_ encadeado como a entrada para a chamada seguinte.
    - Collections em Kotlin usa abordagem _eager_.
    - Interface `Iterable<T>`.
    - É uma abordagem dita **horizontal**.
- Exemplos da implementação das funções de extensão dum Iterable `filter`, `map` e `take` em Kotlin (_standard_):
  ```kotlin
  public inline fun <T> Iterable<T>.filter(predicate: (T) -> Boolean): List<T> {
    val destination = ArrayList<T>()
    for (element in this)
      if (predicate(element))
          destination.add(element)
    return destination
  }
  public inline fun <T, R> Iterable<T>.map(transform: (T) -> R): List<R> {
    val destination = ArrayList<R>(collectionSizeOrDefault(10))
    for (item in this)
      destination.add(transform(item))
    return destination
  }
  public inline fun <T> Iterable<T>.take(n: Int): List<T> {
    val destination = ArrayList<T>(n)
    var count = 0
    for (item in this) {
      destination.add(item)
      if (++count == n)
          break
    }
    return destination.optimizeReadOnlyList()
  }
  ```
#### Abordagem _Lazy_: `Sequence`

- Os valores são avaliados o mais tarde possível e as sequências de valores podem ser infinitas.
    - Sequences em Kotlin usa abordagem _lazy_.
    - Interface `Sequence<T>`.
    - É uma abordagem dita **vertical**.
- Pode-se converter qualquer coleção para uma sequência usando a função `asSequence()`.
- Implementação _standard_ em Kotlin da função `map`:
```kotlin
  public fun <T, R> Sequence<T>.map(transform: (T) -> R): Sequence<R> {
      return TransformingSequence(this, transform)
  }
  internal class TransformingSequence<T, R>
  constructor (private val sequence: Sequence<T>, private val transformer: (T) -> R) : Sequence<R>
  {
    override fun iterator(): Iterator<R> = object : Iterator<R> {
      val iterator = sequence.iterator()
      override fun next(): R {
        return transformer(iterator.next())
      }
    
      override fun hasNext(): Boolean {
        return iterator.hasNext()
      }
    }
  }
```
- Dois tipos de operações:
    - **intermédias**: retornam uma nova sequência produzida de forma tardia (_lazily_).
        - _e.g._, `filter`, `map`, `take`, `drop`.
    - **terminais**: não retornam uma sequência, finalizando assim o encadeamento de sequências.
        - _e.g._, `forEach`, `toList`, `count`, `first`, `find`.
- Operações de **curto-circuito**: operações que limitam a avaliação de elementos da sequência.
  - Podem ser intermédias ou terminais.

| Categoria                       | Função Principal                                                  | Exemplos Comuns                               |
|---------------------------------|-------------------------------------------------------------------|-----------------------------------------------|
| **Intermédia**                  | Cria uma sequência baseada na anterior.                           | `map`, `filter`, `flatMap`, `sorted`          |
| **Intermédia (Curto-Circuito)** | Interrompe o consumo da fonte assim que uma condição é atingida.  | `take`, `takeWhile`, `drop`, `dropWhile`      |
| **Terminal**                    | Inicia a execução de todo o pipeline e processa os elementos.     | `toList`, `forEach`, `reduce`, `sum`, `count` |
| **Terminal (Curto-Circuito)**   | Inicia a execução, mas **para** assim que encontra o que precisa. | `first`, `find`, `any`, `all`, `none`         |

- Em outras palavras, a abordagem _lazy_ produz os valores da sequência verticalmente apenas quando chega a um terminal.
- **Vantagens**:
    - Tende a melhorar desempenho em casos de processamento de subconjunto de dados (com uso de operações de curto-circuito).
    - Tende a usar menos memória: não produz todos os dados intermédios.
    - Também há melhora de desempenho porque produz menos objetos para o _Garbage Collector_.

- Ver o teste de exemplo [TestLazy.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week12/sequences/src/test/kotlin/pt/isel/TestLazy.kt):
    - Teste 1: `select top 5 temperatures in Sidney with pipeline eager`
    - Teste 2: `select top 5 temperatures in Sidney with pipeline lazy`
    - Comparar os valores da variável `count`, que conta quantas vezes cada função foi chamada.
    - Pode também comparar Teste 1 e Teste 2 no modo _debug_ com _breakpoint_ em cada função (usar _Resume Program_ para avançar).


#### Abordagem _Lazy_: `Stream` 

- Em Java, há suporte para a abordagem _lazy_ através do pacote `java.util.stream` através da sua interface principal `Stream`.
    - Uma `Collection` pode ser convertida para `Stream` através do método `stream()`.
- Mesmo exemplo com `Stream` em Java (em [TestLazy.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week12/sequences/src/test/kotlin/pt/isel/TestLazy.kt)):
    - Teste 3: `select top 5 temperatures in Sidney with pipeline lazy in Java (Stream)`
