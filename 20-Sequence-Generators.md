# Sequências e Geradores de Sequência

## Características (continuação)

### Extensibilidade

- Cada tecnologia de sequência possui uma interface que especifica como os elementos são percorridos e acedidos.
    - Precisa prover ao menos uma função para **avançar** ao próximo elemento e uma propriedade/função para **acessar** o elemento corrente.
- A extensibilidade de `Sequence<T>`, em Kotlin, é implementada sobre um `Iterator<T>`.
    - É uma interface genérica, com o parâmetro de tipo `T` que representa o tipo de elementos da sequência.
    - Esta interface tem um único método, `iterator()`, que devolve um `Iterator`.
- `Iterator` é uma interface que tem dois métodos:
    - `hasNext()`: retorna true se existirem mais elementos na sequência a iterar e false caso contrário.
    - `next()`: devolve o próximo elemento da sequência.
- Exemplo base: gerar uma sequência que **intercala** (_interleave_) duas sequências.
    - Exemplo: sequência 1: (13, 18, 20, 27, 25) e sequência 2: (18, 15, 21, 19, 23) produz a sequência intercalada (13, 18, 18, 15, 20, 21, 27, 19, 25, 13).
- O esqueleto de implementação da classe é:
  ```kotlin
  fun <T> Sequence<T>.interleave(other: Sequence<T>) : Sequence<T> {
    return InterleavingSequence(this, other)
  }
  
  class InterleavingSequence<T>(self: Sequence<T>, other: Sequence<T>) : Sequence<T> {
      // ...
      override fun iterator(): Iterator<T> {
          return object : Iterator<T> {
              override fun hasNext(): Boolean {
                  // ...
              }
              override fun next(): T {
                  // ...
              }
          }
      }
  }
  ```
- Ver implementação em: [Extensions.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week12/sequences/src/main/kotlin/pt/isel/weather/Extensions.kt), função `interleaveExt`.
    - Com definição explícita da classe.
    - Teste em [TestInterleave.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week12/sequences/src/test/kotlin/pt/isel/TestInterleave.kt): `check interleave explicit temperatures in celsius`.


### Abordagem de acesso: _pull_ _vs._ _push_

- Até o momento, vimos a abordagem baseada em _pull_.
    - Os elementos são puxados/retirados da sequência.
    - _Sequence_ usam esta abordagem.
    - Pode ser também usada com _Stream_ em Java.
- Em `Stream` de Java, também é possível usar a abordagem _push_.
    - Os elementos são "empurrados" para serem consumidos por um _consumer_.
- Em `Stream`, o método `tryAdvance(Consumer action)` pode ser implementado com a abordagem _push_.
    - `tryAdvance` é um método de um `Spliterator`, um tipo especial de _Iterator_.
        - Move para o próximo elemento que está disponível para o _spliterator_ e tenta executar uma ação (_Consumer_) sobre ela.
            - Retorna verdadeiro (_true_).
        - Se não há próximo elemento, retorna falso.
        - A ação (_Consumer_) pode ser definida por uma expressão _lambda_.
    - Para percorrer os elementos de um spliterator no modo `tryAdvance`, pode-se utilizar a estrutura `while` de forma imperativa.
      ```kotlin
      val iter = pastWeather.spliterator()
      while (iter.tryAdvance { w -> println(w) }) {
          /* while block, in this case, is empty */
      }
      ```
    - Para transformar um `Spliterator` em `Stream`, pode-se utilizar a seguinte conversão:
        - `StreamSupport.stream(aSpliteratorObject, false)`
        - O primeiro argumento é um objeto `Spliterator` com o método `tryAdvance` implementado.
        - O segundo argumento indica se o `Stream` é paralelo ou não (nota: não iremos estudar o caso paralelo).

- Ver exemplo:
    - Teste `select top 5 temperatures in Sidney with imperative in tryAdvance mode with Spliterator`.
      - Em [TestTryAdvance.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week12/sequences/src/test/kotlin/pt/isel/TestTryAdvance.kt)
    - Implementação do `interleave` como função de extensão do Java Stream com `tryAdvance`: [Extensions.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week12/sequences/src/main/kotlin/pt/isel/weather/Extensions.kt)

---

## Geradores de Sequências

### `sequenceOf` e `asSequence`

- `sequenceOf()`: a partir dos elementos específicos.
  - Equivalente ao `listOf`, mas gerando uma sequência. 
  - Exemplo: `val fibTop10 = sequenceOf(0, 1, 1, 2, 3, 5, 8, 13, 21, 34)`
