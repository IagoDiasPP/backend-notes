# AWS

**Objetivo:** Entender o que é a AWS e os principais conceitos de computação em nuvem.

---

# O que é AWS?

AWS (Amazon Web Services) é uma plataforma de computação em nuvem que oferece serviços de infraestrutura pela internet.

Em vez de manter servidores físicos, empresas utilizam recursos disponibilizados pela AWS.

Exemplo:

```text
Servidor físico

↓

Servidor na nuvem
```

---

# Computação em nuvem

Cloud permite utilizar recursos sob demanda.

Exemplos:

```text
Servidores

Banco de dados

Armazenamento

Monitoramento
```

O pagamento normalmente é baseado no uso.

---

# Principais modelos

## IaaS

Infrastructure as a Service.

Oferece infraestrutura básica:

```text
Máquinas virtuais

Rede

Armazenamento
```

Exemplo:

```text
EC2
```

---

## PaaS

Platform as a Service.

Oferece uma plataforma pronta para executar aplicações.

Exemplo:

```text
Ambiente gerenciado

Deploy automático
```

---

## SaaS

Software as a Service.

Aplicações prontas utilizadas pelo usuário.

Exemplo:

```text
Email

Sistemas online
```

---

# Principais serviços AWS

Alguns serviços muito utilizados:

```text
EC2

RDS

S3

IAM

ECS

CloudWatch
```

---

# Região e Zona de Disponibilidade

A AWS possui várias regiões espalhadas pelo mundo.

Exemplo:

```text
Região Brasil

↓

São Paulo
```

Cada região possui zonas de disponibilidade.

Objetivo:

```text
Alta disponibilidade

↓

Menor risco de falha
```

---

# AWS e aplicações Spring Boot

Um fluxo comum:

```text
Usuário

↓

Aplicação Spring Boot

↓

AWS

↓

Banco de dados
```

Exemplo:

```text
Spring Boot

↓

EC2

↓

RDS MySQL
```

---

# Vantagens da AWS

- Escalabilidade.
- Alta disponibilidade.
- Diversos serviços prontos.
- Redução de infraestrutura própria.
- Segurança integrada.

---

# Quando utilizar?

Utilize AWS quando:

- Precisa hospedar aplicações.
- Precisa escalar sistemas.
- Quer utilizar serviços gerenciados.
- Precisa de alta disponibilidade.

---

# Erros comuns

- Expor recursos sem segurança.
- Criar serviços sem controlar custos.
- Não configurar permissões corretamente.
- Ignorar monitoramento.

---

# Boas práticas

- Utilizar IAM com menor privilégio.
- Monitorar custos.
- Criar backups.
- Separar ambientes.
- Utilizar regiões adequadas.

---

# Cola rápida

### AWS

Plataforma de serviços de computação em nuvem.

---

### Serviços importantes

```text
EC2 → Servidores

RDS → Banco de dados

S3 → Armazenamento

IAM → Permissões

ECS → Containers

CloudWatch → Monitoramento
```

---

# Resumo

AWS permite criar e gerenciar aplicações utilizando infraestrutura em nuvem.

Fluxo:

```text
Aplicação

↓

Serviços AWS

↓

Infraestrutura escalável
```

É uma das principais plataformas utilizadas para hospedar aplicações modernas.
```