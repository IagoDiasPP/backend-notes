# EC2

**Objetivo:** Entender o que é o Amazon EC2 e como ele permite criar servidores virtuais na nuvem.

---

# O que é EC2?

EC2 (Elastic Compute Cloud) é o serviço da AWS responsável por criar máquinas virtuais.

Ele permite executar aplicações sem precisar possuir um servidor físico.

Exemplo:

```text
Servidor físico

↓

Instância EC2
```

---

# Instância EC2

Uma instância é uma máquina virtual criada dentro da AWS.

Ela possui:

```text
Sistema operacional

CPU

Memória

Armazenamento

Rede
```

Exemplo:

```text
Ubuntu

2 CPUs

4GB RAM
```

---

# Como funciona?

Fluxo:

```text
Escolhe uma imagem

↓

Cria instância

↓

Configura recursos

↓

Executa aplicação
```

---

# AMI

AMI (Amazon Machine Image) é uma imagem utilizada para criar uma instância.

Ela contém:

```text
Sistema operacional

Configurações

Softwares instalados
```

Exemplos:

```text
Ubuntu

Amazon Linux

Windows Server
```

---

# EC2 para aplicações Spring Boot

Um fluxo comum:

```text
Usuário

↓

Internet

↓

EC2

↓

Spring Boot

↓

Banco de dados
```

A aplicação roda dentro da máquina virtual.

---

# Tipos de instância

A AWS possui diferentes configurações.

Exemplo:

```text
Mais CPU

↓

Processamento


Mais memória

↓

Aplicações pesadas
```

A escolha depende da necessidade da aplicação.

---

# Segurança

O acesso à EC2 é controlado por:

## Security Groups

Funcionam como firewall.

Exemplo:

```text
Liberar porta 8080

Liberar SSH 22
```

---

## Chave SSH

Utilizada para acessar a máquina.

Fluxo:

```text
Desenvolvedor

↓

SSH

↓

EC2
```

---

# Escalabilidade

A EC2 permite aumentar ou diminuir recursos.

Exemplo:

```text
Servidor pequeno

↓

Servidor maior
```

Também pode criar várias instâncias.

---

# EC2 x Servidor físico

Servidor físico:

```text
Compra hardware

↓

Mantém infraestrutura
```

EC2:

```text
Cria máquina virtual

↓

Paga pelo uso
```

---

# Quando utilizar?

Utilize EC2 quando:

- Precisa de controle sobre o servidor.
- Precisa hospedar aplicações personalizadas.
- Precisa configurar ambiente próprio.

---

# Erros comuns

- Deixar portas abertas sem necessidade.
- Não proteger acesso SSH.
- Não monitorar recursos.
- Não criar backups.

---

# Boas práticas

- Usar Security Groups corretamente.
- Manter sistema atualizado.
- Utilizar chaves seguras.
- Monitorar CPU e memória.
- Automatizar deploy.

---

# Cola rápida

### EC2

Servidor virtual na AWS.

---

### Componentes

```text
AMI

↓

Instância

↓

Aplicação
```

---

### Segurança

```text
Security Group

+

SSH Key
```

---

# Resumo

EC2 permite criar servidores virtuais na nuvem para executar aplicações.

Fluxo:

```text
Criar instância

↓

Configurar servidor

↓

Executar aplicação
```

É um dos principais serviços da AWS para hospedagem de sistemas.
```