# CloudWatch

**Objetivo:** Entender o que é o Amazon CloudWatch e como ele permite monitorar aplicações e recursos da AWS.

---

# O que é CloudWatch?

CloudWatch é o serviço da AWS responsável por monitoramento, métricas e logs.

Ele permite acompanhar o funcionamento da infraestrutura e das aplicações.

Exemplo:

```text
Servidor

↓

Métricas

↓

CloudWatch

↓

Alertas
```

---

# O que o CloudWatch monitora?

Ele acompanha informações como:

```text
CPU

Memória

Uso de rede

Logs

Erros

Disponibilidade
```

---

# Métricas

Métricas são valores coletados ao longo do tempo.

Exemplos:

```text
CPU em 80%

1000 requisições

500MB de memória usada
```

Esses dados ajudam a identificar problemas.

---

# Logs

CloudWatch Logs armazena registros da aplicação.

Exemplo:

```text
Erro ao conectar no banco

Usuário autenticado

Falha na requisição
```

Fluxo:

```text
Aplicação

↓

Logs

↓

CloudWatch
```

---

# Alarmes

O CloudWatch permite criar regras para detectar problemas.

Exemplo:

```text
CPU > 90%

durante 5 minutos

↓

Gerar alerta
```

---

# CloudWatch em aplicações Spring Boot

Um cenário comum:

```text
Spring Boot

↓

EC2/ECS

↓

CloudWatch

↓

Logs e métricas
```

Permite acompanhar a aplicação em produção.

---

# Relação com Observabilidade

O CloudWatch faz parte do monitoramento da aplicação.

Ele trabalha com:

```text
Logs

Métricas

Alertas
```

---

# Quando utilizar?

Utilize CloudWatch quando:

- Possui aplicações na AWS.
- Precisa monitorar servidores.
- Precisa acompanhar erros.
- Precisa criar alertas.

---

# Erros comuns

- Não configurar alertas.
- Ignorar logs de produção.
- Monitorar apenas servidor e não aplicação.
- Armazenar logs sem controle de custo.

---

# Boas práticas

- Criar alertas importantes.
- Monitorar recursos críticos.
- Centralizar logs.
- Definir tempo de retenção.
- Acompanhar métricas da aplicação.

---

# Cola rápida

### CloudWatch

Serviço de monitoramento da AWS.

---

### Responsabilidades

```text
Logs

Métricas

Alertas
```

---

# Resumo

CloudWatch permite acompanhar a saúde das aplicações e recursos da AWS.

Fluxo:

```text
Aplicação

↓

Métricas e Logs

↓

CloudWatch

↓

Monitoramento e alertas
```

É uma ferramenta essencial para operar aplicações em produção na nuvem.
```