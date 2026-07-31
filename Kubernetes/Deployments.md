# Deployments

**Objetivo:** Entender como os Deployments funcionam no Kubernetes e como eles gerenciam a criação e atualização de Pods.

---

# O que é um Deployment?

Deployment é um recurso do Kubernetes responsável por criar, atualizar e manter Pods em execução.

Ele garante que a aplicação esteja sempre no estado desejado.

Exemplo:

```text
Deployment

↓

Mantém 3 Pods rodando
```

---

# Por que utilizar Deployment?

Criar Pods manualmente não é recomendado.

Problema:

```text
Pod cai

↓

Aplicação fica indisponível
```

Com Deployment:

```text
Pod cai

↓

Kubernetes cria outro Pod
```

---

# Como funciona?

Fluxo:

```text
Deployment

↓

ReplicaSet

↓

Pods

↓

Containers
```

---

# ReplicaSet

O ReplicaSet é responsável por manter a quantidade correta de Pods.

Exemplo:

Configuração:

```text
Replicas: 3
```

Resultado:

```text
Pod 1

Pod 2

Pod 3
```

---

# Atualização de aplicação

Deployments permitem atualizar versões sem parar a aplicação.

Exemplo:

```text
Versão 1

↓

Nova imagem

↓

Versão 2
```

O Kubernetes faz uma atualização gradual.

---

# Rollback

Caso uma atualização apresente problemas:

```text
Versão 2 com erro

↓

Voltar para versão 1
```

O Deployment mantém histórico das versões.

---

# Exemplo com Spring Boot

Fluxo:

```text
Código Java

↓

Imagem Docker

↓

Deployment

↓

Pods executando API
```

---

# Escalabilidade

O Deployment permite aumentar ou diminuir Pods.

Exemplo:

```text
replicas: 2

↓

replicas: 10
```

Mais instâncias são criadas automaticamente.

---

# Quando utilizar?

Utilize Deployments para:

- APIs.
- Microsserviços.
- Aplicações web.
- Serviços que precisam ficar sempre disponíveis.

---

# Erros comuns

- Criar Pods manualmente em produção.
- Não definir número de réplicas.
- Não configurar estratégia de atualização.
- Não limitar recursos.

---

# Boas práticas

- Usar Deployment para aplicações stateless.
- Configurar réplicas adequadas.
- Utilizar imagens versionadas.
- Monitorar atualizações.
- Usar rollback quando necessário.

---

# Cola rápida

### Deployment

Gerencia Pods e mantém o estado desejado da aplicação.

---

### Fluxo

```text
Deployment

↓

ReplicaSet

↓

Pods

↓

Containers
```

---

# Resumo

Deployments automatizam o gerenciamento de Pods no Kubernetes, garantindo disponibilidade, escalabilidade e atualizações seguras.

Fluxo:

```text
Nova versão

↓

Deployment atualiza

↓

Novos Pods executam
```
```