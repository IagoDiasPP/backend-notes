# IAM

**Objetivo:** Entender o que é o AWS IAM e como ele controla usuários, permissões e acesso aos recursos da AWS.

---

# O que é IAM?

IAM (Identity and Access Management) é o serviço da AWS responsável pelo gerenciamento de identidades e permissões.

Ele controla:

```text
Quem pode acessar?

O que pode acessar?

Quais ações pode executar?
```

---

# Principais conceitos

O IAM possui quatro elementos principais:

```text
Users

Groups

Roles

Policies
```

---

# Users

Representam usuários que acessam a AWS.

Exemplo:

```text
Desenvolvedor

Administrador

Equipe de suporte
```

---

# Groups

Agrupam usuários com permissões semelhantes.

Exemplo:

```text
Grupo Developers

↓

Permissão para EC2 e S3
```

---

# Roles

Roles são permissões temporárias assumidas por serviços ou usuários.

Exemplo:

```text
EC2

↓

Assume uma Role

↓

Acessa S3
```

Muito utilizado para evitar colocar senhas ou chaves dentro da aplicação.

---

# Policies

Policies definem permissões.

Exemplo:

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject"
}
```

Significa:

```text
Permitir leitura de arquivos no S3
```

---

# Princípio do menor privilégio

Uma regra importante de segurança:

```text
Dar somente as permissões necessárias.
```

Exemplo:

Errado:

```text
Aplicação possui acesso total à AWS
```

Correto:

```text
Aplicação acessa apenas o S3 necessário
```

---

# IAM em aplicações Spring Boot

Exemplo:

```text
Aplicação na EC2

↓

IAM Role

↓

Permissão para acessar S3
```

A aplicação não precisa guardar:

```text
Access Key

Secret Key
```

---

# Autenticação x Autorização

IAM trabalha principalmente com autorização.

## Autenticação

```text
Quem é você?
```

---

## Autorização

```text
O que você pode fazer?
```

---

# Segurança

Boas práticas:

- Não usar usuário root no dia a dia.
- Ativar MFA.
- Evitar chaves permanentes.
- Usar Roles quando possível.

---

# Quando utilizar?

Utilize IAM sempre que:

- Criar usuários AWS.
- Controlar acesso a serviços.
- Permitir que aplicações acessem recursos.
- Gerenciar segurança na nuvem.

---

# Erros comuns

- Usar permissões de administrador para tudo.
- Compartilhar Access Keys.
- Não utilizar MFA.
- Colocar credenciais no código.

---

# Boas práticas

- Aplicar menor privilégio.
- Utilizar Roles para serviços.
- Revisar permissões.
- Remover acessos desnecessários.

---

# Cola rápida

### IAM

Gerenciamento de identidade e permissões na AWS.

---

### Componentes

```text
Users

Groups

Roles

Policies
```

---

### Regra principal

```text
Menor privilégio possível.
```

---

# Resumo

IAM controla quem acessa os recursos da AWS e quais ações cada identidade pode executar.

Fluxo:

```text
Usuário/Serviço

↓

IAM

↓

Permissões

↓

Recurso AWS
```

É um dos principais serviços para segurança em ambientes cloud.
```