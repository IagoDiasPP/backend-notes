# Helm

**Objetivo:** Entender o que é o Helm e como ele facilita o gerenciamento e instalação de aplicações no Kubernetes.

---

# O que é Helm?

Helm é um gerenciador de pacotes para Kubernetes.

Ele permite criar, instalar e atualizar aplicações utilizando templates de configuração.

Exemplo:

```text
Aplicação Kubernetes

↓

Helm Chart

↓

Recursos criados
```

---

# Problema sem Helm

Sem Helm, uma aplicação pode precisar de vários arquivos:

```text
deployment.yaml

service.yaml

configmap.yaml

secret.yaml
```

Gerenciar muitos arquivos pode se tornar difícil.

---

# Com Helm

Essas configurações ficam agrupadas em um Chart.

Fluxo:

```text
Helm Chart

↓

Helm instala

↓

Kubernetes cria recursos
```

---

# O que é um Chart?

Chart é um pacote contendo os arquivos necessários para instalar uma aplicação.

Estrutura:

```text
meu-app

├── Chart.yaml

├── values.yaml

└── templates/
```

---

# values.yaml

Arquivo onde ficam valores configuráveis.

Exemplo:

```yaml
replicaCount: 3

image:
  name: minha-api
```

Permite mudar configurações sem alterar os templates.

---

# Templates

São arquivos Kubernetes com valores dinâmicos.

Exemplo:

```text
Deployment

Service

ConfigMap
```

O Helm substitui os valores automaticamente.

---

# Helm em aplicações Spring Boot

Fluxo comum:

```text
Código Java

↓

Docker Image

↓

Helm Chart

↓

Kubernetes

↓

Aplicação rodando
```

---

# Vantagens

## Padronização

Facilita instalar aplicações sempre da mesma forma.

---

## Reutilização

O mesmo Chart pode ser usado em ambientes diferentes.

Exemplo:

```text
Dev

↓

Produção
```

---

## Versionamento

Permite controlar versões dos deployments.

---

# Quando utilizar?

Utilize Helm quando:

- Possui muitos recursos Kubernetes.
- Precisa padronizar deploys.
- Possui múltiplos ambientes.
- Quer facilitar atualizações.

---

# Erros comuns

- Criar Charts muito complexos.
- Colocar todos os valores fixos.
- Não versionar Charts.
- Misturar configurações sensíveis no values.yaml.

---

# Boas práticas

- Usar Secrets para dados sensíveis.
- Manter Charts organizados.
- Versionar alterações.
- Separar valores por ambiente.

---

# Cola rápida

### Helm

Gerenciador de pacotes do Kubernetes.

---

### Componentes

```text
Chart

↓

Templates

↓

Values

↓

Recursos Kubernetes
```

---

# Resumo

Helm simplifica o gerenciamento de aplicações Kubernetes através de pacotes chamados Charts.

Fluxo:

```text
Chart

↓

Helm

↓

Kubernetes

↓

Aplicação executando
```

É muito utilizado para automatizar deploys em ambientes Kubernetes.
```