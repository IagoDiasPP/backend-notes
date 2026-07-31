# OWASP Top 10

**Objetivo:** Entender as principais vulnerabilidades de segurança em aplicações web e como evitá-las.

---

# O que é OWASP?

OWASP (Open Worldwide Application Security Project) é uma organização que fornece estudos e boas práticas de segurança para aplicações.

O OWASP Top 10 lista as vulnerabilidades mais comuns em aplicações web.

---

# 1. Broken Access Control

Falhas no controle de acesso.

Exemplo:

```text
Usuário comum

↓

Acessa recurso de administrador
```

Prevenção:

- Validar permissões no backend.
- Usar roles e authorities.
- Não confiar apenas no frontend.

---

# 2. Cryptographic Failures

Falhas relacionadas à proteção de dados.

Exemplos:

```text
Senha sem hash

Dados sensíveis expostos
```

Prevenção:

- Usar HTTPS.
- Utilizar BCrypt para senhas.
- Criptografar dados sensíveis.

---

# 3. Injection

Quando dados enviados pelo usuário são interpretados como comandos.

Exemplo:

```text
SQL Injection
```

Prevenção:

- Usar consultas parametrizadas.
- Utilizar JPA/Hibernate corretamente.
- Validar entradas.

---

# 4. Insecure Design

Problemas causados por falta de segurança no projeto.

Exemplo:

```text
Sistema criado sem regras de autorização
```

Prevenção:

- Pensar em segurança desde o início.
- Criar regras de acesso.
- Fazer análise de riscos.

---

# 5. Security Misconfiguration

Configurações inseguras.

Exemplos:

```text
Senha padrão

Debug ativo em produção

Portas abertas
```

Prevenção:

- Revisar configurações.
- Remover informações sensíveis.
- Separar ambientes.

---

# 6. Vulnerable Components

Uso de bibliotecas ou dependências vulneráveis.

Exemplo:

```text
Dependência antiga

↓

Falha conhecida
```

Prevenção:

- Atualizar dependências.
- Monitorar vulnerabilidades.

---

# 7. Identification and Authentication Failures

Falhas relacionadas à autenticação.

Exemplos:

```text
Senha fraca

Token sem expiração

Login inseguro
```

Prevenção:

- Usar MFA quando possível.
- Controlar sessões.
- Utilizar tokens seguros.

---

# 8. Software and Data Integrity Failures

Problemas na confiança do código ou dados.

Exemplo:

```text
Biblioteca comprometida
```

Prevenção:

- Verificar dependências.
- Proteger pipelines.
- Controlar versões.

---

# 9. Security Logging and Monitoring Failures

Falta de registros e monitoramento.

Problema:

```text
Ataque acontece

↓

Sem rastreamento
```

Prevenção:

- Criar logs.
- Monitorar eventos.
- Criar alertas.

---

# 10. Server-Side Request Forgery (SSRF)

Quando o servidor faz requisições para locais não autorizados.

Exemplo:

```text
Usuário envia URL maliciosa

↓

Servidor acessa recurso interno
```

Prevenção:

- Validar URLs.
- Restringir destinos.
- Controlar chamadas externas.

---

# OWASP em APIs Spring Boot

Boas práticas comuns:

```text
Spring Security

JWT

Validação DTO

BCrypt

HTTPS

Logs
```

---

# Erros comuns

- Confiar no frontend.
- Expor dados sensíveis.
- Não validar entradas.
- Ignorar atualizações.

---

# Cola rápida

### OWASP Top 10

Principais riscos de segurança em aplicações web.

---

### Mais comuns no dia a dia:

```text
Access Control

Injection

Authentication

Misconfiguration

Componentes vulneráveis
```

---

# Resumo

OWASP Top 10 ajuda desenvolvedores a identificar e prevenir falhas de segurança.

Fluxo seguro:

```text
Entrada do usuário

↓

Validação

↓

Autorização

↓

Processamento seguro

↓

Monitoramento
```

Segurança deve fazer parte do desenvolvimento desde o início.
```