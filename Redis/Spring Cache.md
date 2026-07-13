# Spring Cache

**Objetivo:** Entender como utilizar o mecanismo de cache do Spring Boot através do Spring Cache, conhecendo suas principais anotações e como integrá-lo com diferentes provedores de cache, como o Redis.

---

# O que é?

Spring Cache é uma abstração do Spring Framework que permite adicionar cache nas aplicações sem precisar implementar manualmente toda a lógica de armazenamento e busca.

Ele funciona como uma camada entre a aplicação e o sistema de cache.

Fluxo:

```text
Aplicação

↓

Spring Cache

↓

Redis / Memória / Outro Cache
```

---

# Por que utilizar?

Sem Spring Cache, o desenvolvedor precisa controlar manualmente:

- Verificar se existe no cache.
- Buscar dados.
- Salvar no cache.
- Remover dados antigos.

Com Spring Cache:

```java
@Cacheable("usuarios")
public Usuario buscar(Integer id){

}
```

O Spring controla esse comportamento automaticamente.

---

# Dependência

Para utilizar o Spring Cache:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

---

# Habilitando o Cache

Primeiro é necessário ativar o suporte ao cache.

Na classe principal:

```java
@SpringBootApplication
@EnableCaching
public class AnaliseDadosApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            AnaliseDadosApplication.class,
            args
        );
    }
}
```

A anotação:

```java
@EnableCaching
```

habilita o mecanismo de cache do Spring.

---

# Principais anotações

O Spring Cache possui algumas anotações principais:

- `@Cacheable`
- `@CachePut`
- `@CacheEvict`

---

# @Cacheable

É utilizada para armazenar o resultado de um método no cache.

Funcionamento:

Primeira chamada:

```text
Método executa

↓

Resultado salvo no cache
```

Próximas chamadas:

```text
Busca cache

↓

Retorna resultado

↓

Método não executa
```

---

# Exemplo

```java
@Cacheable("alunos")
public Aluno buscarPorId(Integer id){

    return alunoRepository.findById(id)
            .orElseThrow();

}
```

Primeira execução:

```text
buscarPorId(1)

↓

Banco de dados

↓

Redis
```

Segunda execução:

```text
buscarPorId(1)

↓

Redis
```

---

# Nome do cache

O valor:

```java
@Cacheable("alunos")
```

define o nome do cache.

Exemplo:

```java
@Cacheable("produtos")
```

Cria um cache chamado:

```text
produtos
```

---

# Chave do cache

Por padrão, o Spring utiliza os parâmetros do método como chave.

Exemplo:

```java
buscarPorId(10)
```

Chave:

```text
10
```

Cache:

```text
alunos::10
```

---

# Definindo chave manualmente

Podemos utilizar:

```java
key
```

Exemplo:

```java
@Cacheable(
    value = "alunos",
    key = "#id"
)
public Aluno buscar(Integer id){

}
```

---

# @CachePut

Executa o método e atualiza o cache.

Diferente do:

```java
@Cacheable
```

que tenta buscar antes.

Exemplo:

```java
@CachePut("alunos")
public Aluno atualizar(Aluno aluno){

    return alunoRepository.save(aluno);

}
```

Fluxo:

```text
Atualiza banco

↓

Atualiza cache
```

---

# Quando utilizar @CachePut?

Normalmente utilizado em:

- Atualizações.
- Criações.
- Sincronização de dados.

Exemplo:

```text
Usuário altera perfil

↓

Banco atualizado

↓

Cache atualizado
```

---

# @CacheEvict

Remove dados do cache.

Exemplo:

```java
@CacheEvict("alunos")
public void deletar(Integer id){

    alunoRepository.deleteById(id);

}
```

Fluxo:

```text
Remove banco

↓

Remove cache
```

---

# Remover todos os dados

Utilizando:

```java
allEntries = true
```

Exemplo:

```java
@CacheEvict(
    value = "alunos",
    allEntries = true
)
```

Remove todos os registros daquele cache.

---

# Exemplo completo em Service

```java
@Service
@RequiredArgsConstructor
public class AlunoService {


    private final AlunoRepository repository;


    @Cacheable("alunos")
    public Aluno buscar(Integer id){

        return repository.findById(id)
                .orElseThrow();

    }


    @CachePut("alunos")
    public Aluno atualizar(Aluno aluno){

        return repository.save(aluno);

    }


    @CacheEvict("alunos")
    public void remover(Integer id){

        repository.deleteById(id);

    }

}
```

---

# Spring Cache com Redis

O Spring Cache funciona com diferentes implementações.

Exemplo:

```text
Spring Cache

↓

Redis
```

ou:

```text
Spring Cache

↓

Memória da JVM
```

A aplicação utiliza a mesma API, mudando apenas o provedor.

---

# Configuração básica com Redis

Dependência:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

Configuração:

```properties
spring.data.redis.host=localhost

spring.data.redis.port=6379
```

---

# Arquitetura final

Com Redis:

```text
Controller

↓

Service

↓

Spring Cache

↓

Redis

↓

Banco PostgreSQL
```

---

# Exemplo no projeto analise-dados

Imagine uma consulta pesada:

```java
buscarAnaliseMensal()
```

Com cache:

```java
@Cacheable("analises")
public Analise buscarAnaliseMensal(){

    return processarDados();

}
```

Fluxo:

Primeira vez:

```text
Processa dados

↓

Salva Redis
```

Próximas:

```text
Redis

↓

Retorna resultado
```

---

# Boas práticas

- Utilizar cache em métodos de leitura.
- Não aplicar cache em tudo.
- Escolher boas chaves.
- Definir tempo de expiração.
- Invalidar cache quando dados mudarem.
- Monitorar utilização.

---

# Erros comuns

- Esquecer de adicionar `@EnableCaching`.
- Utilizar cache em métodos que alteram dados.
- Não remover cache após atualização.
- Criar chaves inconsistentes.
- Armazenar objetos muito grandes.

---

# Cola rápida

### Ativar cache:

```java
@EnableCaching
```

---

### Buscar do cache:

```java
@Cacheable
```

---

### Atualizar cache:

```java
@CachePut
```

---

### Remover cache:

```java
@CacheEvict
```

---

### Fluxo:

```text
Service

↓

Spring Cache

↓

Redis

↓

Banco
```

---

# Resumo

Spring Cache simplifica a implementação de cache em aplicações Spring Boot.

Com poucas anotações, é possível controlar armazenamento, atualização e remoção de dados em cache.

Em aplicações profissionais, ele é frequentemente utilizado junto com Redis para melhorar desempenho e reduzir carga no banco de dados.