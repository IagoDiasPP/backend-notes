# Rate Limit

**Objetivo:** Entender o que é Rate Limit e como ele protege aplicações contra excesso de requisições e abusos.

---

# O que é Rate Limit?

Rate Limit é uma técnica que limita a quantidade de requisições que um usuário ou sistema pode fazer em determinado período.

Exemplo:

```text
100 requisições

por minuto
```

Após atingir o limite:

```text
Novas requisições são bloqueadas
```

---

# Por que utilizar?

Sem Rate Limit:

```text
Ataque ou abuso

↓

Muitas requisições

↓

Servidor sobrecarregado
```

Com Rate Limit:

```text
Muitas requisições

↓

Bloqueio controlado
```

---

# Exemplos de uso

## Login

Evitar ataques de força bruta:

```text
5 tentativas

por minuto
```

---

## APIs públicas

Controlar consumo:

```text
1000 chamadas

por hora
```

---

# Como funciona?

O sistema registra as requisições realizadas.

Fluxo:

```text
Cliente envia requisição

↓

Verifica limite

↓

Permitido?

↓

Executa ou bloqueia
```

---

# Resposta quando excede limite

Normalmente retorna:

```http
429 Too Many Requests
```

Significa:

```text
Muitas requisições realizadas
```

---

# Estratégias comuns

## Fixed Window

Conta requisições dentro de uma janela fixa.

Exemplo:

```text
100 requisições

das 10:00 às 10:01
```

---

## Sliding Window

Considera uma janela de tempo móvel.

Exemplo:

```text
Últimos 60 segundos
```

Mais preciso que Fixed Window.

---

## Token Bucket

Utiliza tokens para controlar requisições.

Exemplo:

```text
100 tokens disponíveis

Cada requisição consome 1
```

---

# Rate Limit em aplicações Spring Boot

Pode ser implementado usando:

```text
Bucket4j

Redis

API Gateway

Cloud services
```

Exemplo de arquitetura:

```text
Cliente

↓

API Gateway

↓

Rate Limit

↓

Spring Boot API
```

---

# Rate Limit x Autenticação

São conceitos diferentes.

Autenticação:

```text
Quem é o usuário?
```

Rate Limit:

```text
Quanto ele pode usar?
```

Podem trabalhar juntos.

---

# Quando utilizar?

Utilize Rate Limit quando:

- Possui APIs públicas.
- Possui login.
- Possui serviços críticos.
- Precisa evitar abuso.

---

# Erros comuns

- Criar limite igual para todos os endpoints.
- Bloquear usuários legítimos.
- Não considerar diferentes níveis de usuário.
- Não monitorar bloqueios.

---

# Boas práticas

- Definir limites por endpoint.
- Usar Redis em ambientes distribuídos.
- Criar limites diferentes para usuários e serviços.
- Monitorar respostas 429.

---

# Cola rápida

### Rate Limit

Controle de quantidade de requisições.

---

### Exemplo:

```text
Cliente

↓

100 requisições/minuto

↓

Bloqueio após limite
```

---

# Resumo

Rate Limit protege aplicações contra abuso, ataques e excesso de consumo de recursos.

Fluxo:

```text
Requisição

↓

Verificação do limite

↓

Permite ou bloqueia
```

É uma prática importante para segurança e estabilidade de APIs.
```