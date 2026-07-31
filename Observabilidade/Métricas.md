# Métricas

**Objetivo:** Entender o que são métricas, como elas ajudam no monitoramento de aplicações e como são utilizadas em sistemas backend.

---

# O que são métricas?

Métricas são valores numéricos que representam o comportamento de uma aplicação.

Elas permitem acompanhar:

- Uso de recursos.
- Quantidade de requisições.
- Tempo de resposta.
- Erros.
- Desempenho do sistema.

Exemplo:

```text
Quantidade de usuários ativos

Tempo médio de resposta

Uso de memória

Quantidade de erros
```

---

# Logs x Métricas

Os dois são importantes, mas possuem objetivos diferentes.

| Logs | Métricas |
|-|-|
| Eventos detalhados | Valores numéricos |
| Mostram o que aconteceu | Mostram tendências |
| Usados para investigar problemas | Usadas para monitorar saúde |

Exemplo:

Log:

```text
Erro ao buscar usuário id=10
```

Métrica:

```text
500 erros nos últimos 5 minutos
```

---

# Tipos principais de métricas

As métricas normalmente são divididas em:

```text
Counter

Gauge

Timer
```

---

# Counter

Representa um valor que aumenta continuamente.

Exemplo:

```text
Quantidade de requisições realizadas

Quantidade de erros

Quantidade de usuários cadastrados
```

Fluxo:

```text
0

↓

1

↓

2

↓

3
```

---

# Gauge

Representa um valor que pode aumentar ou diminuir.

Exemplo:

```text
Memória utilizada

Quantidade de usuários online

Uso de CPU
```

Exemplo:

```text
80%

↓

60%

↓

90%
```

---

# Timer

Mede duração e tempo de execução.

Exemplo:

```text
Tempo para responder uma requisição

Tempo de processamento de uma tarefa
```

Exemplo:

```text
GET /usuarios

Tempo:

150ms
```

---

# Métricas em aplicações Spring Boot

O Spring Boot utiliza o:

```text
Spring Boot Actuator
```

para expor informações da aplicação.

Exemplos:

```text
Memória

CPU

Requests HTTP

Health Check

Métricas personalizadas
```

---

# Exemplos de métricas importantes

## Requisições HTTP

Quantidade de chamadas:

```text
GET /usuarios

1000 requisições
```

---

## Tempo de resposta

Exemplo:

```text
95% das requisições

menores que 200ms
```

---

## Erros

Exemplo:

```text
Quantidade de respostas 500
```

---

## Banco de dados

Exemplo:

```text
Tempo das consultas

Quantidade de conexões
```

---

# Métricas personalizadas

Também podemos criar métricas específicas do negócio.

Exemplo:

```text
Quantidade de pedidos realizados

Quantidade de pagamentos aprovados

Quantidade de cadastros
```

Essas métricas ajudam a entender o comportamento da aplicação.

---

# Métricas e Prometheus

O Prometheus é uma ferramenta utilizada para coletar métricas.

Fluxo:

```text
Aplicação

↓

Actuator expõe métricas

↓

Prometheus coleta

↓

Grafana apresenta gráficos
```

---

# Métricas e Grafana

O Grafana utiliza as métricas para criar dashboards.

Exemplo:

```text
Dashboard da aplicação

├── Requisições por segundo
├── Erros
├── Uso de memória
└── Tempo de resposta
```

---

# O que monitorar em uma API?

Principais métricas:

```text
Quantidade de requisições

Tempo de resposta

Taxa de erros

Uso de memória

Uso de CPU

Conexões com banco
```

---

# Quando utilizar?

Utilize métricas quando:

- A aplicação está em produção.
- Existem muitos usuários.
- É necessário acompanhar desempenho.
- É necessário detectar problemas rapidamente.

---

# Erros comuns

- Monitorar apenas logs.
- Criar métricas sem objetivo.
- Ignorar tempo de resposta.
- Não acompanhar crescimento de recursos.

---

# Boas práticas

- Monitorar métricas importantes para o negócio.
- Criar alertas para problemas críticos.
- Acompanhar tendências.
- Utilizar dashboards.
- Combinar métricas com logs e tracing.

---

# Cola rápida

### Métricas

Valores numéricos sobre o comportamento da aplicação.

---

### Counter

Valor crescente.

---

### Gauge

Valor que aumenta e diminui.

---

### Timer

Mede duração.

---

### Fluxo comum

```text
Spring Boot

↓

Actuator

↓

Prometheus

↓

Grafana
```

---

# Resumo

Métricas permitem acompanhar a saúde e o desempenho de uma aplicação.

Fluxo:

```text
Aplicação

↓

Gera métricas

↓

Ferramenta coleta dados

↓

Dashboard e alertas
```

Elas são fundamentais para manter sistemas confiáveis em ambientes de produção.