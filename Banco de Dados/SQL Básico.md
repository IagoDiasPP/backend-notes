# SQL Básico

**Objetivo:** Aprender os principais comandos SQL utilizados para criar, consultar e manipular dados em bancos relacionais.

---

## O que é?

SQL (Structured Query Language) é a linguagem utilizada para interagir com bancos de dados relacionais.

Com SQL podemos:

- Criar tabelas.
- Inserir dados.
- Consultar informações.
- Atualizar registros.
- Remover dados.

---

## Quando utilizar?

SQL é utilizado quando precisamos interagir diretamente com o banco de dados.

Mesmo utilizando JPA/Hibernate em aplicações Spring Boot, é importante conhecer SQL para:

- Entender as consultas geradas.
- Criar consultas personalizadas.
- Resolver problemas no banco.
- Analisar dados.

---

# Principais comandos

## SELECT

Utilizado para buscar dados.

Buscar todos os registros:

```sql
SELECT * FROM alunos;
```

Buscar colunas específicas:

```sql
SELECT nome, email FROM alunos;
```

---

## WHERE

Utilizado para filtrar resultados.

Exemplo:

```sql
SELECT * 
FROM alunos
WHERE id = 1;
```

Buscar por email:

```sql
SELECT *
FROM alunos
WHERE email = 'iago@email.com';
```

---

## INSERT

Utilizado para inserir novos registros.

Exemplo:

```sql
INSERT INTO alunos(nome, email)
VALUES ('Iago', 'iago@email.com');
```

---

## UPDATE

Utilizado para atualizar registros existentes.

Exemplo:

```sql
UPDATE alunos
SET nome = 'Novo Nome'
WHERE id = 1;
```

> Sempre utilize WHERE em updates para evitar alterar todos os registros.

---

## DELETE

Utilizado para remover registros.

Exemplo:

```sql
DELETE FROM alunos
WHERE id = 1;
```

> Sempre utilize WHERE para evitar apagar todos os dados da tabela.

---

# Criando tabelas

Exemplo:

```sql
CREATE TABLE alunos (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100),
    email VARCHAR(255)
);
```

Elementos:

```text
PRIMARY KEY
```

Define a identificação única.

```text
AUTO_INCREMENT
```

Gera o id automaticamente.

```text
VARCHAR
```

Define campos de texto.

---

# Alterando tabelas

Adicionar uma coluna:

```sql
ALTER TABLE alunos
ADD COLUMN idade INT;
```

Remover uma coluna:

```sql
ALTER TABLE alunos
DROP COLUMN idade;
```

---

# Relacionamentos

Exemplo:

Tabela aluno:

```text
aluno
- id
- nome
```

Tabela matrícula:

```text
matricula
- id
- aluno_id
```

Criando uma chave estrangeira:

```sql
ALTER TABLE matricula
ADD CONSTRAINT fk_aluno
FOREIGN KEY (aluno_id)
REFERENCES aluno(id);
```

---

# JOIN

Utilizado para buscar dados relacionados entre tabelas.

Exemplo:

Buscar alunos e suas matrículas:

```sql
SELECT *
FROM aluno
INNER JOIN matricula
ON aluno.id = matricula.aluno_id;
```

Tipos comuns:

## INNER JOIN

Retorna apenas registros relacionados.

## LEFT JOIN

Retorna todos da tabela principal mesmo sem relacionamento.

---

# Ordenação

Ordenar resultados:

```sql
SELECT *
FROM alunos
ORDER BY nome;
```

Ordem decrescente:

```sql
ORDER BY nome DESC;
```

---

# Limitação de resultados

Buscar apenas alguns registros:

```sql
SELECT *
FROM alunos
LIMIT 10;
```

---

# Funções comuns

Quantidade de registros:

```sql
SELECT COUNT(*)
FROM alunos;
```

Maior valor:

```sql
SELECT MAX(id)
FROM alunos;
```

Média:

```sql
SELECT AVG(valor)
FROM produtos;
```

---

# Erros comuns

- Esquecer o `WHERE` em UPDATE ou DELETE.
- Criar tabelas sem chave primária.
- Não entender os relacionamentos.
- Fazer consultas sem filtros em tabelas grandes.
- Ignorar índices em consultas frequentes.

---

# Boas práticas

- Utilizar nomes claros para tabelas e colunas.
- Sempre testar consultas antes de executar alterações.
- Evitar armazenar informações duplicadas.
- Criar relacionamentos corretamente.
- Utilizar migrations para controlar mudanças.

---

# Resumo

Os principais comandos SQL utilizados no dia a dia são:

```text
SELECT  → consultar dados

INSERT  → inserir dados

UPDATE  → atualizar dados

DELETE  → remover dados
```

Conhecer SQL é fundamental para trabalhar com bancos relacionais e entender como aplicações backend armazenam e recuperam informações.