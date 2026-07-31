# Garbage Collector

**Objetivo:** Entender como funciona o Garbage Collector da JVM, como ele gerencia a memória automaticamente e como ele remove objetos que não são mais utilizados pela aplicação.

---

# O que é?

Garbage Collector (GC) é o mecanismo da JVM responsável por gerenciar automaticamente a memória.

Ele identifica objetos que não possuem mais nenhuma referência sendo utilizada pela aplicação e libera esse espaço da memória.

Em Java, o desenvolvedor não precisa liberar memória manualmente como acontece em algumas linguagens.

Exemplo:

```java
Usuario usuario = new Usuario();

usuario = null;
```

Após a referência ser removida, o objeto pode se tornar elegível para o Garbage Collector.

Fluxo:

```text
Objeto criado

↓

Objeto perde todas as referências

↓

Garbage Collector identifica

↓

Memória é liberada
```

---

# Por que o Garbage Collector existe?

Em aplicações grandes, criar e remover objetos acontece constantemente.

Sem um gerenciamento automático, a memória poderia ficar ocupada por objetos que não são mais utilizados.

Isso poderia causar:

```text
Memória cheia

↓

Redução de desempenho

↓

OutOfMemoryError
```

O Garbage Collector evita esse problema liberando memória automaticamente.

---

# Como o Garbage Collector funciona?

A JVM possui uma área chamada Heap, onde os objetos são armazenados.

O Garbage Collector analisa essa região procurando objetos que não podem mais ser acessados pela aplicação.

Exemplo:

```java
Usuario usuario = new Usuario();

usuario = null;
```

Antes:

```text
Stack

usuario

↓

Heap

Usuario Object
```

Depois:

```text
Stack

usuario

↓

null


Heap

Usuario Object

↓

Sem referência
```

O objeto no Heap fica disponível para remoção.

---

# Referência de objetos

O Garbage Collector não remove objetos simplesmente porque eles existem há muito tempo.

Ele verifica se o objeto ainda possui alguma referência.

Exemplo:

```java
Usuario usuario = new Usuario();

Usuario outroUsuario = usuario;
```

Agora existem duas referências para o mesmo objeto.

```text
usuario

↓

Usuario Object

↑

outroUsuario
```

O Garbage Collector não remove esse objeto porque ele ainda está sendo utilizado.

---

# Objetos elegíveis para Garbage Collector

Um objeto pode ser removido quando não existe mais nenhuma referência apontando para ele.

Exemplo:

```java
Usuario usuario = new Usuario();

usuario = null;
```

Agora:

```text
Usuario Object

↓

Sem referências

↓

Elegível para GC
```

Ser elegível não significa que será removido imediatamente.

A JVM decide o melhor momento para executar o Garbage Collector.

---

# System.gc()

É possível solicitar que a JVM execute o Garbage Collector através do método:

```java
System.gc();
```

Porém, isso é apenas uma sugestão.

A JVM pode ignorar essa chamada.

Exemplo:

```java
public class Main {

    public static void main(String[] args) {
        System.gc();
    }
}
```

A decisão final pertence à JVM.

---

# Ciclo de vida dos objetos

Um objeto normalmente passa por algumas etapas:

```text
Objeto criado

↓

Objeto utilizado pela aplicação

↓

Perde referências

↓

Elegível para GC

↓

Removido da memória
```

---

# Gerações de memória

A JVM utiliza o conceito de gerações para organizar os objetos no Heap.

A ideia é que a maioria dos objetos possui vida curta.

Divisão tradicional:

```text
Heap

├── Young Generation
├── Old Generation
└── Metaspace
```

---

# Young Generation

Armazena objetos recém-criados.

Ela possui:

- Eden Space.
- Survivor Spaces.

Objetos que sobrevivem a vários ciclos de Garbage Collector podem ser promovidos para a Old Generation.

---

# Old Generation

Armazena objetos que permaneceram vivos por mais tempo.

Normalmente possui objetos de longa duração.

Exemplo:

- Configurações da aplicação.
- Cache.
- Objetos utilizados durante todo o funcionamento do sistema.

---

# Metaspace

Armazena informações relacionadas às classes carregadas pela JVM.

Exemplo:

