# FetchType

**Objetivo:** Entender como o JPA/Hibernate controla o carregamento de relacionamentos entre entidades e como escolher entre carregamento LAZY e EAGER.

---

# O que é FetchType?

FetchType define quando os dados de uma associação entre entidades serão carregados pelo Hibernate.

Exemplo:

```java
@Entity
public class Usuario {

    @OneToMany
    private List<Pedido> pedidos;

}
```

Nesse relacionamento, o Hibernate precisa decidir quando buscar os pedidos do usuário.

Essa decisão é controlada pelo FetchType.

---

# Tipos de FetchType

O JPA possui dois tipos principais:

```text
LAZY

EAGER
```

---

# LAZY

No modo LAZY, os dados relacionados só são carregados quando realmente forem utilizados.

Exemplo:

```java
@OneToMany(fetch = FetchType.LAZY)
private List<Pedido> pedidos;
```

Fluxo:

```text
Busca Usuario

↓

Apenas Usuario é carregado

↓

Acessa pedidos

↓

Hibernate busca pedidos
```

Vantagem:

- Menos consultas desnecessárias.
- Melhor uso de memória.
- Melhor performance em muitos cenários.

---

# EAGER

No modo EAGER, os dados relacionados são carregados junto com a entidade principal.

Exemplo:

```java
@ManyToOne(fetch = FetchType.EAGER)
private Usuario usuario;
```

Fluxo:

```text
Busca Pedido

↓

Hibernate busca Pedido

↓

Busca Usuario junto
```

Problema:

Pode carregar dados que nunca serão utilizados.

---

# Padrão do JPA

Cada relacionamento possui um comportamento padrão.

| Relacionamento | Padrão |
|---|---|
| @OneToOne | EAGER |
| @ManyToOne | EAGER |
| @OneToMany | LAZY |
| @ManyToMany | LAZY |

Mesmo assim, é recomendado definir explicitamente quando necessário.

---

# LAZY e o problema da sessão

Como o LAZY busca os dados somente quando necessário, ele depende da sessão do Hibernate estar aberta.

Exemplo:

```java
Usuario usuario = repository.findById(1L)
        .get();

usuario.getPedidos();
```

Se a sessão já estiver fechada:

```text
Tentativa de buscar dados

↓

Hibernate sem conexão ativa

↓

LazyInitializationException
```

---

# FetchType em APIs Spring Boot

Em APIs REST, normalmente preferimos LAZY para evitar carregamentos desnecessários.

Exemplo:

```java
@Entity
public class Aluno {

    @OneToMany(fetch = FetchType.LAZY)
    private List<Avaliacao> avaliacoes;

}
```

Se o endpoint retornar apenas o aluno:

```json
{
    "id": 1,
    "nome": "Iago"
}
```

não faz sentido carregar todas as avaliações.

---

# Problema do EAGER

Imagine:

```java
@Entity
public class Usuario {

    @OneToMany(fetch = FetchType.EAGER)
    private List<Pedido> pedidos;

}
```

Ao buscar um usuário:

```text
GET /usuarios/1

↓

Busca usuário

↓

Busca todos os pedidos

↓

Retorna resposta
```

Mesmo que a tela não precise dos pedidos, eles serão carregados.

Em sistemas grandes isso pode causar:

- Muitas consultas.
- Maior consumo de memória.
- Lentidão.

---

# FetchType e DTOs

Uma boa prática em APIs é utilizar DTOs para controlar quais dados serão retornados.

Exemplo:

Entidade:

```java
Usuario

├── id
├── nome
└── pedidos
```

Resposta simples:

```json
{
    "id": 1,
    "nome": "Iago"
}
```

Resposta detalhada:

```json
{
    "id": 1,
    "nome": "Iago",
    "pedidos": []
}
```

O DTO evita carregar informações desnecessárias.

---

# Cola rápida

### FetchType

Define quando relacionamentos serão carregados.

---

### LAZY

Carrega somente quando utilizado.

---

### EAGER

Carrega imediatamente junto com a entidade.

---

### Recomendação

Preferir LAZY e buscar dados específicos quando necessário.

---

# Quando utilizar?

Utilize LAZY quando:

- A relação possui muitos dados.
- Nem sempre o relacionamento será utilizado.
- A aplicação possui muitos endpoints.

Utilize EAGER com cuidado em:

- Dados pequenos.
- Relações sempre necessárias.

---

# Erros comuns

- Usar EAGER em todos os relacionamentos.
- Retornar entidades diretamente no Controller.
- Ignorar quantidade de dados carregados.
- Não entender LazyInitializationException.

---

# Boas práticas

- Preferir LAZY como padrão.
- Usar DTOs para controlar respostas.
- Buscar relacionamentos somente quando necessário.
- Utilizar consultas específicas quando precisar de dados relacionados.

---

# Resumo

FetchType controla quando o Hibernate carrega os relacionamentos entre entidades.

O comportamento mais utilizado em aplicações Spring Boot é:

```text
LAZY

↓

Busca somente quando necessário

↓

Menos consultas desnecessárias

↓

Melhor performance
```

Escolher corretamente o FetchType ajuda a evitar problemas de performance em aplicações JPA/Hibernate.