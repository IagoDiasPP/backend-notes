# Services

**Objetivo:** Entender como funcionam os Services no Kubernetes e como eles permitem a comunicação entre Pods.

---

# O que é um Service?

Service é um recurso do Kubernetes responsável por expor e criar uma forma estável de comunicação com Pods.

Como Pods podem ser criados e destruídos, seus endereços IP mudam.

O Service resolve esse problema.

---

# Problema sem Service

Sem Service:

```text
Pod 1

IP: 10.0.0.1
```

Se o Pod for recriado:

```text
Pod novo

IP: 10.0.0.5
```

A comunicação quebra.

---

# Com Service

O Service fornece um endereço fixo:

```text
Aplicação

↓

Service

↓

Pods
```

Mesmo que os Pods mudem, o acesso continua funcionando.

---

# Como funciona?

O Service utiliza Labels para encontrar Pods.

Exemplo:

```text
Service

↓

Seleciona:

app=spring-api

↓

Encontra Pods
```

---

# Tipos de Service

## ClusterIP

Tipo padrão.

Permite comunicação apenas dentro do cluster.

Exemplo:

```text
API interna

↓

Banco de dados
```

---

## NodePort

Expõe uma aplicação através de uma porta do Node.

Exemplo:

```text
Usuário

↓

Node:30000

↓

Service

↓

Pod
```

---

## LoadBalancer

Cria um balanceador externo.

Exemplo:

```text
Internet

↓

Load Balancer

↓

Service

↓

Pods
```

Muito usado em cloud.

---

# Service e Spring Boot

Fluxo comum:

```text
Usuário

↓

Service Kubernetes

↓

Pod Spring Boot

↓

API funcionando
```

---

# Service x Pod

Pod:

```text
Executa aplicação
```

Service:

```text
Expõe e conecta aplicações
```

---

# Quando utilizar?

Utilize Services quando:

- Precisa comunicar Pods.
- Precisa expor uma aplicação.
- Precisa de endereço estável.
- Trabalha com microsserviços.

---

# Erros comuns

- Acessar Pods diretamente pelo IP.
- Escolher tipo de Service errado.
- Não configurar Labels corretamente.

---

# Boas práticas

- Utilizar Services para comunicação interna.
- Definir Labels organizadas.
- Usar LoadBalancer apenas quando necessário.
- Evitar expor serviços internos.

---

# Cola rápida

### Service

Abstração de rede para comunicação com Pods.

---

### Fluxo

```text
Cliente

↓

Service

↓

Pods
```

---

### Tipos principais

```text
ClusterIP

NodePort

LoadBalancer
```

---

# Resumo

Services permitem que aplicações no Kubernetes se comuniquem sem depender do IP dos Pods.

Fluxo:

```text
Aplicação

↓

Service

↓

Pods disponíveis
```

Eles são essenciais para criar aplicações distribuídas e estáveis dentro do Kubernetes.
```