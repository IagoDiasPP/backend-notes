# CompletableFuture

**Objetivo:** Entender como funciona o CompletableFuture em Java, como executar tarefas assíncronas e como lidar com operações que podem ser executadas em paralelo.

---

# O que é?

CompletableFuture é uma API do Java utilizada para trabalhar com programação assíncrona.

Ela permite executar tarefas em segundo plano e definir ações que serão executadas quando essas tarefas terminarem.

Foi introduzida no Java 8 como uma evolução das APIs antigas de concorrência.

---

# Por que utilizar CompletableFuture?

Em aplicações backend, algumas operações podem ser demoradas.

Exemplos:

- Buscar dados de uma API externa.
- Consultar múltiplos serviços.
- Processar arquivos.
- Executar cálculos pesados.

Sem programação assíncrona:

```text
Tarefa 1

↓

Espera terminar

↓

Tarefa 2

↓

Espera terminar

↓

Tarefa 3
```

Com CompletableFuture:

```text
Tarefa 1

↓

Executa em paralelo


Tarefa 2

↓

Executa em paralelo


Tarefa 3
```

---

# Criando um CompletableFuture

Existem duas formas principais:

- `runAsync`
- `supplyAsync`

---

# runAsync

Utilizado quando a tarefa não retorna nenhum valor.

Exemplo:

```java
CompletableFuture.runAsync(() -> {

    System.out.println("Executando tarefa");

});
```

Fluxo:

```text
Executa tarefa

↓

Não retorna resultado
```

---

# supplyAsync

Utilizado quando a tarefa retorna um valor.

Exemplo:

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {

            return "Resultado";

        });
```

Fluxo:

```text
Executa tarefa

↓

Produz resultado

↓

CompletableFuture recebe valor
```

---

# Obtendo o resultado

O resultado pode ser obtido utilizando:

```java
get()
```

Exemplo:

```java
String resultado = future.get();
```

Porém, o método `get()` bloqueia a Thread até o resultado estar disponível.

---

# join()

Outra forma é utilizar:

```java
future.join();
```

Exemplo:

```java
String resultado = future.join();
```

A diferença é que `join()` não obriga o tratamento de exceções verificadas como o `get()`.

---

# Encadeando operações

O CompletableFuture permite executar ações após uma tarefa terminar.

---

# thenApply()

Utilizado para transformar o resultado.

Exemplo:

```java
CompletableFuture<String> future =
        CompletableFuture
                .supplyAsync(() -> "usuario")
                .thenApply(nome -> nome.toUpperCase());
```

Fluxo:

```text
Resultado inicial

↓

Transformação

↓

Novo resultado
```

---

# thenAccept()

Utilizado quando queremos consumir o resultado, mas não retornar outro valor.

Exemplo:

```java
CompletableFuture
        .supplyAsync(() -> "Dados")
        .thenAccept(resultado -> {

            System.out.println(resultado);

        });
```

---

# thenRun()

Executa uma ação após finalizar, sem receber resultado.

Exemplo:

```java
CompletableFuture
        .supplyAsync(() -> "Processamento")
        .thenRun(() -> {

            System.out.println("Finalizado");

        });
```

---

# Combinando tarefas

O CompletableFuture permite combinar múltiplas operações.

Exemplo:

```java
CompletableFuture<String> usuario =
        CompletableFuture.supplyAsync(() -> "Iago");


CompletableFuture<String> pedido =
        CompletableFuture.supplyAsync(() -> "Pedido");
```

As duas tarefas podem executar simultaneamente.

---

# thenCombine()

Combina resultados de dois CompletableFuture.

Exemplo:

```java
usuario.thenCombine(pedido,
        (u, p) -> u + " - " + p);
```

Resultado:

```text
Iago - Pedido
```

---

# Tratamento de erros

Podemos tratar erros utilizando:

```java
exceptionally()
```

Exemplo:

```java
CompletableFuture
        .supplyAsync(() -> {

            throw new RuntimeException();

        })
        .exceptionally(error -> {

            return "Erro tratado";

        });
```

Fluxo:

```text
Erro na execução

↓

exceptionally()

↓

Novo resultado
```

---

# CompletableFuture e Threads

O CompletableFuture utiliza Threads para executar tarefas.

Por padrão, utiliza o:

```text
ForkJoinPool.commonPool()
```

Também é possível informar um Executor personalizado.

Exemplo:

```java
Executor executor =
        Executors.newFixedThreadPool(5);


CompletableFuture
        .supplyAsync(() -> {

            return "Processamento";

        }, executor);
```

---

# CompletableFuture em aplicações Spring Boot

Pode ser utilizado quando uma API precisa executar operações independentes.

Exemplo:

Uma tela precisa buscar:

```text
Dados do usuário

+

Pedidos

+

Notificações
```

Em vez de esperar uma consulta terminar para iniciar outra:

```text
Usuário

↓

Pedidos

↓

Notificações
```

Pode executar:

```text
Usuário  ───┐

Pedidos ───┼──→ Resultado final

Notificações ─┘
```

---

# Exemplo prático

Sem CompletableFuture:

```java
Usuario usuario = buscarUsuario();

List<Pedido> pedidos = buscarPedidos();
```

Com CompletableFuture:

```java
CompletableFuture<Usuario> usuario =
        CompletableFuture.supplyAsync(
                this::buscarUsuario
        );


CompletableFuture<List<Pedido>> pedidos =
        CompletableFuture.supplyAsync(
                this::buscarPedidos
        );
```

As operações podem ocorrer em paralelo.

---

# Cola rápida

### CompletableFuture

API Java para programação assíncrona.

---

### runAsync()

Executa tarefa sem retorno.

---

### supplyAsync()

Executa tarefa com retorno.

---

### thenApply()

Transforma o resultado.

---

### thenAccept()

Consome o resultado.

---

### thenCombine()

Combina resultados de tarefas diferentes.

---

### exceptionally()

Trata erros na execução.

---

# Quando utilizar?

Utilize CompletableFuture quando:

- Existem tarefas independentes.
- Operações podem ser executadas em paralelo.
- É necessário melhorar tempo de resposta.
- Trabalha com chamadas externas ou processamento assíncrono.

---

# Erros comuns

- Usar CompletableFuture em operações que precisam ser sequenciais.
- Chamar `get()` ou `join()` cedo demais e perder o benefício assíncrono.
- Criar Threads manualmente sem necessidade.
- Ignorar tratamento de erros.
- Usar muitos processos paralelos sem controle.

---

# Boas práticas

- Utilizar Executor próprio em aplicações maiores.
- Evitar bloquear Threads desnecessariamente.
- Tratar exceções corretamente.
- Utilizar CompletableFuture para tarefas independentes.
- Monitorar quantidade de Threads utilizadas.

---

# Resumo

CompletableFuture facilita a execução de tarefas assíncronas em Java.

Fluxo:

```text
Tarefa iniciada

↓

Executada em outra Thread

↓

Resultado retornado

↓

Continuação do processamento
```

Ele é muito utilizado em aplicações backend para melhorar desempenho ao executar operações independentes em paralelo.