- Estrutura das classes.
- Métodos.
- Metadados.

O Metaspace substituiu a antiga PermGen a partir do Java 8.

---

# Tipos de Garbage Collector

A JVM possui diferentes implementações de Garbage Collector.

Cada um possui características diferentes de desempenho e uso de memória.

Principais:

- Serial GC.
- Parallel GC.
- G1 GC.
- ZGC.
- Shenandoah GC.

---

# Serial GC

Utiliza uma única thread para executar o Garbage Collector.

Características:

- Simples.
- Baixo consumo de memória.
- Indicado para aplicações pequenas.

---

# Parallel GC

Utiliza múltiplas threads para realizar a coleta.

Características:

- Maior foco em throughput.
- Bom para aplicações que precisam processar grande quantidade de tarefas.

---

# G1 GC

G1 significa:

```text
Garbage First
```

É o Garbage Collector padrão em muitas versões modernas do Java.

Ele divide o Heap em regiões menores e tenta coletar primeiro as regiões com maior quantidade de objetos descartáveis.

Características:

- Boa performance.
- Menores pausas.
- Indicado para aplicações grandes.

---

# ZGC

Z Garbage Collector é focado em aplicações que precisam de pausas extremamente pequenas.

Características:

- Baixa latência.
- Trabalha bem com grandes quantidades de memória.

---

# Garbage Collector em aplicações Spring Boot

Aplicações Spring Boot utilizam a JVM e consequentemente também utilizam Garbage Collector.

Exemplo:

```text
Aplicação Spring Boot

↓

Objetos criados

↓

Heap

↓

Garbage Collector

↓

Memória liberada
```

Em aplicações grandes, o comportamento do GC pode afetar:

- Tempo de resposta.
- Consumo de memória.
- Performance.

---

# Problemas relacionados ao Garbage Collector

## Long Garbage Collection Pause

Quando o Garbage Collector demora muito tempo para liberar memória.

Resultado:

- Aplicação pode ficar lenta.
- Requisições podem sofrer atraso.

---

## Memory Leak

Mesmo utilizando Garbage Collector, uma aplicação pode ter vazamento de memória.

Isso acontece quando objetos continuam sendo referenciados, mesmo sem necessidade.

Exemplo:

```java
List<Usuario> usuarios = new ArrayList<>();

usuarios.add(new Usuario());
```

Se essa lista crescer indefinidamente, os objetos continuarão ocupando memória.

---

# Cola rápida

### Garbage Collector

Responsável por liberar memória de objetos sem referência.

---

### Heap

Área onde os objetos são armazenados.

---

### Objeto elegível para GC

Objeto que não possui nenhuma referência ativa.

---

### Young Generation

Local onde novos objetos são criados.

---

### Old Generation

Local onde objetos de longa duração ficam armazenados.

---

### G1 GC

Garbage Collector focado em boa performance e menores pausas.

---

# Quando utilizar?

O Garbage Collector já é utilizado automaticamente pela JVM.

O conhecimento sobre GC é importante quando:

- A aplicação possui alto consumo de memória.
- Existem problemas de performance.
- É necessário otimizar aplicações grandes.
- É preciso analisar comportamento da JVM em produção.

---

# Erros comuns

- Pensar que o Garbage Collector remove objetos imediatamente.
- Usar System.gc() esperando uma execução obrigatória.
- Criar muitos objetos desnecessários.
- Ignorar problemas de referência que causam Memory Leak.
- Não monitorar consumo de memória em aplicações grandes.

---

# Boas práticas

- Evitar criar objetos desnecessariamente.
- Liberar referências quando não forem mais necessárias.
- Monitorar consumo de Heap.
- Entender o comportamento do GC utilizado pela aplicação.
- Analisar problemas de memória em produção.

---

# Resumo

O Garbage Collector é o mecanismo da JVM responsável pelo gerenciamento automático da memória.

Ele identifica objetos que não possuem mais referências e libera esse espaço.

Fluxo:

```text
Objeto criado

↓

Objeto utilizado

↓

Perde referências

↓

Garbage Collector

↓

Memória liberada
```

Entender o funcionamento do Garbage Collector é importante para criar aplicações Java mais eficientes e identificar problemas de performance relacionados à memória.