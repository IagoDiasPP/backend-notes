# TTL e Expiração

**Objetivo:** Entender o conceito de TTL (Time To Live), como funciona a expiração de dados no Redis e por que esse controle é essencial para manter um cache eficiente.

---

# O que é TTL?

TTL (Time To Live) significa "tempo de vida".

É o período que um dado permanece armazenado no Redis antes de ser removido automaticamente.

Exemplo:

```text
Chave:

usuario:1


TTL:

300 segundos
```

Após 300 segundos:

```text
usuario:1

↓

Removido automaticamente
```

---

# Por que utilizar TTL?

O cache armazena dados temporariamente.

Sem expiração:

```text
Dados antigos

↓

Continuam ocupando memória
```

Com TTL:

```text
Dados temporários

↓

Expiram automaticamente
```

Benefícios:

- Evita crescimento infinito do cache.
- Remove informações desnecessárias.
- Reduz uso de memória.
- Mantém dados mais atualizados.

---

# Como o TTL funciona?

Quando um valor é salvo no Redis:

```text
Chave

+

Valor

+

Tempo de expiração
```

Exemplo:

```text
token:abc

valor: usuário

TTL: 15 minutos
```

O Redis controla o tempo restante.

---

# Consultando TTL

O Redis permite verificar quanto tempo falta para uma chave expirar.

Exemplo:

```bash
TTL usuario:1
```

Resultado:

```text
120
```

Significa:

```text
120 segundos restantes
```

---

# Valores possíveis do TTL

Exemplos:

```text
120

↓

Expira em 120 segundos
```

---

```text
-1

↓

A chave existe, mas não possui expiração
```

---

```text
-2

↓

A chave não existe
```

---

# Definindo TTL no RedisTemplate

Exemplo:

```java
redisTemplate.opsForValue()
        .set(
            "codigo",
            "123456",
            Duration.ofMinutes(5)
        );
```

Fluxo:

```text
Salvar código

↓

5 minutos

↓

Remover automaticamente
```

---

# TTL com Spring Cache

No Spring Cache com Redis, o tempo pode ser configurado.

Exemplo:

```properties
spring.cache.redis.time-to-live=60000
```

O valor representa:

```text
60000 milissegundos

↓

60 segundos
```

---

# Exemplo com Cache de produtos

Imagine:

```text
Produto

Preço: R$100
```

Cache:

```text
produto:1

TTL: 10 minutos
```

Após 10 minutos:

```text
Cache removido

↓

Nova consulta busca banco novamente
```

---

# TTL e dados atualizados

O TTL ajuda a evitar informações muito antigas.

Exemplo:

Banco:

```text
Produto

Preço: R$120
```

Cache antigo:

```text
Produto

Preço: R$100
```

Com TTL:

```text
10 minutos depois

↓

Cache expira

↓

Busca novo valor
```

---

# TTL x Invalidação manual

Existem duas formas de remover cache.

---

# Expiração automática

O Redis remove sozinho.

Exemplo:

```text
TTL = 5 minutos
```

---

# Invalidação manual

A aplicação remove quando necessário.

Exemplo:

```java
redisTemplate.delete("produto:1");
```

Fluxo:

```text
Produto atualizado

↓

Remove cache

↓

Próxima consulta busca banco
```

---

# Quando utilizar TTL?

Utilize TTL para:

- Cache de consultas.
- Tokens temporários.
- Códigos de validação.
- Sessões.
- Dados que podem ficar desatualizados.

Exemplos:

Token:

```text
15 minutos
```

Ranking:

```text
5 minutos
```

Relatório:

```text
1 hora
```

---

# Quando evitar TTL muito curto?

TTL muito pequeno:

```text
10 segundos
```

Pode causar:

- Muitas consultas ao banco.
- Pouco aproveitamento do cache.

---

# Quando evitar TTL muito longo?

TTL muito grande:

```text
30 dias
```

Pode causar:

- Dados desatualizados.
- Uso desnecessário de memória.

---

# Escolhendo um TTL

Depende da característica do dado.

Exemplo:

| Dado | TTL |
|---|---|
| Token de autenticação | Minutos |
| Lista de produtos | Minutos |
| Relatórios | Horas |
| Configurações | Horas ou dias |

---

# TTL no projeto analise-dados

Exemplo:

Processamento de uma análise:

```text
Usuário solicita relatório

↓

Processamento pesado

↓

Resultado salvo no Redis

↓

TTL: 1 hora
```

Após uma hora:

```text
Redis remove

↓

Nova solicitação processa novamente
```

---

# Boas práticas

- Sempre avaliar se o dado precisa expirar.
- Definir TTL de acordo com a regra de negócio.
- Monitorar uso de memória.
- Utilizar invalidação manual quando necessário.
- Evitar valores infinitos no cache.

---

# Erros comuns

- Criar cache sem TTL.
- Usar TTL igual para todos os dados.
- Definir TTL muito curto.
- Ignorar atualização dos dados.
- Depender apenas da expiração automática.

---

# Cola rápida

### TTL

Tempo de vida de uma chave no Redis.

---

### Exemplo:

```text
Chave

↓

Valor

↓

TTL

↓

Expira
```

---

### Valores:

```text
-1 = sem expiração

-2 = não existe
```

---

### Fluxo:

```text
Salvar dado

↓

Definir TTL

↓

Tempo passa

↓

Redis remove
```

---

# Resumo

TTL é um mecanismo essencial do Redis para controlar o ciclo de vida dos dados armazenados.

Ele garante que informações temporárias sejam removidas automaticamente, mantendo o cache eficiente e evitando problemas de memória e dados desatualizados.

Em aplicações Spring Boot, combinar cache com TTL é uma prática comum para criar sistemas rápidos e escaláveis.