# Grafana

**Objetivo:** Entender como funciona o Grafana e como ele é utilizado para visualizar métricas e criar dashboards de monitoramento.

---

# O que é Grafana?

Grafana é uma ferramenta de visualização e análise de dados.

Ele transforma métricas coletadas por ferramentas como o Prometheus em gráficos e dashboards.

Exemplo:

```text
Métricas

↓

Grafana

↓

Gráficos e painéis
```

---

# Relação com Prometheus

O Grafana normalmente não coleta métricas.

Ele consulta fontes de dados.

Exemplo:

```text
Spring Boot

↓

Actuator

↓

Prometheus

↓

Grafana
```

Responsabilidades:

```text
Prometheus

↓

Coleta e armazena


Grafana

↓

Exibe e analisa
```

---

# Dashboards

Dashboard é um conjunto de gráficos que mostram informações da aplicação.

Exemplo:

```text
Dashboard da API

├── Requisições por segundo
├── Erros HTTP
├── Tempo de resposta
├── Memória JVM
└── Uso de CPU
```

---

# Principais visualizações

O Grafana permite criar:

## Gráficos

Exemplo:

```text
Quantidade de requisições ao longo do tempo
```

---

## Tabelas

Exemplo:

```text
Endpoints mais utilizados
```

---

## Indicadores

Exemplo:

```text
Status da aplicação

UP
```

---

## Alertas visuais

Exemplo:

```text
CPU acima do limite

↓

Indicador de problema
```

---

# Consultando métricas

O Grafana utiliza consultas na fonte de dados.

Com Prometheus:

```text
PromQL
```

Exemplo:

```text
rate(http_requests_total[5m])
```

Resultado:

```text
Requisições por segundo
```

---

# Monitoramento de APIs Spring Boot

Um dashboard comum acompanha:

```text
HTTP Requests

↓

Quantidade de chamadas


Response Time

↓

Tempo de resposta


Errors

↓

Falhas


JVM

↓

Memória e Threads
```

---

# Alertas no Grafana

O Grafana permite criar alertas baseados em métricas.

Exemplo:

```text
Métrica:

Uso de memória > 90%

↓

Regra criada

↓

Alerta enviado
```

Possíveis notificações:

- Email.
- Slack.
- Outros sistemas.

---

# Grafana em ambientes reais

É muito utilizado em:

- Aplicações em produção.
- Microsserviços.
- Kubernetes.
- Cloud.

Fluxo:

```text
Aplicações

↓

Métricas

↓

Monitoramento

↓

Equipe identifica problemas
```

---

# Quando utilizar?

Utilize Grafana quando:

- Precisa visualizar métricas.
- Precisa criar dashboards.
- Precisa acompanhar sistemas em produção.
- Precisa facilitar análise de problemas.

---

# Erros comuns

- Criar dashboards sem objetivo.
- Mostrar métricas demais.
- Ignorar alertas.
- Não definir indicadores importantes.

---

# Boas práticas

- Criar dashboards focados em informações importantes.
- Monitorar métricas críticas.
- Criar alertas úteis.
- Organizar dashboards por serviço.
- Evitar excesso de informações.

---

# Cola rápida

### Grafana

Ferramenta de visualização de métricas.

---

### Responsabilidade

```text
Dados

↓

Dashboards

↓

Análise visual
```

---

### Junto com Prometheus

```text
Prometheus

↓

Coleta métricas


Grafana

↓

Exibe gráficos
```

---

# Resumo

Grafana transforma dados de monitoramento em informações visuais para facilitar a análise de sistemas.

Fluxo:

```text
Aplicação

↓

Métricas

↓

Prometheus

↓

Grafana

↓

Dashboards e alertas
```

Ele é uma ferramenta essencial para acompanhar a saúde e o desempenho de aplicações em produção.