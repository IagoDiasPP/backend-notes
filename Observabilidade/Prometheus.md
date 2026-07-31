# Prometheus

**Objetivo:** Entender como funciona o Prometheus e como ele é utilizado para coletar, armazenar e analisar métricas de aplicações.

---

# O que é Prometheus?

Prometheus é uma ferramenta de monitoramento baseada em métricas.

Ele coleta valores numéricos de aplicações e serviços para acompanhar o comportamento do sistema.

Exemplos de métricas:

```text
Quantidade de requisições

Tempo de resposta

Uso de memória

Quantidade de erros
```

---

# Como funciona?

O Prometheus utiliza um modelo chamado:

```text
Pull
```

Isso significa que ele busca as métricas da aplicação.

Fluxo:

```text
Aplicação

↓

Expõe métricas

↓

Prometheus coleta

↓

Armazena dados
```

---

# Prometheus no Spring Boot

Em aplicações Spring Boot, normalmente utilizamos:

```text
Spring Boot Actuator

+

Micrometer

+

Prometheus
```

Fluxo:

```text
Spring Boot

↓

Actuator

↓

Endpoint /actuator/prometheus

↓

Prometheus
```

---

# Endpoint Prometheus

O Actuator disponibiliza:

```text
/actuator/prometheus
```

Esse endpoint retorna métricas em um formato que o Prometheus entende.

Exemplo:

```text
http_server_requests_seconds_count

jvm_memory_used_bytes
```

---

# Tipos de métricas

O Prometheus trabalha principalmente com:

```text
Counter

Gauge

Histogram

Summary
```

---

# Counter

Valor que apenas aumenta.

Exemplo:

```text
Quantidade de requisições

Quantidade de erros
```

Fluxo:

```text
10

↓

20

↓

30
```

---

# Gauge

Valor que pode aumentar ou diminuir.

Exemplo:

```text
Memória utilizada

Usuários conectados

Uso de CPU
```

---

# Histogram

Mede distribuição de valores.

Exemplo:

```text
Tempo de resposta das requisições
```

Permite analisar:

```text
Quantas respostas abaixo de 100ms

Quantas acima de 1s
```

---

# Labels

Prometheus utiliza labels para separar informações.

Exemplo:

```text
http_requests_total

method="GET"

status="200"
```

Isso permite analisar:

```text
Quantidade de GET

Quantidade de erros 500

Quantidade por endpoint
```

---

# Consultas com PromQL

Prometheus possui uma linguagem própria:

```text
PromQL
```

Exemplo:

```text
http_requests_total
```

Retorna a quantidade de requisições.

Outro exemplo:

```text
rate(http_requests_total[5m])
```

Mostra a taxa de requisições nos últimos 5 minutos.

---

# Alertas

O Prometheus pode identificar problemas através de regras.

Exemplo:

```text
CPU acima de 90%

durante 5 minutos

↓

Gerar alerta
```

Fluxo:

```text
Métrica

↓

Regra

↓

Alerta

↓

Notificação
```

---

# Prometheus e Grafana

O Prometheus normalmente é usado junto com o Grafana.

Responsabilidades:

```text
Prometheus

↓

Coleta e armazena métricas


Grafana

↓

Cria dashboards visuais
```

---

# O que monitorar?

Em uma API Spring Boot:

```text
Quantidade de requisições

Tempo de resposta

Taxa de erros

Memória JVM

Threads

Banco de dados
```

---

# Quando utilizar?

Utilize Prometheus quando:

- A aplicação está em produção.
- Precisa acompanhar desempenho.
- Precisa criar alertas.
- Possui vários serviços.

---

# Erros comuns

- Coletar métricas sem objetivo.
- Criar métricas demais.
- Não configurar alertas.
- Monitorar apenas aplicação e esquecer banco e infraestrutura.

---

# Boas práticas

- Criar métricas importantes para o negócio.
- Definir alertas úteis.
- Usar labels corretamente.
- Combinar com Grafana.
- Monitorar recursos críticos.

---

# Cola rápida

### Prometheus

Ferramenta de coleta e armazenamento de métricas.

---

### Modelo

```text
Pull

↓

Prometheus busca métricas
```

---

### Spring Boot

```text
Actuator

↓

/actuator/prometheus

↓

Prometheus
```

---

### PromQL

Linguagem para consultar métricas.

---

# Resumo

Prometheus coleta métricas das aplicações e permite acompanhar o comportamento dos sistemas.

Fluxo:

```text
Aplicação

↓

Actuator

↓

Prometheus

↓

Grafana

↓

Dashboards e alertas
```

Ele é uma das principais ferramentas utilizadas para observabilidade em aplicações modernas.