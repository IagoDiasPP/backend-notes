# Lazy Loading

**Objetivo:** Entender como funciona o Lazy Loading no JPA/Hibernate e como ele controla o carregamento de dados relacionados entre entidades.

---

# O que é Lazy Loading?

Lazy Loading é uma estratégia onde o Hibernate carrega os dados de um relacionamento somente quando eles são realmente utilizados.

Exemplo:

```java
@OneToMany(fetch = FetchType.LAZY)
private List<Pedido> pedidos;
```

Nesse caso, ao buscar o usuário, os pedidos não são carregados imediatamente.

---

# Funcionamento

Exemplo:

```java
Usuario usuario = usuarioRepository.findById(1L)
        .get();
```

Nesse momento:

```text
Busca Usuario

↓

Usuario carregado

↓

Pedidos não carregados
```

Quando executamos:

```java
usuario.getPedidos();
```

O Hibernate busca os dados:

```text
Acesso ao relacionamento

↓

Consulta no banco

↓

Pedidos carregados
```

---

# Como o Hibernate faz isso?

O Hibernate utiliza um mecanismo chamado:

```text
Proxy
```

Em vez de carregar imediatamente o objeto relacionado, ele cria uma referência que será substituída pelos dados reais quando necessário.

Fluxo:

```text
Entidade carregada

↓

Proxy criado

↓

Relacionamento acessado

↓

Hibernate busca dados
```

---

# Exemplo prático

Entidade:

```java
@Entity
public class Aluno {

    @OneToMany(fetch = FetchType.LAZY)
    private List<Avaliacao> avaliacoes;

}
```

Busca:

```java
Aluno aluno = repository.findById(1L)
        .get();
```

Até aqui:

```text
Aluno carregado

Avaliações não carregadas
```

Depois:

```java
aluno.getAvaliacoes();
```

Agora:

```text
Hibernate executa consulta

↓

Avaliações carregadas
```

---

# LazyInitializationException

Um dos principais problemas do Lazy Loading acontece quando tentamos acessar um relacionamento depois que a sessão do Hibernate foi encerrada.

Exemplo:

```java
Aluno aluno = repository.findById(1L)
        .get();

return aluno;
```

Depois, fora da sessão:

```java
aluno.getAvaliacoes();
```

Resultado:

```text
Hibernate precisa buscar dados

↓

Sessão fechada

↓

LazyInitializationException
```

---

# Por que acontece em APIs REST?

Em uma API:

```text
Controller

↓

Service

↓

Repository

↓

Banco
```

Depois que a requisição termina, a sessão pode ser encerrada.

Se o JSON tentar acessar um relacionamento Lazy:

```text
Serialização JSON

↓

Acessa atributo Lazy

↓

Hibernate sem sessão

↓

Erro
```

---

# Como evitar?

## Utilizar DTOs

É uma das melhores práticas.

Em vez de retornar:

```java
Aluno
```

Retornar:

```java
AlunoResponseDTO
```

Assim controlamos quais dados serão carregados.

---

## Buscar dados necessários

Exemplo:

```java
JOIN FETCH
```

ou:

```java
@EntityGraph
```

Quando sabemos que o relacionamento será necessário.

---

# Lazy Loading x EAGER

| Lazy | EAGER |
|-|-|
| Carrega quando utilizado | Carrega imediatamente |
| Menor consumo inicial | Pode carregar dados desnecessários |
| Melhor para grandes relacionamentos | Deve ser usado com cuidado |

---

# Lazy Loading e Spring Boot

Em aplicações Spring Boot, o padrão recomendado geralmente é:

```text
Relacionamentos

↓

LAZY

↓

Buscar dados específicos quando necessário
```

Isso evita carregar grandes quantidades de dados sem necessidade.

---

# Cola rápida

### Lazy Loading

Carrega dados somente quando utilizados.

---

### FetchType.LAZY

Configura carregamento preguiçoso no Hibernate.

---

### Proxy

Objeto criado pelo Hibernate para carregar dados posteriormente.

---

### LazyInitializationException

Acontece quando tenta acessar dados Lazy sem sessão ativa.

---

# Quando utilizar?

Utilize Lazy Loading quando:

- Relacionamentos possuem muitos dados.
- Nem sempre as informações serão necessárias.
- A aplicação possui muitos acessos.

---

# Erros comuns

- Retornar entidades diretamente no Controller.
- Acessar relacionamentos Lazy fora da transação.
- Resolver problemas usando EAGER em tudo.
- Ignorar quantidade de dados carregados.

---

# Boas práticas

- Preferir LAZY em relacionamentos grandes.
- Utilizar DTOs para respostas.
- Buscar relacionamentos explicitamente quando necessário.
- Evitar depender do carregamento automático.

---

# Resumo

Lazy Loading permite que o Hibernate carregue relacionamentos apenas quando forem utilizados.

Fluxo:

```text
Buscar entidade

↓

Relacionamento não carregado

↓

Acesso ao relacionamento

↓

Hibernate busca dados
```

Ele melhora performance, mas exige cuidado com o ciclo de vida da sessão do Hibernate.