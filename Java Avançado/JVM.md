# JVM (Java Virtual Machine)

**Objetivo:** Entender como a JVM funciona, como ela executa aplicações Java e qual sua importância para o funcionamento, desempenho e portabilidade das aplicações.

---

# O que é JVM?

JVM (Java Virtual Machine) é a máquina virtual responsável por executar aplicações Java.

Ela funciona como uma camada entre o código Java e o sistema operacional, permitindo que a mesma aplicação seja executada em diferentes ambientes.

O Java não é compilado diretamente para código de máquina específico de cada sistema operacional.

O compilador Java gera um código intermediário chamado **Bytecode**, e a JVM é responsável por interpretar e executar esse código.

Fluxo principal:

```text
Código Java (.java)

↓

Compilador Java (javac)

↓

Bytecode (.class)

↓

JVM

↓

Execução da aplicação
```

---

# Por que a JVM existe?

A principal ideia da JVM é permitir que o Java seja uma linguagem multiplataforma.

O desenvolvedor escreve o código uma vez e ele pode ser executado em diferentes sistemas operacionais que possuem uma JVM instalada.

Conceito:

```text
Write Once

Run Anywhere
```

Exemplo:

```text
Aplicação Java

↓

Bytecode

↓

JVM Windows

JVM Linux

JVM MacOS
```

O código da aplicação continua o mesmo, apenas a JVM muda de acordo com o ambiente.

---

# Bytecode

Bytecode é o código intermediário gerado pelo compilador Java.

Quando criamos uma classe Java:

```java
public class Main {

    public static void main(String[] args) {
        System.out.println("Olá JVM");
    }
}
```

Arquivo criado:

```text
Main.java
```

Após a compilação:

```text
Main.java

↓

Main.class
```

O arquivo `.class` contém o Bytecode que será executado pela JVM.

---

# Componentes da JVM

A JVM possui componentes responsáveis pelo carregamento, armazenamento e execução da aplicação.

Principais componentes:

```text
JVM

├── Class Loader
├── Memory Area
├── Execution Engine
└── Garbage Collector
```

---

# Class Loader

O Class Loader é responsável por carregar as classes necessárias para execução da aplicação.

Ele pega os arquivos `.class` e disponibiliza essas informações para a JVM.

Exemplo:

```text
Usuario.class

↓

Class Loader

↓

Memória da JVM
```

A JVM possui alguns tipos principais de Class Loader.

---

## Bootstrap Class Loader

Responsável por carregar as classes principais da própria linguagem Java.

Exemplos:

```java
java.lang.String

java.lang.Object
```

---

## Platform Class Loader

Responsável por carregar bibliotecas da plataforma Java.

---

## Application Class Loader

Responsável por carregar as classes criadas pelo desenvolvedor.

Exemplo:

```java
com.projeto.Usuario
```

---

# Memória da JVM

Durante a execução, a JVM utiliza áreas de memória para armazenar informações da aplicação.

Principais áreas:

```text
Memória JVM

├── Heap
├── Stack
├── Method Area
├── PC Register
└── Native Method Stack
```

---

# Heap

O Heap é a área onde os objetos criados durante a execução são armazenados.

Exemplo:

```java
Usuario usuario = new Usuario();
```

O objeto criado:

```text
new Usuario()
```

fica armazenado no Heap.

O Garbage Collector atua principalmente nessa área removendo objetos que não são mais utilizados.

---

# Stack

A Stack armazena informações relacionadas à execução dos métodos.

Exemplo:

```java
public void calcular() {

}
```

Quando um método é chamado, a JVM cria um espaço na Stack para controlar sua execução.

Ela armazena:

- Variáveis locais.
- Referências para objetos.
- Chamadas de métodos.

---

# Method Area

A Method Area armazena informações relacionadas às classes carregadas.

Exemplos:

- Métodos.
- Variáveis estáticas.
- Informações das classes.

---

# Execution Engine

A Execution Engine é responsável por executar o Bytecode.

Ela possui dois componentes principais:

- Interpreter.
- JIT Compiler.

---

