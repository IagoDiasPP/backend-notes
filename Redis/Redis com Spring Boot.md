# Redis com Spring Boot

**Objetivo:** Aprender como integrar o Redis em uma aplicação Spring Boot, configurando a conexão, utilizando seus recursos e entendendo como ele participa da arquitetura da aplicação.

---

# O que é?

A integração entre Redis e Spring Boot permite que a aplicação utilize o Redis como armazenamento em memória para diferentes necessidades.

Exemplos:

- Cache.
- Sessões.
- Armazenamento temporário.
- Filas.
- Controle de requisições.

Arquitetura:

```text
Spring Boot

↓

Redis

↓

Dados temporários
```

---

# Dependências

Para integrar Redis ao Spring Boot, utilizamos o Spring Data Redis.

Dependência:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

Ela fornece:

- Cliente Redis.
- Integração com Spring.
- RedisTemplate.
- Configurações automáticas.

---

# Executando Redis

Durante o desenvolvimento, o Redis pode ser executado utilizando Docker.

Exemplo:

```yaml
services:

  redis:

    image: redis

    ports:
      - "6379:6379"
```

Após iniciar:

```text
Spring Boot

↓

localhost:6379

↓

Redis
```

---

# Configuração

No arquivo:

```text
application.properties
```

Configuramos a conexão.

Exemplo:

```properties
spring.data.redis.host=localhost

spring.data.redis.port=6379
```

---

# Conexão com Redis

O Spring Boot cria automaticamente a conexão através das propriedades configuradas.

Fluxo:

```text
application.properties

↓

Spring Data Redis

↓

Redis Connection

↓

Servidor Redis
```

---

# RedisTemplate

O RedisTemplate é uma classe utilizada para interagir diretamente com o Redis.

Ele permite:

- Salvar valores.
- Buscar dados.
- Remover informações.
- Trabalhar com diferentes estruturas.

---

# Exemplo de RedisTemplate

```java
@Service
@RequiredArgsConstructor
public class CacheService {

    private final RedisTemplate<String, Object> redisTemplate;


    public void salvar(String chave, Object valor){

        redisTemplate.opsForValue()
                .set(chave, valor);

    }

}
```

---

# Salvando dados

Exemplo:

```java
redisTemplate.opsForValue()
        .set(
            "usuario:1",
            usuario
        );
```

Resultado no Redis:

```text
usuario:1

↓

Objeto Usuario
```

---

# Buscando dados

Exemplo:

```java
Object usuario =
        redisTemplate.opsForValue()
                .get("usuario:1");
```

Fluxo:

```text
Chave

↓

Redis

↓

Valor retornado
```

---

# Removendo dados

Exemplo:

```java
redisTemplate.delete("usuario:1");
```

Resultado:

```text
usuario:1

↓

Removido
```

---

# Definindo tempo de expiração

Podemos definir TTL diretamente:

```java
redisTemplate.opsForValue()
        .set(
            "token",
            valor,
            Duration.ofMinutes(15)
        );
```

Fluxo:

```text
Token criado

↓

15 minutos

↓

Expira automaticamente
```

---

# RedisTemplate x Spring Cache

Existem duas formas comuns de utilizar Redis no Spring Boot.

---

# RedisTemplate

Uso mais manual.

O desenvolvedor controla:

- Chaves.
- Valores.
- Expiração.
- Operações.

Exemplo:

```java
redisTemplate.opsForValue()
```

Utilizado quando precisamos de maior controle.

---

# Spring Cache

Uso mais abstrato.

O Spring controla:

- Armazenamento.
- Busca.
- Atualização.

Exemplo:

```java
@Cacheable("usuarios")
```

Utilizado para cache de métodos.

---

# Comparação

| RedisTemplate | Spring Cache |
|---|---|
| Controle manual | Abstração automática |
| Mais flexível | Mais simples |
| Trabalha diretamente com Redis | Trabalha com cache |
| Útil para regras específicas | Útil para consultas |

---

# Exemplo prático

Imagine uma API de produtos.

Sem Redis:

```text
GET /produtos/1

↓

PostgreSQL

↓

Resposta
```

Com Redis:

Primeira chamada:

```text
GET /produtos/1

↓

Banco

↓

Salva Redis
```

Próximas:

```text
GET /produtos/1

↓

Redis

↓

Resposta rápida
```

---

# Redis em uma arquitetura real

Exemplo:

```text
Cliente

↓

Controller

↓

Service

↓

Redis

↓

Repository

↓

PostgreSQL
```

O Service decide quando utilizar cache e quando consultar o banco.

---

# Exemplo no projeto analise-dados

Uma análise pode possuir processamento pesado.

Fluxo:

```text
Usuário solicita análise

↓

Service verifica Redis

↓

Existe resultado?

↓

Sim → retorna cache

↓

Não → processa dados

↓

Salva Redis

↓

Retorna resposta
```

---

# Configuração com variáveis de ambiente

Em produção, não deixar:

```properties
spring.data.redis.password=senha
```

Utilizar:

```properties
spring.data.redis.password=${REDIS_PASSWORD}
```

Variável:

```text
REDIS_PASSWORD
```

---

# Boas práticas

- Utilizar nomes de chave organizados.
- Definir TTL quando necessário.
- Não armazenar dados sensíveis sem proteção.
- Escolher entre RedisTemplate e Spring Cache conforme a necessidade.
- Monitorar tamanho do cache.
- Utilizar Redis como complemento do banco principal.

---

# Erros comuns

- Esquecer de iniciar o Redis.
- Configurar porta incorreta.
- Salvar objetos muito grandes.
- Não definir expiração.
- Usar Redis como substituto do banco principal.
- Misturar lógica de cache no Controller.

---

# Cola rápida

### Dependência:

```xml
spring-boot-starter-data-redis
```

---

### Porta padrão:

```text
6379
```

---

### Operações:

Salvar:

```java
set()
```

Buscar:

```java
get()
```

Remover:

```java
delete()
```

---

### Arquitetura:

```text
Spring Boot

↓

Redis

↓

PostgreSQL
```

---

# Resumo

Integrar Redis ao Spring Boot permite adicionar uma camada de armazenamento rápido à aplicação.

As principais formas são:

```text
Spring Cache

↓

Cache automático


RedisTemplate

↓

Controle manual
```

Em aplicações backend modernas, Redis é utilizado junto ao banco principal para melhorar desempenho, reduzir consultas e aumentar a escalabilidade.