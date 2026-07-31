# Performance

**Objetivo:** Entender como melhorar a performance de aplicações utilizando JPA/Hibernate e evitar problemas comuns de consultas e carregamento de dados.

---

# Performance no JPA/Hibernate

O Hibernate facilita o acesso ao banco, mas algumas configurações podem gerar problemas de desempenho.

Os principais pontos são:

- Quantidade de consultas.
- Dados carregados.
- Tamanho das respostas.
- Forma das consultas.

---

# Problema N+1

Um dos maiores problemas de performance.

Exemplo:

```java
List<Aluno> alunos = repository.findAll();
```

Depois:

```java
aluno.getAvaliacoes();
```

Pode gerar:

```text
1 consulta para alunos

+

N consultas para avaliações
```

Soluções:

- JOIN FETCH.
- Entity Graph.
- DTO Projection.

---

# Evitar EAGER desnecessário

Relacionamentos EAGER carregam dados automaticamente.

Exemplo:

```java
@ManyToOne(fetch = FetchType.EAGER)
```

Problema:

```text
Busca entidade

↓

Carrega todos relacionamentos

↓

Mesmo sem necessidade
```

Preferência:

```java
FetchType.LAZY
```

E buscar dados específicos quando necessário.

---

# Utilizar DTOs

Retornar entidades diretamente pode carregar dados desnecessários.

Evite:

```java
return usuario;
```

Prefira:

```java
return usuarioMapper.toResponse(usuario);
```

Vantagens:

- Controle dos dados retornados.
- Menor quantidade de informações.
- Evita carregamentos inesperados.

---

# Paginação

Buscar grandes quantidades de registros de uma vez prejudica a aplicação.

Evite:

```java
findAll();
```

Em tabelas grandes.

Prefira:

```java
Page<Usuario> findAll(Pageable pageable);
```

Exemplo:

```text
Banco

↓

Busca apenas 20 registros

↓

Retorna página
```

---

# Projeções

Projeções permitem buscar apenas os campos necessários.

Entidade:

```java
Usuario

├── id
├── nome
├── email
└── senha
```

Mas a tela precisa apenas:

```text
nome

email
```

Buscar tudo é desnecessário.

---

# Índices no banco

Índices aceleram buscas em colunas utilizadas frequentemente.

Exemplo:

```sql
CREATE INDEX idx_email
ON usuario(email);
```

Ajuda em consultas:

```sql
WHERE email = ?
```

---

# Batch Operations

Inserir muitos registros individualmente pode ser lento.

Exemplo:

```java
for(Usuario usuario : usuarios){

    repository.save(usuario);

}
```

Pode gerar várias operações separadas.

O Hibernate possui recursos para agrupar operações.

Exemplo:

```properties
spring.jpa.properties.hibernate.jdbc.batch_size=50
```

---

# Monitorar SQL gerado

É importante saber quais consultas o Hibernate está criando.

Exemplo:

```properties
spring.jpa.show-sql=true
```

Ajuda a identificar:

- Consultas repetidas.
- N+1.
- Consultas muito pesadas.

---

# Lazy Loading correto

LAZY ajuda performance, mas precisa ser utilizado corretamente.

Fluxo recomendado:

```text
Entidade

↓

Relacionamentos LAZY

↓

Buscar dados necessários explicitamente

↓

DTO de resposta
```

---

# Evitar consultas dentro de loops

Problema:

```java
for(Aluno aluno : alunos){

    repository.buscarDados(aluno.getId());

}
```

Resultado:

```text
Muitas consultas pequenas
```

Melhor:

```text
Uma consulta preparada

↓

Lista completa
```

---

# Cache

Em sistemas grandes, cache pode reduzir consultas repetidas.

Exemplos:

- Segundo nível do Hibernate.
- Redis.
- Cache da aplicação.

Fluxo:

```text
Busca dado

↓

Verifica cache

↓

Se existir retorna

↓

Senão consulta banco
```

---

# Performance em APIs Spring Boot

Uma API eficiente normalmente combina:

```text
Controller

↓

DTO

↓

Service

↓

Repository otimizado

↓

Banco
```

Com:

- Consultas específicas.
- Paginação.
- Controle de relacionamentos.
- Monitoramento.

---

# Cola rápida

### N+1

Muitas consultas causadas por relacionamentos.

---

### LAZY

Carrega dados somente quando necessário.

---

### DTO

Controla dados retornados pela API.

---

### Pageable

Realiza paginação.

---

### Projection

Busca apenas campos necessários.

---

### Índices

Aceleram consultas no banco.

---

# Quando utilizar?

Preocupe-se com performance quando:

- O banco possui muitos registros.
- A API está lenta.
- Existem muitos relacionamentos.
- Existem consultas frequentes.
- O sistema possui muitos usuários.

---

# Erros comuns

- Usar EAGER em tudo.
- Retornar entidades diretamente.
- Buscar listas enormes sem paginação.
- Ignorar consultas geradas pelo Hibernate.
- Fazer consultas dentro de loops.

---

# Boas práticas

- Utilizar DTOs.
- Usar paginação.
- Monitorar SQL.
- Criar consultas eficientes.
- Utilizar índices corretamente.
- Buscar somente os dados necessários.

---

# Resumo

A performance com JPA/Hibernate depende principalmente de controlar como os dados são buscados.

Fluxo:

```text
Consulta eficiente

↓

Menos dados carregados

↓

Menos consultas

↓

Melhor desempenho
```

Um bom uso de FetchType, DTOs, paginação e consultas otimizadas evita grande parte dos problemas de performance em aplicações Spring Boot.