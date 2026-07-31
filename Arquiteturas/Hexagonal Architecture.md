# Hexagonal Architecture

**Objetivo:** Entender como funciona a Arquitetura Hexagonal e como ela separa a lógica de negócio das tecnologias externas utilizando o conceito de Ports and Adapters.

---

# O que é Hexagonal Architecture?

A Arquitetura Hexagonal, também conhecida como:

```text
Ports and Adapters
```

é um padrão arquitetural criado para proteger a regra de negócio da aplicação contra dependências externas.

A ideia principal:

```text
O domínio da aplicação não deve depender de detalhes externos.
```

---

# Conceito principal

A aplicação fica no centro e se comunica com o mundo externo através de portas e adaptadores.

Estrutura:

```text
          Entrada

        Adapter

           ↓

        Port

           ↓

      Aplicação

           ↑

        Port

           ↑

        Adapter

          Saída
```

---

# O que são Ports?

Ports são interfaces que definem como a aplicação se comunica com o exterior.

Existem dois tipos principais:

```text
Input Ports

Output Ports
```

---

# Input Ports

Representam ações que podem ser executadas pela aplicação.

Exemplo:

```text
Criar usuário

Buscar pedido

Realizar pagamento
```

Normalmente são interfaces utilizadas pelos casos de uso.

---

# Output Ports

Representam dependências externas que a aplicação precisa utilizar.

Exemplo:

```text
Salvar usuário

Enviar email

Consultar pagamento
```

A aplicação define a interface, mas não sabe a implementação.

---

# O que são Adapters?

Adapters são responsáveis por conectar a aplicação com o mundo externo.

Existem dois tipos:

```text
Driving Adapters

Driven Adapters
```

---

# Driving Adapters

São entradas da aplicação.

Exemplos:

```text
Controller REST

Mensageria

Interface gráfica
```

Eles chamam a aplicação.

Fluxo:

```text
Cliente

↓

Controller

↓

Use Case
```

---

# Driven Adapters

São saídas da aplicação.

Exemplos:

```text
Repository JPA

API externa

Banco de dados
```

A aplicação utiliza através de uma porta.

Fluxo:

```text
Use Case

↓

Port

↓

Adapter

↓

Banco
```

---

# Exemplo em Spring Boot

Estrutura possível:

```text
src/main/java

├── domain
│
├── application
│   ├── ports
│   └── usecases
│
├── adapters
│   ├── in
│   │   └── controller
│   │
│   └── out
│       └── repository
│
└── infrastructure
```

---

# Exemplo de Port

Interface:

```java
public interface CreateUserPort {

    User execute(User user);

}
```

O domínio conhece a interface.

Não conhece:

```text
JPA

Banco

Spring Data
```

---

# Exemplo de Adapter

Implementação:

```java
@Repository
public class UserRepositoryAdapter 
        implements CreateUserPort {

}
```

O adapter sabe como salvar.

---

# Fluxo de uma requisição

Exemplo:

```text
POST /users

↓

Controller Adapter

↓

Input Port

↓

Use Case

↓

Output Port

↓

Repository Adapter

↓

Banco
```

---

# Vantagens

## Independência de tecnologia

É possível trocar:

```text
PostgreSQL

↓

MongoDB
```

sem alterar a regra de negócio.

---

## Testabilidade

Os casos de uso podem ser testados sem:

- Banco.
- API.
- Framework.

---

## Menor acoplamento

A aplicação depende de contratos:

```text
Interface

↓

Implementação
```

---

# Hexagonal x Clean Architecture

As duas possuem objetivos parecidos:

- Separar responsabilidades.
- Proteger domínio.
- Reduzir acoplamento.

Diferença principal:

Clean Architecture:

```text
Camadas concêntricas
```

Hexagonal:

```text
Portas e adaptadores ao redor da aplicação
```

Na prática, podem ser combinadas.

---

# Quando utilizar?

Utilize quando:

- A aplicação possui regras importantes.
- Existem integrações externas.
- O sistema terá longa vida.
- Precisa trocar tecnologias facilmente.

---

# Quando não utilizar?

Para aplicações muito simples:

```text
CRUD pequeno

↓

Pode adicionar complexidade desnecessária
```

---

# Erros comuns

- Criar interfaces sem necessidade.
- Transformar tudo em adapter.
- Criar muitas abstrações.
- Esquecer que o domínio é o centro.

---

# Boas práticas

- Manter domínio independente.
- Criar portas para dependências externas.
- Usar adapters para tecnologias.
- Evitar lógica de negócio em controllers.
- Manter responsabilidades bem definidas.

---

# Cola rápida

### Hexagonal Architecture

Arquitetura baseada em:

```text
Ports

+

Adapters
```

---

### Entrada

```text
Controller

↓

Input Port

↓

Aplicação
```

---

### Saída

```text
Aplicação

↓

Output Port

↓

Adapter

↓

Banco/API
```

---

# Resumo

A Arquitetura Hexagonal organiza a aplicação colocando o domínio no centro e isolando tecnologias externas através de portas e adaptadores.

Fluxo:

```text
Entrada

↓

Aplicação

↓

Saída
```

O objetivo é criar sistemas mais flexíveis, testáveis e independentes de frameworks e infraestrutura.