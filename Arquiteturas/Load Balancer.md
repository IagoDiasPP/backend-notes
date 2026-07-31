# Load Balancer

**Objetivo:** Entender como funciona um Load Balancer e como ele distribui requisições entre diferentes instâncias de uma aplicação.

---

# O que é Load Balancer?

Load Balancer é um componente responsável por distribuir requisições entre vários servidores ou instâncias de uma aplicação.

Objetivo:

```text
Dividir carga

↓

Melhorar desempenho

↓

Aumentar disponibilidade
```

---

# Problema sem Load Balancer

Imagine uma aplicação com apenas um servidor:

```text
Cliente

↓

Servidor único
```

Problemas:

- Sobrecarga.
- Lentidão.
- Indisponibilidade se o servidor cair.

---

# Com Load Balancer

A aplicação possui várias instâncias:

```text
              Load Balancer

Cliente

        ↓

 ┌───────────────┐
 │               │
API 1          API 2          API 3
```

As requisições são distribuídas.

---

# Como funciona?

Fluxo:

```text
Cliente

↓

Load Balancer

↓

Escolhe uma instância

↓

Servidor processa
```

---

# Algoritmos de distribuição

## Round Robin

Distribui de forma sequencial.

Exemplo:

```text
Requisição 1 → API 1

Requisição 2 → API 2

Requisição 3 → API 3
```

---

## Least Connections

Envia para o servidor com menos conexões ativas.

Exemplo:

```text
API 1 → 100 conexões

API 2 → 20 conexões

↓

Envia para API 2
```

---

## Random

Escolhe uma instância aleatoriamente.

---

# Health Check

O Load Balancer verifica se uma instância está funcionando.

Fluxo:

```text
Servidor responde OK

↓

Recebe requisições
```

Caso contrário:

```text
Servidor fora

↓

Remove temporariamente da distribuição
```

---

# Load Balancer em Microsserviços

Em ambientes com várias instâncias:

```text
Cliente

↓

Gateway

↓

Load Balancer

↓

Serviços
```

Permite escalar aplicações horizontalmente.

---

# Escalabilidade horizontal

Adicionar mais máquinas ou instâncias:

```text
1 API

↓

5 APIs
```

O Load Balancer distribui o tráfego entre elas.

---

# Load Balancer x API Gateway

São diferentes:

## Load Balancer

Responsável por:

```text
Distribuir requisições
```

---

## API Gateway

Responsável por:

```text
Entrada da API

Autenticação

Roteamento

Políticas
```

Podem ser utilizados juntos.

---

# Exemplos de Load Balancer

Algumas soluções:

```text
Nginx

HAProxy

AWS Elastic Load Balancer

Kubernetes Service
```

---

# Quando utilizar?

Utilize quando:

- Existem múltiplas instâncias.
- Precisa alta disponibilidade.
- Precisa distribuir carga.
- A aplicação precisa escalar.

---

# Erros comuns

- Não configurar health checks.
- Distribuir tráfego para servidores indisponíveis.
- Usar apenas um servidor em aplicações críticas.

---

# Boas práticas

- Monitorar servidores.
- Configurar verificações de saúde.
- Utilizar escalabilidade automática quando necessário.
- Combinar com observabilidade.

---

# Cola rápida

### Load Balancer

Distribui requisições entre instâncias.

---

### Fluxo

```text
Cliente

↓

Load Balancer

↓

Servidor disponível
```

---

# Resumo

Load Balancer permite distribuir tráfego entre diferentes instâncias de uma aplicação, aumentando desempenho e disponibilidade.

Fluxo:

```text
Usuário

↓

Load Balancer

↓

Múltiplas instâncias
```