# JDBC

**Objetivo:** Entender como Java se comunica diretamente com bancos de dados utilizando JDBC e compreender sua relação com tecnologias como JPA e Hibernate.

---

## O que é?

JDBC (Java Database Connectivity) é uma API do Java utilizada para conectar aplicações Java com bancos de dados relacionais.

Ele permite executar comandos SQL diretamente pelo código Java.

Fluxo:

```text
Aplicação Java

      ↓

JDBC

      ↓

Driver do banco

      ↓

Banco de Dados
```

---

## Quando utilizar?

JDBC pode ser utilizado quando:

- É necessário controle direto das consultas SQL.
- A aplicação precisa executar comandos específicos no banco.
- Queremos entender a comunicação entre Java e banco.

Porém, em aplicações Spring Boot modernas, normalmente utilizamos:

- Spring Data JPA.
- Hibernate.

Eles utilizam JDBC internamente para realizar a comunicação com o banco.

---

# Dependências

Para conectar Java com um banco, é necessário o driver específico.

Exemplo MySQL:

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
</dependency>
```

---

# Conexão com o banco

Exemplo:

```java
Connection connection = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/banco",
    "usuario",
    "senha"
);
```

A conexão representa a comunicação aberta entre a aplicação e o banco.

---

# Executando comandos SQL

## Statement

Permite executar comandos SQL.

Exemplo:

```java
Statement statement = connection.createStatement();

statement.execute(
    "INSERT INTO alunos(nome) VALUES ('Iago')"
);
```

---

## PreparedStatement

É a forma recomendada.

Evita SQL Injection e permite parâmetros.

Exemplo:

```java
PreparedStatement ps =
    connection.prepareStatement(
        "INSERT INTO alunos(nome) VALUES (?)"
    );

ps.setString(1, "Iago");

ps.execute();
```

---

# Consultando dados

Utilizamos `ResultSet` para percorrer resultados.

Exemplo:

```java
PreparedStatement ps =
    connection.prepareStatement(
        "SELECT * FROM alunos"
    );

ResultSet result = ps.executeQuery();

while(result.next()) {

    String nome = result.getString("nome");

    System.out.println(nome);
}
```

---

# Fechando recursos

Conexões precisam ser fechadas após o uso.

Forma tradicional:

```java
connection.close();
```

Forma recomendada:

```java
try(Connection connection = DriverManager.getConnection(...)) {

}
```

O Java fecha automaticamente os recursos.

---

# JDBC x JPA/Hibernate

## JDBC

Você escreve o SQL manualmente.

Exemplo:

```sql
SELECT * FROM alunos WHERE id = 1;
```

Controle maior, porém mais código.

---

## JPA/Hibernate

Você trabalha com objetos Java.

Exemplo:

```java
alunoRepository.findById(1);
```

O Hibernate gera o SQL automaticamente.

---

Comparação:

| JDBC | JPA |
|-|-|
| SQL manual | Código Java |
| Mais controle | Mais produtividade |
| Mais código | Menos código |
| Baixo nível | Alto nível |

---

# Erros comuns

- Não fechar conexões.
- Montar SQL concatenando strings.
- Ignorar SQL Injection.
- Não tratar exceções.
- Criar muitas conexões manualmente.

---

# Boas práticas

- Preferir `PreparedStatement`.
- Utilizar pool de conexões em aplicações reais.
- Conhecer SQL mesmo usando JPA.
- Entender o SQL gerado pelo Hibernate.
- Utilizar abstrações como Spring Data JPA quando fizer sentido.

---

# Resumo

JDBC é a tecnologia base que permite Java se comunicar com bancos relacionais.

Mesmo utilizando JPA/Hibernate em aplicações Spring Boot, entender JDBC ajuda a compreender como a persistência de dados funciona internamente.
