# Actuator

**Objetivo:** Entender como funciona o Spring Boot Actuator e como ele permite monitorar e gerenciar aplicações Spring Boot.

---

# O que é Spring Boot Actuator?

Spring Boot Actuator é uma ferramenta que adiciona endpoints de monitoramento para uma aplicação.

Ele permite visualizar informações como:

- Saúde da aplicação.
- Métricas.
- Informações do sistema.
- Estado dos componentes.

---

# Por que utilizar?

Em uma aplicação em produção, precisamos saber:

```text
A aplicação está funcionando?

O banco está conectado?

Existem erros?

Qual o consumo de recursos?
```

O Actuator fornece essas informações.

---

# Dependência

Para utilizar o Actuator:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>
        spring-boot-starter-actuator
    </artifactId>
</dependency>
```

---

# Endpoints principais

O Actuator disponibiliza endpoints através de:

```text
/actuator
```

Exemplo:

```text
http://localhost:8080/actuator
```

---

# Health

Endpoint:

```text
/actuator/health
```

Mostra o estado da aplicação.

Exemplo:

```json
{
    "status": "UP"
}
```

Significa:

```text
Aplicação funcionando
```

---

# Verificação de componentes

O Health pode verificar componentes como:

```text
Banco de dados

Redis

Serviços externos
```

Exemplo:

```text
Aplicação

↓

Banco conectado?

↓

Retorna status
```

---

# Metrics

Endpoint:

```text
/actuator/metrics
```

Exibe métricas disponíveis.

Exemplos:

```text
Uso de memória

Quantidade de requisições

Threads

CPU
```

---

# Info

Endpoint:

```text
/actuator/info
```

Exibe informações da aplicação.

Exemplo:

```json
{
 "app": {
    "name": "api"
 }
}
```

---

# Expondo endpoints

Por padrão, nem todos os endpoints ficam disponíveis.

Configuração:

```properties
management.endpoints.web.exposure.include=*
```

Isso libera todos.

---

# Liberando apenas alguns

Mais recomendado:

```properties
management.endpoints.web.exposure.include=
health,metrics,info
```

Assim somente os necessários ficam expostos.

---

# Actuator e Segurança

Os endpoints do Actuator podem revelar informações importantes.

Exemplo:

```text
/actuator/metrics

↓

Dados internos da aplicação
```

Por isso, em produção:

- Proteger endpoints.
- Expor somente o necessário.
- Usar autenticação quando necessário.

---

# Actuator e Prometheus

O Actuator pode expor métricas para o Prometheus.

Fluxo:

```text
Spring Boot

↓

Actuator

↓

Prometheus

↓

Grafana
```

Endpoint:

```text
/actuator/prometheus
```

---

# Métricas personalizadas

Também podemos criar métricas próprias.

Exemplo:

```text
Quantidade de pedidos criados

Quantidade de pagamentos aprovados
```

Essas métricas podem ser coletadas pelo Actuator.

---

# Health Check em ambientes reais

Muito utilizado por:

- Docker.
- Kubernetes.
- Load Balancers.
- Cloud providers.

Exemplo:

```text
Servidor verifica aplicação

↓

Aplicação responde UP

↓

Recebe tráfego
```

---

# Quando utilizar?

Utilize Actuator quando:

- A aplicação está em produção.
- Precisa monitorar serviços.
- Utiliza Docker/Kubernetes.
- Precisa integrar ferramentas de observabilidade.

---

# Erros comuns

- Expor todos os endpoints em produção.
- Não proteger informações sensíveis.
- Usar Actuator apenas em desenvolvimento.
- Ignorar Health Check.

---

# Boas práticas

- Expor somente endpoints necessários.
- Proteger informações internas.
- Integrar com Prometheus.
- Utilizar Health Check.
- Criar métricas importantes para o negócio.

---

# Cola rápida

### Actuator

Ferramenta de monitoramento do Spring Boot.

---

### Principais endpoints

```text
/health

/metrics

/info

/prometheus
```

---

### Fluxo

```text
Aplicação

↓

Actuator

↓

Monitoramento

↓

Alertas e dashboards
```

---

# Resumo

Spring Boot Actuator adiciona recursos de monitoramento para aplicações Spring.

Ele permite acompanhar a saúde, métricas e informações internas do sistema.

Fluxo:

```text
Spring Boot

↓

Actuator

↓

Prometheus/Grafana

↓

Observabilidade
```

É uma ferramenta essencial para preparar aplicações para ambientes de produção.