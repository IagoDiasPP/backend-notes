# Memória Stack e Heap

**Objetivo:** Entender como a JVM organiza a memória durante a execução de uma aplicação Java e compreender a diferença entre Stack e Heap.

---

# O que são Stack e Heap?

A JVM divide a memória da aplicação em diferentes áreas.

Duas das principais são:

- Stack.
- Heap.

Elas possuem responsabilidades diferentes durante a execução do programa.

---

# Heap

O Heap é a área da memória onde os objetos criados pela aplicação são armazenados.

Sempre que utilizamos o operador `new`, um objeto é criado no Heap.

Exemplo:

```java
Usuario usuario = new Usuario();
```

Nesse caso:

```text
Stack

usuario
   |
   ↓

Heap

Usuario Object
```

O Heap é gerenciado pelo Garbage Collector, que remove objetos que não possuem mais referências.

---

# Stack

A Stack é responsável por armazenar informações relacionadas à execução dos métodos.

Ela guarda:

- Variáveis locais.
- Referências para objetos.
- Chamadas de métodos.

Exemplo:

```java
public void criarUsuario() {

    Usuario usuario = new Usuario();

}
```

Durante a execução:

```text
Stack

criarUsuario()

usuario (referência)

↓

Heap

Usuario Object
```

A variável `usuario` fica na Stack, mas o objeto criado fica no Heap.

---

# Diferença entre Stack e Heap

| Stack | Heap |
|---|---|
| Armazena chamadas de métodos | Armazena objetos |
| Possui acesso mais rápido | Possui maior espaço |
| Gerenciada automaticamente pela JVM | Gerenciada pelo Garbage Collector |
| Cada thread possui sua própria Stack | Compartilhado entre as threads |

---

# Ciclo de um objeto na memória

Quando um objeto é criado:

```java
Usuario usuario = new Usuario();
```

O processo acontece:

```text
Criação do objeto

↓

Objeto armazenado no Heap

↓

Referência armazenada na Stack

↓

Objeto utilizado pela aplicação

↓

Referência removida

↓

Garbage Collector remove objeto
```

---

# Variáveis primitivas x Objetos

Tipos primitivos normalmente são armazenados diretamente na Stack.

Exemplo:

```java
int idade = 24;
```

Memória:

```text
Stack

idade = 24
```

Já objetos ficam no Heap:

```java
Usuario usuario = new Usuario();
```

Memória:

```text
Stack

usuario

↓

Heap

Usuario Object
```

---

# Stack Overflow

Stack Overflow acontece quando a Stack fica sem espaço disponível.

Um exemplo comum é uma chamada recursiva infinita.

Exemplo:

```java
public void executar() {

    executar();

}
```

Fluxo:

```text
Método chama método

↓

Novo espaço na Stack

↓

Repetição infinita

↓

Stack cheia

↓

StackOverflowError
```

---

# OutOfMemoryError

Ocorre quando a JVM não consegue mais alocar memória no Heap.

Exemplo:

```java
List<Usuario> usuarios = new ArrayList<>();

while(true){

    usuarios.add(new Usuario());

}
```

Resultado:

```text
Heap cheio

↓

Não consegue criar novos objetos

↓

OutOfMemoryError
```

---

# Stack e Heap em aplicações Spring Boot

Em uma API Spring Boot:

```text
Request HTTP

↓

Controller

↓

Service

↓

Repository
```

Cada chamada de método utiliza a Stack.

Os objetos utilizados durante o processamento ficam no Heap.

Exemplo:

```java
@PostMapping
public Usuario create(){

    Usuario usuario = new Usuario();

    return usuarioService.save(usuario);
}
```

Nesse caso:

```text
Stack

Método create()

usuario (referência)

↓

Heap

Objeto Usuario
```

---

# Cola rápida

### Stack

Memória utilizada para chamadas de métodos, variáveis locais e referências.

---

### Heap

Memória onde os objetos são armazenados.

---

### new

Objetos criados com `new` ficam no Heap.

---

### StackOverflowError

Problema causado por excesso de chamadas na Stack.

---

### OutOfMemoryError

Problema causado por falta de memória no Heap.

---

# Quando utilizar?

O conhecimento de Stack e Heap é importante quando:

- A aplicação possui problemas de memória.
- É necessário analisar performance.
- Existem erros como StackOverflowError ou OutOfMemoryError.
- É necessário entender o funcionamento interno da JVM.

---

# Erros comuns

- Pensar que objetos ficam na Stack.
- Confundir referência com objeto.
- Criar muitos objetos desnecessários.
- Ignorar consumo de memória em aplicações grandes.

---

# Boas práticas

- Evitar criar objetos sem necessidade.
- Observar consumo de Heap em aplicações grandes.
- Evitar recursões sem controle.
- Utilizar ferramentas de monitoramento da JVM.

---

# Resumo

A Stack e o Heap são áreas fundamentais da memória da JVM.

A Stack controla a execução dos métodos, enquanto o Heap armazena os objetos criados pela aplicação.

Fluxo:

```text
Método executado

↓

Stack armazena execução e referências

↓

Objeto criado no Heap

↓

Garbage Collector gerencia memória
```

Entender essa diferença ajuda a identificar problemas de memória e melhorar o desempenho de aplicações Java.