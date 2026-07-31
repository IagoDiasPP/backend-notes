# Threads

**Objetivo:** Entender como funcionam as Threads em Java, como a JVM executa tarefas simultâneas e qual a importância de concorrência em aplicações backend.

---

# O que é uma Thread?

Thread é uma unidade de execução dentro de um processo.

Uma aplicação Java pode possuir várias Threads executando tarefas ao mesmo tempo.

Exemplo:

```text
Aplicação Java

↓

Processo

↓

Threads

├── Thread principal

├── Thread de processamento

└── Thread de requisição
```

Uma Thread permite que uma aplicação execute múltiplas tarefas sem precisar esperar uma terminar para iniciar outra.

---

# Processo x Thread

Um processo é uma aplicação em execução.

Exemplo:

```text
Aplicação Spring Boot executando

↓

Processo Java
```

Dentro desse processo existem Threads responsáveis por executar tarefas.

Diferença:

| Processo | Thread |
|---|---|
| É uma aplicação em execução | É uma unidade de execução dentro da aplicação |
| Possui sua própria memória | Compartilha memória do processo |
| Mais pesado | Mais leve |

---

# Thread principal

Toda aplicação Java inicia com uma Thread principal.

Exemplo:

```java
public static void main(String[] args) {

    System.out.println("Executando");

}
```

O método `main` é executado pela:

```text
main Thread
```

---

# Criando uma Thread

Uma forma simples de criar uma Thread é utilizando a classe `Thread`.

Exemplo:

```java
Thread thread = new Thread(() -> {

    System.out.println("Executando em outra Thread");

});

thread.start();
```

O método:

```java
start()
```

inicia uma nova Thread.

---

# Runnable

Outra forma comum é utilizar `Runnable`.

Exemplo:

```java
Runnable tarefa = () -> {

    System.out.println("Executando tarefa");

};

Thread thread = new Thread(tarefa);

thread.start();
```

O Runnable representa uma tarefa que pode ser executada por uma Thread.

---

# Estados de uma Thread

Uma Thread possui diferentes estados durante seu ciclo de vida.

Principais:

```text
NEW

↓

RUNNABLE

↓

RUNNING

↓

WAITING / BLOCKED

↓

TERMINATED
```

---

# NEW

A Thread foi criada, mas ainda não iniciou a execução.

Exemplo:

```java
Thread thread = new Thread();
```

---

# RUNNABLE

A Thread está pronta para execução ou aguardando o processador.

---

# WAITING / BLOCKED

A Thread está esperando algum recurso.

Exemplos:

- Outra Thread finalizar.
- Liberação de um bloqueio.
- Resposta de uma operação.

---

# TERMINATED

A Thread terminou sua execução.

---

# Concorrência

Concorrência significa que várias tarefas podem progredir durante o mesmo período.

Exemplo:

```text
Thread 1

Processa pagamento


Thread 2

Envia email


Thread 3

Atualiza relatório
```

A JVM gerencia a execução dessas Threads.

---

# Paralelismo

Paralelismo acontece quando tarefas são executadas literalmente ao mesmo tempo utilizando múltiplos núcleos do processador.

Exemplo:

```text
CPU Core 1

↓

Thread 1


CPU Core 2

↓

Thread 2
```

Diferença:

- Concorrência: várias tarefas disputando execução.
- Paralelismo: várias tarefas executando simultaneamente.

---

# Problemas com Threads

Como Threads compartilham memória, podem ocorrer problemas.

---

# Race Condition

Ocorre quando duas Threads acessam e modificam o mesmo recurso ao mesmo tempo.

Exemplo:

```java
contador++;
```

Problema:

```text
Thread 1

↓

Lê contador


Thread 2

↓

Lê contador


Resultado incorreto
```

---

# Sincronização

Para evitar problemas de acesso simultâneo, podemos sincronizar partes do código.

Exemplo:

```java
public synchronized void incrementar(){

    contador++;

}
```

O `synchronized` permite que apenas uma Thread execute aquele trecho por vez.

---

# Deadlock

Deadlock acontece quando duas ou mais Threads ficam esperando umas pelas outras e nenhuma consegue continuar.

Exemplo:

```text
Thread 1

Possui recurso A

Espera recurso B


Thread 2

Possui recurso B

Espera recurso A
```

Resultado:

```text
Execução travada
```

---

# Threads em aplicações Spring Boot

Aplicações Spring Boot utilizam Threads constantemente.

Exemplo:

Quando uma requisição chega:

```text
Cliente

↓

Servidor

↓

Thread recebe requisição

↓

Controller

↓

Service

↓

Repository
```

O servidor utiliza um pool de Threads para atender várias requisições.

---

# Thread Pool

Criar Threads constantemente possui um custo.

Por isso aplicações utilizam Thread Pools.

Um Thread Pool mantém um conjunto de Threads reutilizáveis.

Exemplo:

```text
Thread Pool

├── Thread 1

├── Thread 2

├── Thread 3
```

Quando uma requisição chega:

```text
Request

↓

Thread disponível

↓

Processamento

↓

Thread retorna ao Pool
```

---

# ExecutorService

O Java possui APIs para gerenciamento de Threads.

Exemplo:

```java
ExecutorService executor =
        Executors.newFixedThreadPool(5);

executor.submit(() -> {

    System.out.println("Executando tarefa");

});
```

O ExecutorService facilita o controle de execução concorrente.

---

# Cola rápida

### Thread

Unidade de execução dentro de um processo.

---

### Processo

Aplicação em execução.

---

### Concorrência

Várias tarefas avançando no mesmo período.

---

### Paralelismo

Tarefas executadas simultaneamente.

---

### Race Condition

Problema causado por acesso concorrente ao mesmo recurso.

---

### Deadlock

Threads esperando umas pelas outras sem conseguir continuar.

---

### Thread Pool

Conjunto de Threads reutilizáveis.

---

# Quando utilizar?

O conhecimento sobre Threads é importante quando:

- A aplicação executa tarefas simultâneas.
- Existem operações demoradas.
- É necessário melhorar desempenho.
- Trabalha com processamento assíncrono.
- Desenvolve aplicações backend de alta demanda.

---

# Erros comuns

- Criar muitas Threads manualmente.
- Compartilhar dados sem sincronização.
- Ignorar problemas de concorrência.
- Bloquear Threads por operações demoradas.
- Não utilizar Thread Pools.

---

# Boas práticas

- Preferir Thread Pools ao criar Threads manualmente.
- Evitar compartilhamento desnecessário de estado.
- Utilizar mecanismos de sincronização quando necessário.
- Monitorar consumo de Threads em produção.
- Utilizar recursos modernos do Java para concorrência.

---

# Resumo

Threads permitem que uma aplicação Java execute múltiplas tarefas dentro do mesmo processo.

Fluxo:

```text
Aplicação Java

↓

Processo

↓

Threads

↓

Execução das tarefas
```

Em aplicações backend, entender Threads é importante para lidar com concorrência, desempenho e escalabilidade.