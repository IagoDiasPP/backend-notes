# Testcontainers

**Objetivo:** Aprender a utilizar Testcontainers para executar testes de integração utilizando bancos de dados reais em containers Docker.

---

# O que é?

Testcontainers é uma biblioteca Java que cria containers Docker automaticamente durante a execução dos testes.

Ao iniciar um teste:

```text
JUnit

      ↓

Testcontainers

      ↓

Container MySQL/PostgreSQL

      ↓

Teste executado

      ↓

Container removido
```

Cada teste utiliza um ambiente limpo e isolado.

---

# Por que utilizar?

Em muitos projetos, os testes utilizam o banco H2.

Problema:

```text
Aplicação

↓

MySQL

Testes

↓

H2
```

Algumas consultas funcionam no H2, mas falham no MySQL ou PostgreSQL.

Com Testcontainers:

```text
Aplicação

↓

MySQL

Testes

↓

Mesmo MySQL
```

Os testes ficam muito mais próximos do ambiente real.

---

# Quando utilizar?

Utilize Testcontainers para testar:

- Repository.
- Consultas JPA.
- Integração com banco.
- Migrações (Flyway/Liquibase).
- Fluxo completo da aplicação.

---

# Dependências

Exemplo para MySQL:

```xml
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>mysql</artifactId>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

---

# Estrutura básica

```java
@Testcontainers
@SpringBootTest
class AlunoIntegrationTest {

    @Container
    static MySQLContainer<?> mysql =
            new MySQLContainer<>("mysql:8.0");

}
```

---

# Explicando as anotações

## @Testcontainers

Habilita o gerenciamento dos containers durante os testes.

---

## @Container

Indica que aquele container será iniciado automaticamente.

Exemplo:

```java
@Container
static MySQLContainer<?> mysql =
        new MySQLContainer<>("mysql:8.0");
```

---

# Fluxo

```text
JUnit

      ↓

Cria container

      ↓

Executa testes

      ↓

Remove container
```

Não é necessário iniciar manualmente o Docker Compose.

---

# Exemplo

```java
@Test
void deveSalvarAluno() {

    Aluno aluno = alunoRepository.save(
            new Aluno(...)
    );

    assertNotNull(aluno.getId());

}
```

O teste grava informações em um banco MySQL real.

---

# Testcontainers x H2

| Característica | H2 | Testcontainers |
|----------------|----|----------------|
| Velocidade | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Banco real | ❌ | ✅ |
| Produção | ❌ | ✅ |
| Confiabilidade | Média | Alta |

---

# Quando utilizar H2?

Ideal para:

- Estudos.
- Projetos simples.
- Testes rápidos.

---

# Quando utilizar Testcontainers?

Ideal para:

- APIs REST.
- Projetos profissionais.
- Consultas JPA complexas.
- Sistemas que utilizam MySQL ou PostgreSQL.

---

# Mercado

Hoje é comum encontrar projetos que utilizam:

- JUnit 5
- Mockito
- MockMvc
- Testcontainers

Essa combinação permite testar desde regras de negócio até integrações completas utilizando um banco real.

---

# Cola rápida

### @Testcontainers

Habilita o gerenciamento dos containers.

---

### @Container

Define o container utilizado durante os testes.

Exemplo:

```java
@Container
static MySQLContainer<?> mysql =
        new MySQLContainer<>("mysql:8");
```

---

### MySQLContainer

Cria um container MySQL temporário.

Também existem:

```java
PostgreSQLContainer

MongoDBContainer

RedisContainer
```

---

### Docker

Para utilizar Testcontainers é necessário que o Docker esteja em execução.

---

# Erros comuns

- Docker desligado.
- Utilizar versão diferente do banco de produção.
- Misturar H2 e Testcontainers sem necessidade.
- Esquecer de adicionar as dependências.

---

# Boas práticas

- Utilizar o mesmo banco da produção.
- Fixar a versão da imagem.
- Deixar cada teste independente.
- Utilizar Testcontainers apenas em testes de integração.

---

# Resumo

Testcontainers executa testes utilizando containers Docker temporários.

Fluxo:

```text
JUnit

      ↓

Docker

      ↓

Banco Real

      ↓

Teste

      ↓

Container removido
```

É a abordagem mais próxima do ambiente de produção e vem sendo adotada cada vez mais em projetos profissionais.