# API Gateway

**Objetivo:** Entender o papel do API Gateway em arquiteturas distribuídas e como ele centraliza o acesso aos microsserviços.

---

# O que é API Gateway?

API Gateway é um serviço que funciona como uma porta de entrada para uma aplicação composta por vários serviços.

Ele recebe as requisições dos clientes e encaminha para o serviço responsável.

Fluxo:

```text
Cliente

↓

API Gateway

↓

Microsserviço
```

---

# Por que utilizar?

Em uma arquitetura com vários serviços:

```text
Cliente

↓

Usuário API

↓

Pedido API

↓

Pagamento API
```

O cliente precisaria conhecer todos os serviços.

Com Gateway:

```text
Cliente

↓

API Gateway

↓

Serviços internos
```

---

# Responsabilidades do Gateway

## Roteamento

Encaminha a requisição para o serviço correto.

Exemplo:

```text
/api/users

↓

Usuário Service
```

```text
/api/orders

↓

Pedido Service
```

---

## Autenticação

Pode validar o usuário antes de acessar os serviços.

Exemplo:

```text
Request

↓

JWT válido?

↓

Permite acesso
```

---

## Rate Limit

Controla quantidade de requisições.

Exemplo:

```text
100 requisições por minuto

↓

Bloqueia excesso
```

---

## Logs e Monitoramento

Pode registrar:

- Requisições.
- Erros.
- Tempo de resposta.

---

# API Gateway e JWT

Fluxo comum:

```text
Cliente envia JWT

↓

API Gateway valida token

↓

Encaminha requisição

↓

Serviço processa
```

Isso evita repetir validações em vários pontos.

---

# API Gateway x Load Balancer

São conceitos diferentes.

Load Balancer:

```text
Distribui tráfego entre servidores
```

API Gateway:

```text
Controla entrada e regras da API
```

Um sistema pode utilizar os dois.

---

# Exemplos de API Gateway

Algumas soluções:

```text
Spring Cloud Gateway

Kong

AWS API Gateway
```

---

# Quando utilizar?

Utilize quando:

- Existem vários microsserviços.
- Precisa centralizar autenticação.
- Precisa controlar acesso.
- Precisa de um único ponto de entrada.

---

# Erros comuns

- Colocar regra de negócio no Gateway.
- Transformar o Gateway em um monólito.
- Deixar todos os serviços expostos diretamente.

---

# Boas práticas

- Usar o Gateway apenas para funções de entrada.
- Manter regras de negócio nos serviços.
- Proteger comunicação interna.
- Monitorar requisições.

---

# Cola rápida

### API Gateway

Ponto único de entrada para microsserviços.

---

### Responsabilidades

```text
Roteamento

Autenticação

Rate Limit

Monitoramento
```

---

# Resumo

API Gateway simplifica a comunicação entre clientes e microsserviços, centralizando funções comuns como autenticação e roteamento.

Fluxo:

```text
Cliente

↓

API Gateway

↓

Microsserviços
```