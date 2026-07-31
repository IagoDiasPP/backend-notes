# Virtual Threads

**Objetivo:** Entender como funcionam as Virtual Threads do Java, como elas melhoram o modelo tradicional de concorrência e quando utilizá-las em aplicações backend.

---

# O que são?

Virtual Threads são Threads leves introduzidas oficialmente no Java 21 através do projeto Loom.

Elas permitem criar uma grande quantidade de Threads com menor custo de memória e processamento comparadas às Threads tradicionais.

A ideia é facilitar o desenvolvimento de aplicações concorrentes sem a complexidade de gerenciar grandes quantidades de Threads.

---

# Problema das Threads tradicionais

Threads tradicionais são chamadas de:

```text
Platform Threads
```

Elas possuem uma relação direta com Threads do sistema operacional.

Exemplo:

```text
Aplicação Java

↓

Thread Java

↓

Thread do Sistema Operacional
```

Criar muitas Threads pode gerar:

- Maior consumo de memória.
- Maior custo de criação.
- Maior troca de contexto.
- Limitação de escalabilidade.

---

# Virtual Threads x Platform Threads

| Platform Thread | Virtual Thread |
|---|---|
| Gerenciada pelo sistema operacional | Gerenciada pela JVM |
| Mais pesada | Mais leve |
| Consome mais memória | Consome menos memória |
| Quantidade limitada | Pode criar milhares ou milhões |
| Existente há muito tempo no Java | Disponível a partir do Java 21 |

---

# Como funciona uma Virtual Thread?

A Virtual Thread não fica diretamente presa a uma Thread do sistema operacional.

A JVM gerencia várias Virtual Threads utilizando poucas Threads reais.

Fluxo:

```text
Virtual Threads

├── Virtual Thread 1
├── Virtual Thread 2
├── Virtual Thread 3

↓

JVM gerencia

↓

Platform Threads
```

A JVM faz o escalonamento dessas tarefas automaticamente.

---

# Criando uma Virtual Thread

Exemplo:

```java
Thread.startVirtualThread(() -> {

    System.out.println("Executando Virtual Thread");

});
```

A criação é semelhante a uma Thread comum.

---

# Executor com Virtual Threads

Também podemos utilizar um Executor específico:

```java
ExecutorService executor =
        Executors.newVirtualThreadPerTaskExecutor();


executor.submit(() -> {

    System.out.println("Processando tarefa");

});
```

Cada tarefa recebe uma nova Virtual Thread.

---

# Virtual Threads e operações bloqueantes

Virtual Threads são especialmente úteis em operações que ficam aguardando respostas.

Exemplos:

- Chamadas HTTP.
- Consultas ao banco.
- Leitura de arquivos.

Exemplo:

```text
Requisição HTTP

↓

Espera resposta da API

↓

Thread tradicional fica bloqueada


Virtual Thread

↓

Pode liberar o recurso enquanto espera
```

---

# Virtual Threads em aplicações Spring Boot

Em aplicações Spring Boot, Virtual Threads podem melhorar aplicações que possuem muitas requisições simultâneas.

Exemplo:

```text
Muitas requisições HTTP

↓

Cada requisição utiliza uma Virtual Thread

↓

Menor consumo de recursos

↓

Maior capacidade de atendimento
```

No Spring Boot moderno, é possível habilitar:

```properties
spring.threads.virtual.enabled=true
```

---

# Virtual Threads x CompletableFuture

Os dois trabalham com concorrência, mas possuem objetivos diferentes.

## CompletableFuture

Focado em:

- Composição de tarefas assíncronas.
- Encadeamento de operações.
- Processamentos paralelos.

Exemplo:

```text
Buscar usuário

+

Buscar pedidos

+

Combinar resultados
```

---

## Virtual Threads

Focadas em:

- Simplificar programação concorrente.
- Muitas tarefas bloqueantes.
- Grande quantidade de requisições.

Exemplo:

```text
Milhares de requisições HTTP simultâneas
```

---

# Quando utilizar?

Virtual Threads são indicadas para aplicações que possuem:

- Muitas requisições simultâneas.
- Operações de I/O.
- Chamadas externas.
- Consultas ao banco de dados.
- Serviços backend escaláveis.

---

# Quando não utilizar?

Virtual Threads não resolvem todos os problemas.

Elas não são indicadas principalmente para tarefas que consomem muito processamento da CPU.

Exemplo:

```text
Processamento de imagem

↓

Cálculos matemáticos pesados

↓

Machine Learning
```

Nesses casos, o problema não é espera, mas capacidade de processamento.

---

# Erros comuns

- Pensar que Virtual Threads deixam qualquer código mais rápido.
- Utilizar para processamento pesado de CPU.
- Criar bloqueios desnecessários.
- Ignorar problemas de concorrência existentes.
- Acreditar que substituem completamente outras APIs de concorrência.

---

# Boas práticas

- Utilizar em aplicações com muitas operações de espera.
- Preferir APIs bloqueantes simples quando fizer sentido.
- Monitorar consumo de recursos.
- Utilizar Java 21 ou superior.
- Avaliar o tipo de carga da aplicação antes de adotar.

---

# Cola rápida

### Virtual Thread

Thread leve gerenciada pela JVM.

---

### Platform Thread

Thread tradicional ligada ao sistema operacional.

---

### Principal benefício

Executar muitas tarefas simultâneas com menor custo.

---

### Melhor uso

Aplicações com muitas operações de I/O.

---

### Não resolve

Processamentos pesados de CPU.

---

# Resumo

Virtual Threads são uma evolução do modelo de concorrência do Java.

Elas permitem criar muitas Threads leves, tornando aplicações com grande quantidade de operações simultâneas mais simples e escaláveis.

Fluxo:

```text
Requisição

↓

Virtual Thread

↓

Processamento

↓

Resposta
```

Em aplicações backend modernas, Virtual Threads são uma alternativa eficiente para lidar com alta concorrência sem a complexidade tradicional de gerenciamento de Threads.