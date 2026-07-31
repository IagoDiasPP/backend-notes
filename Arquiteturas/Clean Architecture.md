# Clean Architecture

**Objetivo:** Entender os princípios da Clean Architecture e como organizar aplicações de forma que sejam mais flexíveis, testáveis e fáceis de manter.

---

# O que é Clean Architecture?

Clean Architecture é um padrão arquitetural criado para organizar o código separando responsabilidades e regras de negócio das tecnologias externas.

A ideia principal é:

```text
O negócio não deve depender da tecnologia.
```

Exemplo:

```text
Regra de negócio

↓

Não depende de:

Banco de dados

Framework

API

Interface
```

---

# Objetivo da Clean Architecture

Os principais objetivos são:

- Separar responsabilidades.
- Facilitar testes.
- Reduzir acoplamento.
- Permitir troca de tecnologias.
- Manter regras de negócio protegidas.

---

# Regra de Dependência

A principal regra da Clean Architecture:

```text
Dependências apontam para dentro.
```

Ou seja:

```text
Camadas externas

↓

Camadas internas
```

As regras de negócio não conhecem detalhes externos.

---

# Estrutura das camadas

Uma divisão comum:

```text
Entities

↓

Use Cases

↓

Interface Adapters

↓

Frameworks e Drivers
```

---

# Entities

Representam as regras de negócio mais importantes.

Exemplo:

```text
Usuário

Pedido

Pagamento
```

Essa camada não conhece:

- Banco.
- Spring.
- Controllers.

---

# Use Cases

Representam as ações do sistema.

Exemplo:

```text
Criar usuário

Realizar pedido

Cancelar pagamento
```

Responsabilidade:

```text
Executar regras de negócio
```

---

# Interface Adapters

Faz a comunicação entre o sistema e o mundo externo.

Exemplos:

```text
Controllers

DTOs

Mappers

Presenters
```

Responsabilidade:

```text
Converter dados
```

---

# Frameworks e Drivers

É a camada mais externa.

Exemplos:

```text
Spring Boot

JPA

Banco de dados

APIs externas
```

São detalhes de implementação.

---

# Exemplo em Spring Boot

Uma organização possível:

```text
src/main/java

├── domain
│   └── entity
│
├── application
│   └── usecase
│
├── infrastructure
│   ├── repository
│   └── config
│
└── presentation
    ├── controller
    └── dto
```

---

# Fluxo de uma requisição

Exemplo:

```text
Cliente

↓

Controller

↓

Use Case

↓

Regra de negócio

↓

Repository

↓

Banco de dados
```

A regra de negócio continua independente.

---

# Benefícios

## Testabilidade

Como as regras não dependem de frameworks:

```text
Teste

↓

Use Case

↓

Resultado
```

Sem precisar subir banco ou servidor.

---

## Flexibilidade

É possível trocar:

```text
MySQL

↓

PostgreSQL
```

sem alterar regras de negócio.

---

## Manutenção

Código organizado facilita:

- Encontrar problemas.
- Adicionar funcionalidades.
- Trabalhar em equipe.

---

# Clean Architecture x MVC

MVC:

```text
Controller

↓

Service

↓

Repository
```

Clean Architecture vai além:

```text
Frameworks

↓

Adaptadores

↓

Casos de uso

↓

Domínio
```

O foco maior é proteger o domínio.

---

# Quando utilizar?

Utilize Clean Architecture quando:

- O sistema possui regras complexas.
- O projeto terá longa duração.
- Existem muitos módulos.
- É necessário alta testabilidade.

---

# Quando não utilizar?

Para aplicações pequenas, pode adicionar complexidade desnecessária.

Exemplo:

```text
CRUD simples

↓

Arquitetura tradicional pode ser suficiente
```

---

# Erros comuns

- Criar muitas camadas sem necessidade.
- Misturar regra de negócio com Controller.
- Deixar domínio depender do Spring.
- Criar abstrações sem objetivo.

---

# Boas práticas

- Manter regras de negócio independentes.
- Evitar dependência do framework no domínio.
- Utilizar interfaces para inversão de dependência.
- Separar responsabilidades.
- Criar uma estrutura que faça sentido para o projeto.

---

# Cola rápida

### Clean Architecture

Organiza o sistema protegendo as regras de negócio.

---

### Regra principal

```text
Dependências apontam para dentro.
```

---

### Camadas

```text
Entities

↓

Use Cases

↓

Adapters

↓

Frameworks
```

---

# Resumo

Clean Architecture busca criar sistemas organizados, independentes e fáceis de evoluir.

Fluxo:

```text
Entrada

↓

Caso de uso

↓

Regra de negócio

↓

Infraestrutura
```

O principal objetivo é manter o núcleo da aplicação protegido das mudanças externas.