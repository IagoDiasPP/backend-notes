# Pods

**Objetivo:** Entender o que são Pods no Kubernetes e qual seu papel na execução de aplicações em containers.

---

# O que é um Pod?

Pod é a menor unidade de execução do Kubernetes.

Ele representa um ou mais containers que são executados juntos.

Exemplo:

```text
Pod

├── Container da aplicação

└── Container auxiliar
```

Na maioria dos casos, um Pod possui apenas um container principal.

---

# Por que existe o Pod?

O Kubernetes não gerencia containers diretamente.

Ele gerencia Pods.

Fluxo:

```text
Aplicação

↓

Container Docker

↓

Pod

↓

Kubernetes
```

---

# Container dentro do Pod

Os containers dentro de um Pod compartilham:

- Rede.
- Endereço IP.
- Armazenamento compartilhado.

Exemplo:

```text
Container API

+

Container de Logs

↓

Mesmo Pod
```

---

# Comunicação entre Pods

Cada Pod possui um endereço de rede.

Exemplo:

```text
Pod A

↓

Rede Kubernetes

↓

Pod B
```

O Kubernetes gerencia essa comunicação.

---

# Ciclo de vida do Pod

Um Pod pode passar por estados:

```text
Pending

↓

Running

↓

Succeeded / Failed
```

---

# Exemplo com Spring Boot

Uma aplicação pode ser executada em um Pod:

```text
Pod

↓

Container

↓

Spring Boot API
```

O Kubernetes fica responsável por manter o Pod funcionando.

---

# Escalabilidade

Normalmente não criamos vários Pods manualmente.

Usamos recursos como:

```text
Deployment

↓

Cria e gerencia Pods
```

Exemplo:

```text
1 Pod

↓

5 Pods
```

---

# Quando utilizar?

Pods são utilizados sempre que uma aplicação é executada no Kubernetes.

Exemplos:

- APIs.
- Microsserviços.
- Workers.
- Aplicações web.

---

# Erros comuns

- Criar Pods manualmente em produção.
- Colocar muitos containers sem necessidade no mesmo Pod.
- Não configurar recursos de CPU e memória.

---

# Boas práticas

- Usar Deployments para gerenciar Pods.
- Manter um container principal por Pod.
- Definir limites de recursos.
- Monitorar estado dos Pods.

---

# Cola rápida

### Pod

Menor unidade de execução do Kubernetes.

---

### Estrutura

```text
Kubernetes

↓

Pod

↓

Container
```

---

# Resumo

Pods são unidades que agrupam containers dentro do Kubernetes.

Fluxo:

```text
Imagem Docker

↓

Container

↓

Pod

↓

Kubernetes gerencia
```

Eles são a base para executar aplicações em ambientes Kubernetes.
```