# RDS

**Objetivo:** Entender o que é o Amazon RDS e como ele facilita o uso de bancos de dados gerenciados na nuvem.

---

# O que é RDS?

RDS (Relational Database Service) é o serviço da AWS para criação e gerenciamento de bancos de dados relacionais.

Ele remove a necessidade de configurar manualmente o servidor do banco.

Exemplo:

```text
Servidor próprio

↓

Banco gerenciado pela AWS
```

---

# Bancos suportados

O RDS suporta bancos como:

```text
MySQL

PostgreSQL

MariaDB

Oracle

SQL Server
```

---

# Como funciona?

Fluxo:

```text
Aplicação

↓

RDS

↓

Banco de dados
```

A AWS fica responsável por tarefas como:

- Atualizações.
- Backups.
- Monitoramento.
- Alta disponibilidade.

---

# RDS x Banco em EC2

## Banco em EC2

```text
Você gerencia:

Servidor

Banco

Backup

Atualizações
```

---

## RDS

```text
AWS gerencia:

Infraestrutura

Backups

Manutenção
```

---

# Backup automático

O RDS permite criar backups automaticamente.

Exemplo:

```text
Banco funcionando

↓

Backup diário

↓

Possível restauração
```

---

# Alta disponibilidade

O RDS possui recursos para reduzir indisponibilidade.

Exemplo:

```text
Instância principal

↓

Replica de espera

↓

Recuperação automática
```

---

# RDS em aplicações Spring Boot

Exemplo:

```text
Spring Boot

↓

RDS MySQL

↓

Dados da aplicação
```

Configuração:

```properties
spring.datasource.url=jdbc:mysql://endpoint-rds/banco
```

---

# Segurança

O acesso é controlado por:

```text
Security Groups

Usuários do banco

Permissões
```

Boas práticas:

```text
Não deixar banco público

Usar credenciais seguras
```

---

# Quando utilizar?

Utilize RDS quando:

- Precisa de banco relacional na nuvem.
- Quer reduzir gerenciamento de infraestrutura.
- Precisa de backups automáticos.
- Precisa de alta disponibilidade.

---

# Erros comuns

- Expor banco diretamente para internet.
- Usar senhas fracas.
- Não configurar backups.
- Não controlar custos.

---

# Boas práticas

- Restringir acesso por rede.
- Criar backups.
- Monitorar desempenho.
- Usar credenciais seguras.
- Configurar alta disponibilidade quando necessário.

---

# Cola rápida

### RDS

Banco de dados relacional gerenciado pela AWS.

---

### Responsabilidade da AWS

```text
Backup

Atualização

Infraestrutura

Monitoramento
```

---

# Resumo

RDS facilita a utilização de bancos relacionais na nuvem, reduzindo a necessidade de administrar servidores manualmente.

Fluxo:

```text
Aplicação

↓

RDS

↓

Banco de dados
```

É uma solução muito utilizada para aplicações Spring Boot em produção.
```