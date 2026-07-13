# Introdução aos Testes de Software

**Objetivo:** Entender a importância dos testes, os principais tipos e como eles são utilizados em aplicações Spring Boot.

---

# O que são testes?

Testes de software são processos utilizados para verificar se uma aplicação funciona conforme o esperado.

Eles ajudam a encontrar problemas antes que cheguem ao usuário.

Exemplo:

Sem testes:

```text
Alteração no código

        ↓

Erro aparece em produção
```

Com testes:

```text
Alteração no código

        ↓

Testes executados

        ↓

Problema identificado antes do deploy
```

---

# Por que testar?

Testes ajudam a:

- Evitar regressões.
- Aumentar confiança no código.
- Facilitar manutenção.
- Documentar comportamentos esperados.
- Permitir refatorações com segurança.

---

# Tipos principais de testes

## Teste Unitário

Testa uma pequena parte da aplicação isoladamente.

Normalmente testa:

- Classes.
- Métodos.
- Regras de negócio.

Exemplo:

```text
AlunoService

        ↓

Método create()

        ↓

Teste unitário
```

---

## Teste de Integração

Testa a comunicação entre componentes.

Exemplo:

```text
Controller

        ↓

Service

        ↓

Repository

        ↓

Banco
```

Verifica se as partes funcionam juntas.

---

## Teste End-to-End (E2E)

Testa o sistema completo simulando um usuário.

Exemplo:

```text
Cliente

 ↓

API

 ↓

Banco

 ↓

Resposta
```

---

# Pirâmide de testes

Uma aplicação geralmente possui:

```text
          E2E

     Integração

 Testes Unitários
```

Quanto mais próximo do topo:

- Mais caro.
- Mais lento.

Quanto mais próximo da base:

- Mais rápido.
- Mais utilizado.

---

# Testes em aplicações Spring Boot

Uma API normalmente possui testes em várias camadas:

```text
Controller

↓

Service

↓

Repository

↓

Banco
```

Exemplo:

## Service

Testar:

```java
public Aluno create()
```

Verificar:

- Email duplicado.
- Dados corretos.
- Exceções.

---

## Controller

Testar:

```http
POST /alunos
```

Verificar:

- Status HTTP.
- JSON retornado.
- Validações.

---

## Repository

Testar:

- Consultas.
- Persistência.
- Relacionamentos.

---

# Dependência de testes no Spring Boot

Normalmente o Spring Boot já fornece:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

Ela inclui:

- JUnit.
- Mockito.
- AssertJ.
- Spring Test.

---

# Estrutura de testes

Projetos Maven utilizam:

```text
src

├── main

│   └── java

│
└── test

    └── java
```

Exemplo:

```text
src/test/java

com.projeto.service

AlunoServiceTest.java
```

---

# Convenção de nomes

Classe:

```java
AlunoService
```

Teste:

```java
AlunoServiceTest
```

Métodos:

Exemplo:

```java
shouldCreateAlunoWhenEmailIsValid()
```

ou:

```java
deveCriarAlunoQuandoEmailForValido()
```

---

# Erros comuns

- Testar apenas quando aparece erro.
- Não testar regras de negócio.
- Fazer testes dependentes de outros testes.
- Usar banco real em testes unitários.
- Não testar exceções.

---

# Boas práticas

- Testar regras importantes.
- Manter testes simples.
- Cada teste deve validar um comportamento.
- Criar nomes claros.
- Executar testes antes de commits importantes.

---

# Resumo

Testes garantem qualidade e segurança durante a evolução do software.

Os principais tipos são:

```text
Teste Unitário

↓

Teste de Integração

↓

Teste End-to-End
```

Em aplicações Spring Boot, uma boa estratégia é testar principalmente:

- Services.
- Controllers.
- Integrações importantes.

Testes fazem parte do desenvolvimento profissional e ajudam a manter o código confiável.