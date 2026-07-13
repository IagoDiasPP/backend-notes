# Introdução aos Design Patterns

**Objetivo:** Entender o que são Design Patterns, quais problemas eles resolvem e por que são importantes no desenvolvimento de software profissional.

---

# O que são Design Patterns?

Design Patterns (Padrões de Projeto) são soluções reutilizáveis para problemas comuns de desenvolvimento de software.

Eles não são códigos prontos, mas modelos de organização que ajudam a criar sistemas mais:

- Flexíveis.
- Manuteníveis.
- Escaláveis.
- Fáceis de entender.

---

# Por que utilizar Design Patterns?

Durante o desenvolvimento de sistemas, alguns problemas aparecem repetidamente.

Exemplo:

```text
Como criar objetos complexos?

Como evitar muitas condições?

Como permitir troca de comportamentos?

Como organizar comunicação entre objetos?
```

Design Patterns oferecem soluções já conhecidas para esses problemas.

---

# Exemplo sem Design Pattern

Imagine diferentes formas de pagamento:

```java
if(tipo.equals("PIX")){

    pagarPix();

}

else if(tipo.equals("CARTAO")){

    pagarCartao();

}

else if(tipo.equals("BOLETO")){

    pagarBoleto();

}
```

Problemas:

- Muitos `if/else`.
- Difícil adicionar novas opções.
- Código cresce rapidamente.

---

# Com Design Pattern

Utilizando Strategy:

```text
Pagamento

↓

Strategy

↓

PIX

Cartão

Boleto
```

Cada comportamento fica separado.

Benefícios:

- Código organizado.
- Fácil adicionar novas regras.
- Menos alterações em código existente.

---

# Origem dos Design Patterns

Os padrões mais conhecidos foram popularizados pelo livro:

```text
Design Patterns:
Elements of Reusable Object-Oriented Software
```

Escrito pelo grupo conhecido como:

```text
Gang of Four (GoF)
```

Os autores:

- Erich Gamma.
- Richard Helm.
- Ralph Johnson.
- John Vlissides.

---

# Categorias dos Design Patterns

Os padrões são divididos em três grupos principais.

---

# 1. Criacionais

Responsáveis pela criação de objetos.

Objetivo:

```text
Como criar objetos de forma organizada?
```

Exemplos:

- Singleton.
- Factory.
- Builder.

---

# 2. Estruturais

Responsáveis pela organização entre objetos.

Objetivo:

```text
Como organizar classes e relacionamentos?
```

Exemplos:

- Adapter.
- Decorator.
- Facade.

---

# 3. Comportamentais

Responsáveis pela comunicação e comportamento dos objetos.

Objetivo:

```text
Como objetos interagem entre si?
```

Exemplos:

- Strategy.
- Observer.
- Command.

---

# Design Patterns e SOLID

Design Patterns trabalham junto com princípios SOLID.

Exemplo:

## Strategy + Open/Closed Principle

Princípio:

```text
Classes devem estar abertas para extensão
e fechadas para alteração.
```

Ao adicionar um novo pagamento:

Antes:

```java
Adicionar novo if
```

Depois:

```text
Nova implementação da interface
```

---

# Design Patterns não são regras obrigatórias

Um erro comum é pensar:

```text
Sempre devo usar Design Pattern
```

Não é verdade.

O padrão deve resolver um problema real.

Exemplo:

Código simples:

```java
public class UsuarioService {

}
```

Não precisa de vários padrões.

---

# Excesso de padrões

Aplicar padrões sem necessidade pode causar:

- Código mais complexo.
- Muitas classes.
- Dificuldade de entendimento.

Exemplo ruim:

```text
Classe

↓

Interface

↓

Factory

↓

Builder

↓

Adapter

↓

Outra classe
```

Para um problema simples.

---

# Design Patterns no Spring Boot

O próprio Spring utiliza vários padrões internamente.

Exemplos:

---

## Singleton

Beans do Spring são Singleton por padrão.

Exemplo:

```java
@Service
public class UsuarioService {

}
```

O Spring cria uma única instância.

---

## Factory

O Spring utiliza factories para criação de objetos.

Exemplo:

```text
ApplicationContext

↓

Criação dos Beans
```

---

## Strategy

Muito utilizado em implementações diferentes.

Exemplo:

```text
PagamentoService

↓

PixPagamento

CartaoPagamento
```

---

## Observer

Utilizado em eventos.

Exemplo:

```java
ApplicationEventPublisher
```

---

## Builder

Muito comum com:

```java
@Builder
```

do Lombok.

---

# Exemplo no projeto analise-dados

Imagine diferentes tipos de análise:

```text
AnaliseService

↓

Tipo de análise

↓

CSV

JSON

XML
```

Sem padrão:

```java
if(tipo.equals("CSV"))

else if(tipo.equals("JSON"))
```

Com Strategy:

```text
AnaliseStrategy

↓

CsvAnalyzer

JsonAnalyzer

XmlAnalyzer
```

Cada classe possui sua responsabilidade.

---

# Quando estudar Design Patterns?

Eles são mais importantes quando:

- O projeto cresce.
- Existem muitas regras de negócio.
- Existem diferentes comportamentos.
- O código começa a ficar difícil de manter.

---

# Benefícios

Utilizar padrões corretamente ajuda a:

- Reduzir acoplamento.
- Melhorar organização.
- Facilitar testes.
- Facilitar manutenção.
- Melhorar comunicação entre desenvolvedores.

---

# Erros comuns

- Decorar padrões sem entender o problema.
- Usar padrões em qualquer lugar.
- Criar abstrações desnecessárias.
- Confundir padrão com arquitetura.
- Copiar exemplos sem adaptar ao contexto.

---

# Cola rápida

### Design Pattern

Solução reutilizável para problemas comuns.

---

Categorias:

```text
Criacionais

↓

Criação de objetos


Estruturais

↓

Organização


Comportamentais

↓

Comunicação
```

---

Exemplos:

```text
Singleton

Factory

Strategy

Builder

Observer
```

---

# Resumo

Design Patterns são soluções conhecidas para problemas recorrentes no desenvolvimento de software.

Eles ajudam a criar sistemas mais organizados, flexíveis e fáceis de manter.

No desenvolvimento backend com Java e Spring Boot, conhecer padrões como Singleton, Factory, Strategy, Builder e Observer ajuda a escrever código mais próximo do utilizado em projetos profissionais.