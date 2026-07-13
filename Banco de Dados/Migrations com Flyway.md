# Migrations com Flyway

**Objetivo:** Entender como controlar alterações no banco de dados utilizando migrations e a ferramenta Flyway em aplicações Spring Boot.

---

## O que é?

Migration é uma alteração controlada no banco de dados através de arquivos versionados.

O Flyway é uma ferramenta que executa essas alterações automaticamente na inicialização da aplicação.

Exemplo:

```text
V1__create_aluno_table.sql

        ↓

Banco criado


V2__add_role_column.sql

        ↓

Banco atualizado
```

---

## Quando utilizar?

Utilize migrations quando:

- O projeto possui banco de dados.
- Várias pessoas trabalham no código.
- O banco precisa acompanhar versões da aplicação.
- É necessário controlar alterações em produção.

Em projetos reais, migrations são preferíveis ao uso de:

```properties
spring.jpa.hibernate.ddl-auto=update
```

---

# Dependência

Adicionar o Flyway no Maven:

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
```

Para MySQL:

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-mysql</artifactId>
</dependency>
```

---

# Estrutura dos arquivos

As migrations ficam em:

```text
src/main/resources/db/migration
```

Exemplo:

```text
db
└── migration
    ├── V1__create_aluno.sql
    ├── V2__create_role.sql
    └── V3__create_relationship.sql
```

---

# Nome dos arquivos

O padrão é:

```text
V{versão}__{descrição}.sql
```

Exemplo:

```text
V1__create_aluno.sql
```

Regras:

- Começa com `V`.
- Possui uma versão.
- Dois `_` antes da descrição.
- O nome deve ser descritivo.

---

# Exemplo de migration

Criando tabela de alunos:

```sql
CREATE TABLE aluno (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);
```

---

# Criando relacionamento

Exemplo:

Tabela de roles:

```sql
CREATE TABLE role (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL
);
```

Tabela intermediária:

```sql
CREATE TABLE aluno_roles (

    aluno_id INT NOT NULL,

    role_id INT NOT NULL,

    PRIMARY KEY(aluno_id, role_id),

    FOREIGN KEY(aluno_id)
    REFERENCES aluno(id),

    FOREIGN KEY(role_id)
    REFERENCES role(id)
);
```

---

# Configuração no Spring Boot

Exemplo:

```yaml
spring:
  flyway:
    enabled: true

  jpa:
    hibernate:
      ddl-auto: validate
```

O Hibernate apenas verifica se a estrutura está correta.

Ele não cria nem altera tabelas.

---

# Histórico das migrations

O Flyway cria uma tabela:

```text
flyway_schema_history
```

Ela registra:

- migrations executadas;
- versões;
- datas;
- status.

Assim ele sabe quais arquivos já foram aplicados.

---

# Fluxo de trabalho

Quando precisar alterar o banco:

1. Criar novo arquivo SQL.

Exemplo:

```text
V4__add_phone_to_aluno.sql
```

2. Colocar a alteração:

```sql
ALTER TABLE aluno
ADD COLUMN phone VARCHAR(20);
```

3. Executar a aplicação.

O Flyway aplica automaticamente.

---

# Erros comuns

- Alterar uma migration já executada.
- Criar duas migrations com a mesma versão.
- Usar `ddl-auto=update` junto com migrations.
- Não versionar os arquivos SQL.
- Fazer alterações manuais no banco sem registrar.

---

# Boas práticas

- Nunca alterar migrations antigas já executadas.
- Criar uma nova migration para cada alteração.
- Usar nomes descritivos.
- Manter migrations no Git.
- Utilizar `ddl-auto=validate` em projetos com Flyway.

---

# Resumo

Flyway permite controlar a evolução do banco de dados através de arquivos versionados.

O fluxo profissional é:

```text
Alteração necessária

        ↓

Nova migration SQL

        ↓

Commit no Git

        ↓

Aplicação executa Flyway

        ↓

Banco atualizado
```

Com migrations, o banco acompanha a evolução do código de forma organizada e segura.