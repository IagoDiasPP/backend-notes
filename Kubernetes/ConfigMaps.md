# ConfigMaps

**Objetivo:** Entender como funcionam os ConfigMaps no Kubernetes e como eles armazenam configurações externas das aplicações.

---

# O que é ConfigMap?

ConfigMap é um recurso do Kubernetes utilizado para armazenar configurações que não são sensíveis.

Ele permite separar configuração do código da aplicação.

Exemplo:

```text
Aplicação

↓

ConfigMap

↓

Configurações
```

---

# Por que utilizar?

Sem ConfigMap:

```text
Código

+

Configuração fixa
```

Problema:

Alterar uma configuração exige alterar a aplicação.

---

Com ConfigMap:

```text
Aplicação

↓

Lê configuração externa
```

A configuração pode ser alterada sem modificar o código.

---

# Exemplos de informações armazenadas

ConfigMap pode guardar:

```text
URL de serviços

Nome da aplicação

Ambiente

Portas

Configurações gerais
```

Exemplo:

```properties
SERVER_PORT=8080

DATABASE_HOST=mysql
```

---

# ConfigMap em aplicações Spring Boot

Fluxo:

```text
ConfigMap

↓

Variáveis de ambiente

↓

Spring Boot

↓

Application.yml
```

Exemplo:

```yaml
spring:
  datasource:
    url: ${DATABASE_URL}
```

O valor vem do Kubernetes.

---

# ConfigMap x Secret

A diferença principal:

## ConfigMap

Dados comuns:

```text
URLs

Configurações
```

---

## Secret

Dados sensíveis:

```text
Senhas

Tokens

Chaves
```

---

# Quando utilizar?

Utilize ConfigMap quando:

- Precisa separar código e configuração.
- Possui diferentes ambientes.
- Precisa alterar configurações facilmente.

Exemplo:

```text
Desenvolvimento

↓

Produção
```

---

# Erros comuns

- Colocar senhas dentro do ConfigMap.
- Alterar configuração sem atualizar Pods.
- Criar muitos ConfigMaps pequenos sem organização.

---

# Boas práticas

- Separar configurações por ambiente.
- Usar Secret para informações sensíveis.
- Versionar arquivos de configuração.
- Manter nomes organizados.

---

# Cola rápida

### ConfigMap

Armazena configurações externas no Kubernetes.

---

### Fluxo

```text
ConfigMap

↓

Container

↓

Aplicação
```

---

### Não guardar:

```text
Senha

Token

Chave secreta
```

Use:

```text
Secret
```

---

# Resumo

ConfigMaps permitem configurar aplicações Kubernetes sem alterar o código, mantendo as configurações separadas da aplicação.

Fluxo:

```text
Configuração

↓

ConfigMap

↓

Pod

↓

Aplicação
```
```