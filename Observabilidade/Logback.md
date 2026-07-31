# Logback

**Objetivo:** Entender como funciona o Logback e como ele é utilizado como implementação de logs em aplicações Spring Boot.

---

# O que é Logback?

Logback é uma biblioteca responsável pela implementação dos logs em aplicações Java.

Enquanto o SLF4J define como a aplicação cria os logs, o Logback executa o processo de:

- Gerar logs.
- Formatar mensagens.
- Salvar arquivos.
- Controlar níveis de log.

---

# Relação entre SLF4J e Logback

O SLF4J funciona como uma interface.

O Logback é a implementação.

Fluxo:

```text
Aplicação

↓

SLF4J

↓

Logback

↓

Saída dos Logs
```

Exemplo:

```java
log.info("Usuário criado");
```

O código utiliza SLF4J, mas quem processa é o Logback.

---

# Logback no Spring Boot

O Spring Boot já possui integração com Logback por padrão.

Normalmente:

```text
Spring Boot

+

SLF4J

+

Logback
```

funcionam automaticamente.

---

# Configuração padrão

A configuração pode ser feita em:

```text
application.properties
```

Exemplo:

```properties
logging.level.root=INFO
```

Define o nível geral dos logs.

---

# Configurando pacotes específicos

Também é possível controlar logs de determinados pacotes.

Exemplo:

```properties
logging.level.com.exemplo.service=DEBUG
```

Resultado:

```text
Service

↓

Logs DEBUG habilitados
```

---

# Arquivo logback-spring.xml

Para configurações mais avançadas utilizamos:

```text
logback-spring.xml
```

Local:

```text
src/main/resources
```

Ele permite configurar:

- Formato.
- Arquivos.
- Rotação.
- Diferentes ambientes.

---

# Appenders

Appender define para onde o log será enviado.

Exemplos:

```text
Console

↓

Terminal


File

↓

Arquivo
```

---

# Console Appender

Mostra logs no terminal.

Exemplo:

```text
2026-07-30 10:00 INFO
Usuário criado
```

Muito utilizado durante desenvolvimento.

---

# File Appender

Salva logs em arquivos.

Exemplo:

```text
logs/application.log
```

Útil para:

- Produção.
- Auditoria.
- Análise de problemas.

---

# Log Levels

O Logback trabalha com níveis:

```text
TRACE

DEBUG

INFO

WARN

ERROR
```

Exemplo:

```xml
<root level="INFO">
</root>
```

Significa:

```text
INFO

WARN

ERROR

ativados
```

---

# Formato dos Logs

Um log normalmente possui:

```text
Data

↓

Nível

↓

Classe

↓

Mensagem
```

Exemplo:

```text
2026-07-30 INFO UsuarioService
Usuário criado
```

---

# Rotação de arquivos

Em produção, arquivos de log podem crescer muito.

O Logback permite criar arquivos separados por:

- Tamanho.
- Data.
- Período.

Exemplo:

```text
application.log

application.2026-07-30.log
```

---

# Ambiente de desenvolvimento e produção

Podemos ter configurações diferentes.

Exemplo:

```text
Desenvolvimento

DEBUG habilitado


Produção

INFO ou WARN
```

Isso evita excesso de logs em produção.

---

# O que evitar

Evite:

- Gerar muitos logs DEBUG em produção.
- Criar arquivos gigantes.
- Registrar dados sensíveis.
- Salvar logs sem rotação.

---

# Quando utilizar?

Utilize Logback quando:

- Desenvolver aplicações Spring Boot.
- Precisar controlar saída dos logs.
- Precisar armazenar histórico.
- Precisar integrar com ferramentas de monitoramento.

---

# Cola rápida

### Logback

Implementação responsável por executar os logs.

---

### SLF4J

Define como criar logs.

---

### Appender

Define destino do log.

```text
Console

ou

Arquivo
```

---

### logback-spring.xml

Arquivo para configurações avançadas.

---

# Erros comuns

- Confundir SLF4J com Logback.
- Configurar nível errado.
- Não limitar tamanho dos arquivos.
- Registrar informações sensíveis.

---

# Boas práticas

- Utilizar SLF4J + Logback.
- Configurar níveis por ambiente.
- Utilizar rotação de arquivos.
- Manter logs objetivos.
- Evitar excesso de informações.

---

# Resumo

O Logback é a implementação de logging utilizada pelo Spring Boot para processar os logs criados através do SLF4J.

Fluxo:

```text
Código Java

↓

SLF4J

↓

Logback

↓

Console / Arquivo / Monitoramento
```

Ele permite controlar como os logs são gerados, armazenados e utilizados em ambientes reais.