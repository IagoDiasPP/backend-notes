# Service Discovery

**Objetivo:** Entender como funciona o Service Discovery e como ele permite que microsserviços encontrem uns aos outros automaticamente.

---

# O que é Service Discovery?

Service Discovery é um mecanismo utilizado em arquiteturas distribuídas para localizar serviços automaticamente.

Em microsserviços, os endereços dos serviços podem mudar constantemente.

Exemplo:

```text
Pedido Service

↓

Precisa encontrar

↓

Pagamento Service
```

O Service Discovery resolve essa localização.

---

# Problema sem Service Discovery

Sem descoberta automática:

```text
Pedido Service

↓

http://192.168.1.10:8080
```

Se o serviço mudar de endereço:

```text
192.168.1.10

↓

192.168.1.20
```

A aplicação precisa ser alterada.

---

# Com Service Discovery

Os serviços se registram em um servidor de descoberta.

Fluxo:

```text
Serviço inicia

↓

Registra localização

↓

Outros serviços consultam

↓

Encontram serviço
```

---

# Service Registry

É o local onde os serviços ficam registrados.

Ele armazena informações como:

```text
Nome do serviço

Endereço

Porta

Status
```

Exemplo:

```text
PAYMENT-SERVICE

↓

localhost:8082
```

---

# Tipos de Discovery

## Client-side Discovery

O cliente consulta o registro e escolhe o serviço.

Fluxo:

```text
Cliente

↓

Service Registry

↓

Escolhe instância

↓

Chama serviço
```

---

## Server-side Discovery

Um intermediário faz a descoberta.

Fluxo:

```text
Cliente

↓

Load Balancer

↓

Service Registry

↓

Serviço
```

---

# Exemplos de ferramentas

Algumas soluções:

```text
Eureka

Consul

Kubernetes Service Discovery
```

---

# Relação com Microsserviços

Em sistemas grandes:

```text
Usuário Service

Pedido Service

Pagamento Service

Estoque Service
```

A quantidade de serviços aumenta.

O Service Discovery evita configurações fixas de endereço.

---

# Service Discovery e API Gateway

Normalmente trabalham juntos:

```text
Cliente

↓

API Gateway

↓

Service Discovery

↓

Microsserviço
```

O Gateway encontra automaticamente o serviço correto.

---

# Quando utilizar?

Utilize quando:

- Existem vários microsserviços.
- Serviços possuem múltiplas instâncias.
- O ambiente muda frequentemente.
- Existe escalabilidade dinâmica.

---

# Erros comuns

- Usar endereços fixos em microsserviços.
- Não verificar saúde dos serviços.
- Não remover serviços indisponíveis do registro.

---

# Boas práticas

- Utilizar health checks.
- Registrar e remover serviços automaticamente.
- Monitorar disponibilidade.
- Evitar configurações manuais.

---

# Cola rápida

### Service Discovery

Localização automática de serviços.

---

### Fluxo

```text
Serviço

↓

Registro

↓

Descoberta

↓

Comunicação
```

---

# Resumo

Service Discovery permite que microsserviços encontrem uns aos outros sem depender de endereços fixos.

Fluxo:

```text
Serviço inicia

↓

Registra localização

↓

Outro serviço consulta

↓

Comunicação realizada
```