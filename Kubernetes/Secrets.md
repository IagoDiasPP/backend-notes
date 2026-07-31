# Secrets

**Objetivo:** Entender como funcionam os Secrets no Kubernetes e como eles protegem informações sensíveis das aplicações.

---

# O que é Secret?

Secret é um recurso do Kubernetes utilizado para armazenar dados sensíveis.

Exemplos:

```text
Senhas

Tokens

Chaves de API

Credenciais
```

---

# Por que utilizar?

Informações sensíveis não devem ficar dentro do código.

Errado:

```properties
DATABASE_PASSWORD=123456
```

Correto:

```text
Aplicação

↓

Secret

↓

Senha
```

---

# Como funciona?

O Secret armazena os valores e pode disponibilizá-los para os Pods.

Fluxo:

```text
Secret

↓

Pod

↓

Container

↓

Aplicação
```

---

# Exemplo com Spring Boot

Aplicação:

```yaml
spring:
  datasource:
    password: ${DATABASE_PASSWORD}
```

Kubernetes fornece:

```text
DATABASE_PASSWORD

↓

Secret
```

---

# Tipos de uso

## Variáveis de ambiente

Exemplo:

```text
DATABASE_USER

DATABASE_PASSWORD
```

---

## Arquivos montados

O Secret pode ser disponibilizado como arquivo dentro do container.

---

# Secret x ConfigMap

## ConfigMap

Informações de configuração:

```text
URL

Porta

Nome do ambiente
```

---

## Secret

Informações sensíveis:

```text
Senha

Token

Chave
```

---

# Segurança

Apesar do nome, Secret não significa criptografia completa.

Boas práticas:

- Restringir acesso.
- Utilizar permissões adequadas.
- Não expor Secrets publicamente.
- Usar soluções de gerenciamento de segredo quando necessário.

---

# Quando utilizar?

Utilize Secrets para:

- Senhas de banco.
- Tokens JWT.
- Chaves externas.
- Certificados.

---

# Erros comuns

- Colocar informações sensíveis no código.
- Compartilhar arquivos com Secrets.
- Dar acesso excessivo aos usuários.
- Usar Secret sem controle de permissões.

---

# Boas práticas

- Usar IAM e controle de acesso.
- Separar Secrets por ambiente.
- Alterar credenciais periodicamente.
- Evitar armazenar valores sensíveis em repositórios.

---

# Cola rápida

### Secret

Armazena informações sensíveis no Kubernetes.

---

### Exemplos

```text
Senha

Token

API Key

Certificado
```

---

### Fluxo

```text
Secret

↓

Pod

↓

Aplicação
```

---

# Resumo

Secrets permitem armazenar dados sensíveis fora do código da aplicação, aumentando a segurança e facilitando a configuração dos ambientes.

Fluxo:

```text
Credencial

↓

Secret

↓

Container

↓

Aplicação
```
```