- `asSequence()`: a partir dos elementos de um `Iterable` (_e.g._, `List`).
  - É um conversor.
  - Exemplo: `val fibTop10 = listOf(0, 1, 1, 2, 3, 5, 8, 13, 21, 34).asSequence()`

### `generateSequence`

- Tipicamente trabalha com um **estado**.
  - Usado para computar valores a partir de um elemento anterior.
- A partir de uma dada função: [`generateSequence()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.sequences/generate-sequence.html)
    - Função que recebe um valor inicial e uma função chamada para produzir os elementos a partir do valor anterior.
    - Esta função é chamada sempre que um novo elemento é pedido (implicitamente pelo `next()`) até que ela retorne `null`.
    - Exemplo simples: `val evenSequence = generateSequence(2){ if (it < 8) it + 2 else null}`
        - gera sequência `2, 4, 6, 8`.
- Também pode ser usado para gerar **sequência infinita**:
  ```kotlin
  fun fibonacciGen(): Sequence<Int> {
    // Pair(0, 1) is the first term and generateSequence generates a sequence of Pairs.
    return generateSequence(Pair(0, 1)) { 
        Pair(it.second, it.first + it.second)
        // [(0, 1), (1, 1), (1, 2), (2, 3), (3, 5), (5, 8), (8, 13), ...]
    }.map { it.first } // Map only the first element
  }
  // Usage:
  println(fibonacciGen.take(10).toList())
  // [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
  ```
- Ver exemplos com `generateSequence` em [TestWeatherWebApi.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week12/sequences/src/test/kotlin/pt/isel/TestWeatherWebApi.kt).
    - Teste `check rainy days in Lisbon`;
    - Teste `test load files with weather for Sidney since 2023`;
    - Teste `check interleave temperatures in celsius with position`.
- Ver exemplo do _interleave_ com `generateSequence` em [Extensions.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week12/sequences/src/main/kotlin/pt/isel/weather/Extensions.kt)
    - Função `interleaveGen`.

### Gerador _Sequence_ e _Yield_

- Gerador [`sequence`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.sequences/sequence.html).
    - **`yield`**: função que insere um único elemento na sequência.
- Um gerador refere-se a uma computação que:
    1. fornece (_yields_) valores ao chamador apenas quando requisitado.
    2. é retomado (finaliza o processo) após o valor produzido ter sido consumido pelo chamador.
- Considere o seguinte exemplo:
  ```kotlin
  fun main() {
    val seq = sequence {
      println(" -> Generating first")
      yield(1)
      println(" -> Generating second")
      yield(2)
      println(" -> Generating third")
      yield(3)
      println(" -> Done")
    }
    seq.forEach { num ->
      println("The next number is $num")
      println("Sleeping 1 second...")
      Thread.sleep(1000)
    }
  }
  ```
    - Neste exemplo, cada mensagem de "_Generating_" só é impressa quando o número da sequência é requisitado.
        - A cada 1 segundo.
        - Isto é, a sequência é gerada sob demanda.
        - O primeiro `yield()` está associado ao primeiro `next()`, o segundo `yield()` ao segundo `next()`, e assim sucessivamente.
    - Este exemplo está disponível em: [AppSequenceYieldSuspendDemo.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week13/sequence-suspend/src/main/kotlin/AppSequenceYieldSuspendDemo.kt)
- Exemplo finito:
    ```kotlin
  	val suits = listOf("♠", "♥", "♦", "♣")
    val ranks = listOf("A", "2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K")

    val deck = sequence {
       for (suit in suits) {
          for (rank in ranks) {
             yield("$rank$suit") // Produces "A♠", then "2♠", etc.
          }
       }
    }
    println(deck.take(15).toList())
    // [A♠, 2♠, 3♠, 4♠, 5♠, 6♠, 7♠, 8♠, 9♠, 10♠, J♠, Q♠, K♠, A♥, 2♥]
    ```
  
- Exemplo de **sequência infinita**: 
    ```kotlin
    fun fibonacci() = sequence {
        var terms = Pair(0, 1)
        // this sequence is infinite
        while (true) {
           yield(terms.first)
           terms = Pair(terms.second, terms.first + terms.second)
       }
    }

    println(fibonacci().take(10).toList()) 
    // [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
    ``` 
- Ver exemplo do _interleave_ com `sequence` em [Extensions.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week12/sequences/src/main/kotlin/pt/isel/weather/Extensions.kt)
    - Função `interleave`.