# Interpreter

O Interpreter executa o Bytecode instrução por instrução.

Vantagem:

- Inicialização mais rápida.

Desvantagem:

- Pode possuir menor desempenho em códigos executados muitas vezes.

---

# JIT Compiler

JIT significa:

```text
Just In Time Compiler
```

Ele identifica partes do código que são executadas frequentemente e transforma essas partes em código otimizado.

Fluxo:

```text
Código executado várias vezes

↓

JIT identifica

↓

Código otimizado
```

Benefícios:

- Melhor desempenho.
- Menor processamento repetitivo.
- Execução mais eficiente.

---

# Garbage Collector

O Garbage Collector (GC) é responsável pelo gerenciamento automático da memória.

Ele identifica objetos que não possuem mais referência e libera esse espaço.

Exemplo:

```java
Usuario usuario = new Usuario();

usuario = null;
```

Após perder sua referência, o objeto pode ser removido pelo Garbage Collector.

Fluxo:

```text
Objeto criado

↓

Referência removida

↓

Objeto elegível para GC

↓

Memória liberada
```

O funcionamento detalhado do Garbage Collector será estudado no próximo tópico.

---

# JVM x JRE x JDK

Esses conceitos são relacionados, mas possuem responsabilidades diferentes.

---

# JVM

Responsável por executar o Bytecode Java.

Fluxo:

```text
Bytecode

↓

JVM

↓

Execução
```

---

# JRE

Java Runtime Environment.

Possui:

```text
JRE

├── JVM
└── Bibliotecas Java
```

É utilizado para executar aplicações Java.

---

# JDK

Java Development Kit.

Possui:

```text
JDK

├── JRE
├── JVM
├── javac
└── Ferramentas de desenvolvimento
```

É utilizado para desenvolver aplicações Java.

---

# JVM em aplicações Spring Boot

Aplicações Spring Boot também são executadas dentro da JVM.

Fluxo:

```text
Aplicação Spring Boot

↓

Bytecode Java

↓

JVM

↓

Sistema Operacional
```

A JVM é responsável por gerenciar:

- Memória.
- Threads.
- Garbage Collector.
- Execução do código.

Por isso, entender a JVM ajuda a compreender problemas relacionados a:

- Performance.
- Consumo de memória.
- Processamento de aplicações grandes.

---

# Cola rápida

### JVM

Máquina virtual responsável por executar aplicações Java.

---

### Bytecode

Código intermediário gerado pelo compilador Java.

---

### Class Loader

Responsável por carregar classes para a memória da JVM.

---

### Heap

Área onde objetos são armazenados.

---

### Stack

Área responsável pelas chamadas de métodos e variáveis locais.

---

### JIT Compiler

Otimiza partes do código executadas frequentemente.

---

### Garbage Collector

Remove objetos que não possuem mais referência.

---

# Quando utilizar?

Toda aplicação Java utiliza a JVM.

Ela está presente em:

- APIs Spring Boot.
- Microsserviços Java.
- Sistemas corporativos.
- Aplicações desktop Java.

---

# Erros comuns

- Confundir JVM com JDK.
- Pensar que Java compila diretamente para código de máquina.
- Não entender onde os objetos ficam armazenados.
- Ignorar consumo de memória da JVM.
- Não conhecer ferramentas de análise da JVM.

---

# Boas práticas

- Utilizar versões LTS do Java em produção.
- Monitorar consumo de memória.
- Entender funcionamento do Heap e Stack.
- Conhecer o funcionamento do Garbage Collector.
- Utilizar ferramentas de monitoramento quando necessário.

---

# Resumo

A JVM é responsável por executar aplicações Java através do Bytecode.

Fluxo:

```text
Código Java

↓

Compilador

↓

Bytecode

↓

JVM

↓

Execução
```

A JVM fornece:

- Portabilidade.
- Gerenciamento automático de memória.
- Otimização de execução.
- Ambiente controlado para aplicações Java.

Entender a JVM é fundamental para desenvolver aplicações Java com melhor desempenho e compreender como a linguagem funciona internamente.