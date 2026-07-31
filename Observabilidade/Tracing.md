# Tracing

**Objetivo:** Entender como funciona o tracing distribuído e como ele ajuda a acompanhar o caminho de uma requisição dentro de uma aplicação.

---

# O que é Tracing?

Tracing é uma técnica de observabilidade utilizada para acompanhar uma requisição durante toda sua execução.

Ele mostra:

- Por onde a requisição passou.
- Quanto tempo cada etapa levou.
- Onde ocorreu um problema.

---

# Logs x Métricas x Tracing

Cada recurso possui uma responsabilidade diferente.

| Logs | Métricas | Tracing |
|-|-|-|
| Mostram eventos | Mostram números | Mostram o caminho da requisição |
| Investigam erros | Monitoram comportamento | Encontram gargalos |

Exemplo:

```text
Usuário fez uma compra
```

Log:

```text
Pedido criado
```

Métrica:

```text
500 pedidos por minuto
```

Tracing:

```text
API

↓

Serviço de pedido

↓

Pagamento

↓

Banco
```

---

# Trace

Um Trace representa toda a execução de uma requisição.

Exemplo:

```text
Request

↓

Trace completo
```

Ele possui várias etapas.

---

# Span

Span representa uma parte específica da execução.

Exemplo:

```text
Trace:

Criar pedido


Spans:

├── Validar usuário
├── Salvar pedido
├── Processar pagamento
└── Enviar email
```

Cada span possui:

- Nome.
- Tempo de execução.
- Informações da operação.

---

# Tracing distribuído

Em arquiteturas com vários serviços, uma requisição pode passar por diferentes aplicações.

Exemplo:

```text
Cliente

↓

API Gateway

↓

Serviço Usuário

↓

Serviço Pedido

↓

Serviço Pagamento
```

O tracing acompanha toda essa jornada.

---

# Problema que resolve

Sem tracing:

```text
Sistema lento

↓

Qual serviço está causando?

```

Com tracing:

```text
Request analisada

↓

Serviço de pagamento demorou 3 segundos
```

---

# OpenTelemetry

OpenTelemetry é um padrão utilizado para coletar dados de observabilidade.

Ele suporta:

- Traces.
- Métricas.
- Logs.

Fluxo:

```text
Aplicação

↓

OpenTelemetry

↓

Ferramenta de observabilidade
```

---

# Ferramentas de Tracing

Algumas ferramentas utilizadas:

```text
Jaeger

Zipkin

Grafana Tempo
```

Elas permitem visualizar traces.

---

# Tracing em aplicações Spring Boot

Em aplicações Spring Boot, normalmente utilizamos:

```text
Micrometer Tracing

+

OpenTelemetry
```

O tracing pode acompanhar:

- Chamadas HTTP.
- Consultas ao banco.
- Comunicação entre serviços.

---

# Exemplo de Trace

Uma requisição:

```text
POST /pedido
```

Trace:

```text
POST /pedido

200ms

↓

Validar cliente

20ms

↓

Salvar pedido

80ms

↓

Pagamento

100ms
```

É possível identificar onde está o atraso.

---

# Quando utilizar?

Utilize tracing quando:

- Existem microsserviços.
- Existem muitas integrações.
- A aplicação possui problemas difíceis de diagnosticar.
- É necessário analisar tempo de resposta.

---

# Erros comuns

- Utilizar apenas logs em sistemas distribuídos.
- Não propagar o identificador da requisição.
- Criar muitos spans desnecessários.
- Monitorar sem objetivo.

---

# Boas práticas

- Utilizar padrões como OpenTelemetry.
- Manter nomes de spans claros.
- Combinar tracing com logs e métricas.
- Monitorar operações críticas.
- Evitar informações sensíveis nos traces.

---

# Cola rápida

### Tracing

Acompanha o caminho de uma requisição.

---

### Trace

Representa a requisição completa.

---

### Span

Representa uma etapa da requisição.

---

### Observabilidade completa

```text
Logs

↓

Eventos


Métricas

↓

Números


Tracing

↓

Caminho da execução
```

---

# Resumo

Tracing permite entender o caminho completo de uma requisição dentro de uma aplicação.

Fluxo:

```text
Request

↓

Trace

↓

Spans

↓

Análise de desempenho
```

Em sistemas modernos, principalmente microsserviços, tracing é essencial para encontrar gargalos e entender problemas de comunicação entre serviços.