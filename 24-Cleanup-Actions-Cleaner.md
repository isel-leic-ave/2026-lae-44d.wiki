# Ações de Limpeza: Finalização e Cleaners

## Tipos com Limpeza Especial: Finalização e _Cleaners_

- Soluções do tipo _try-with-resources_ não garantem 100% que o método `close` seja chamada adequadamente.
    - Programador pode esquecer de explicitamente chamar o `close`.
    - Programador pode não usar a estrutura `try-with-resources`.
- Soluções de apoio a serem apresentadas:
  - Finalização: implementação da função `finalize()` de `java.lang.Object` (legado obsoleto).
  - API Cleaner: alternativa eficiente e robusta ao `finalize()`.
- **Recomendação geral**:
  - Não trocar o `try-with-resources` (função `use` em Kotlin) por um _Cleaner_.
  - Implementar mecanismo _Cleaner_ como um salva-guarda.

## Mecanismo de Finalização

- Primeira alternativa implementada na JVM.
- Atualmente, apresenta algumas **desvantagens**.
    - Encontra-se **_deprecated_**.
    - Mas ainda pode ser utilizado por questões de compatibilidade.
    - A tendência é ser completamente removida no futuro.
    - Alternativa a seu uso: **Cleaner API** (veremos a seguir).
- A **finalização** permite que um objeto execute código após ser considerado inacessível, mas antes de a sua memória ser liberta da _heap_.
- Tempo de vida de um objeto "finalizável":
    1) Objeto é criado;
    2) Objeto perde a referência;
    3) **GC adiciona objeto a uma fila de finalização** (apenas para objetos marcados como finalizado);
    4) Objeto é finalizado;
    5) **GC desaloca objeto da _heap_**.
- Esta [documentação](https://www.oracle.com/technical-resources/articles/javase/finalization.html) explica detalhes de como o mecanismo de finalização é implementado em Java.
- Um objeto é marcada para finalização se a sua classe sobrescreve o método `finalize` de `java.lang.Object`.
    - Exemplo de implementação do `finalize`: [TempImageFinalize.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week15/finalization-and-cleaners/src/main/kotlin/TempImageFinalize.kt)
    - O teste `testing finalize method` em [TestTempImage.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week15/finalization-and-cleaners/src/test/kotlin/TestTempImage.kt) cria um objeto `TestImageFinalize` sem chamar o close.
        - Para ver o efeito do GC, foi introduzida a chamada explícita a ele através de `System.gc()`.
        - Note que esta funcionalidade deve ser evitada em programas de produção, pois pode causar problemas de desempenho.
- **Principais desvantagens**:
    - Tem **acesso direto ao `this`**.
      - Isso permite que o programador (por erro) crie referências ao objeto, impedindo a sua limpeza ("Ressurreição").
    - Um objeto que implementa a finalização requer **pelo menos dois ciclos de GC para libertar a sua memória**.
      - É necessário um ciclo para identificar o objeto como inalcançável;
      - E um segundo ciclo para desalocar a sua área de memória do objeto após a sua finalização ser executada.
      - Isto adiciona **sobrecarga** e, deve ser evitado ao máximo o seu uso.
    - A JVM usa um **único thread** dedicado para chamar os métodos `finalize` de qualquer objeto.
        - Se um `finalize` bloqueia, os outros `finalize` também são **bloqueados**.
        - **Exceções perdidas pela aplicação**: 
          - Exceções lançadas através do método `finalize` não podem ser apanhadas pela aplicação.
          - Elas estão fora do fluxo normal de execução da aplicação.

## API Cleaner

- A API Cleaner oferece uma alternativa robusta ao mecanismo de finalização.
- Por desenho, um `Cleaner` **não tem acesso ao `this`**, impedindo o problema da "ressurreição" de um objeto.
- Ela permite registar uma ação de limpeza executada por **um _thread_ específica**.
  - Cada `Cleaner` tem a sua ação implementada por um objeto `Runnable`.
- É **mais eficiente**: GC consegue libertar memória em 1 ou 2 ciclos.
- Exceções são lançadas pelo thread específico do fluxo da aplicação.

### Descrição básica da API Cleaner

- É necessário criar um objeto **estático** do tipo `Cleaner`.
  - Por isso, o objeto não tem acesso ao `this` da classe que quer executar a ação especial de limpeza.
- Métodos de um objeto `Cleaner`:
  - `static Cleaner create()`: cria um _thread_ para processar o _phantom reachable object_ e chama as suas ações de limpeza.
    - Sobrecarga `Cleaner create(ThreadFactory threadFactory)`: faz o mesmo, mas com um `ThreadFactory` ao invés de criar um _thread_ diretamente.
  - `Cleaner.Cleanable register(Object obj, Runnable action)`: regista um objeto e uma ação de limpeza que é do tipo `Runnable` e retorna um `Cleaner.Cleanable`.
- `Cleaner.Cleanable` tem um método `clean()` que executa ações de limpeza e então remove o _cleanable_ do registo.
    - Pode-se chamar explicitamente o método `clean()` quando o objeto é fechado (_closable_) ou não é mais necessário.
    - Se o método `close()` não é chamado, a ação de limpeza é chamada implicitamente pelo `Cleaner` (concorrentemente no seu _thread_).

- Exemplo de uso da API Cleaner com o _TempImage_: [TempImageCleanable.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week15/finalization-and-cleaners/src/main/kotlin/TempImageCleanable.kt).
- O teste `testing Cleanable` em [TestTempImage.kt](https://github.com/isel-leic-ave/2026-lae-44d/tree/main/week15/finalization-and-cleaners/src/test/kotlin/TestTempImage.kt) cria um objeto `TestImageCleanable` sem chamar o close.

### Funcionamento

- A execução da ação de limpeza via `Cleaner` API fundamenta-se no mecanismo de **notificação de objetos inalcançáveis** e na gestão de **Phantom References**.
1. Registo e Monitorização
   - No momento da instanciação, os dados necessários para a limpeza são transferidos para um objeto `Runnable`.
   - O `Cleaner` regista o objeto criando internamente uma `PhantomReference` vinculada a uma `ReferenceQueue`.
2. Identificação pelo GC
   - Quando o GC identifica que o objeto não possui mais referências, ele marca-o para coleta.
   - Em vez de executar um método interno (como no `finalize`), o GC coloca a `PhantomReference` correspondente na `ReferenceQueue`.
3. Processamento Assíncrono
    - Ao detetar a referência na fila `ReferenceQueue`, o thread remove a notificação e invoca o método `run()` da ação de limpeza previamente registada.
4. Descarte e Finalização
    - Exceções lançadas pela ação de limpeza podem ser capturadas.
    - O objeto inalcançável na Heap é liberto, concluindo o ciclo de vida do objeto sem a necessidade de uma segunda passagem do GC.