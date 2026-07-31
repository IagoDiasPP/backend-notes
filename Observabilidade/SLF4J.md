# SLF4J

**Objetivo:** Entender o papel do SLF4J no sistema de logs Java e como ele é utilizado em aplicações Spring Boot.

---

# O que é SLF4J?

SLF4J (Simple Logging Facade for Java) é uma API de abstração para criação de logs em aplicações Java.

Ele não é responsável por salvar ou exibir os logs.

Sua função é criar uma interface comum entre a aplicação e a implementação de logging.

---

# Como funciona?

O SLF4J funciona como uma camada intermediária.

Fluxo:

```text
Aplicação

↓

SLF4J

↓

Implementação de Log

↓

Logs gerados
```

Exemplo de implementação:

```text
Logback

Log4j

Java Util Logging
```

---

# Por que utilizar SLF4J?

Sem SLF4J, a aplicação ficaria acoplada a uma biblioteca específica.

Exemplo:

```java
LogbackLogger logger = new LogbackLogger();
```

Problema:

Se trocar a biblioteca de logs:

```text
Código precisa ser alterado
```

Com SLF4J:

```java
log.info("Usuário criado");
```

A implementação pode mudar sem alterar o código.

---

# SLF4J no Spring Boot

O Spring Boot já possui integração com:

```text
SLF4J

+

Logback
```

Normalmente não precisamos configurar nada.

Basta utilizar um Logger.

---

# Criando Logger manualmente

Exemplo:

```java
private static final Logger log =
        LoggerFactory.getLogger(
            UsuarioService.class
        );
```

Uso:

```java
log.info("Criando usuário");
```

---

# Utilizando Lombok

Com Lombok podemos simplificar:

```java
@Slf4j
@Service
public class UsuarioService {

}
```

O Lombok cria automaticamente:

```java
Logger log;
```

Agora:

```java
log.info("Usuário criado");
```

---

# Níveis de Log

O SLF4J possui os principais níveis:

```text
TRACE

DEBUG

INFO

WARN

ERROR
```

Exemplos:

```java
log.debug("Valor recebido: {}", valor);
```

```java
log.info("Usuário criado");
```

```java
log.error("Erro ao salvar usuário", exception);
```

---

# Uso correto de parâmetros

Prefira:

```java
log.info(
    "Usuário criado: {}",
    email
);
```

Em vez de:

```java
log.info(
    "Usuário criado: " + email
);
```

Motivo:

O SLF4J só monta a mensagem quando o nível de log está ativo.

---

# Exemplo em Service

```java
@Slf4j
@Service
public class UsuarioService {

    public void criar(){

        log.info(
            "Iniciando criação de usuário"
        );

        // lógica

        log.info(
            "Usuário criado com sucesso"
        );
    }
}
```

---

# SLF4J x Logback

Eles possuem responsabilidades diferentes.

| SLF4J | Logback |
|-|-|
| API de logging | Implementação |
| Define como chamar logs | Grava e processa logs |
| Usado no código | Executa o funcionamento |

---

# O que evitar

Não utilize:

```java
System.out.println();
```

Motivos:

- Não possui níveis.
- Não possui configuração.
- Difícil de monitorar.
- Não é adequado para produção.

---

# Logs e informações sensíveis

Evite:

```java
log.info(token);
```

ou:

```java
log.info(password);
```

Nunca registre:

- Senhas.
- Tokens JWT.
- Dados sensíveis desnecessários.

---

# Quando utilizar?

Utilize SLF4J quando:

- Criar aplicações Java/Spring Boot.
- Precisar registrar eventos.
- Precisar monitorar erros.
- Precisar integrar com ferramentas de observabilidade.

---

# Cola rápida

### SLF4J

Abstração para criação de logs Java.

---

### Responsabilidade

```text
Código

↓

SLF4J

↓

Biblioteca de logs
```

---

### Spring Boot

Utiliza normalmente:

```text
SLF4J + Logback
```

---

### Boa prática

```java
log.info("Mensagem {}", valor);
```

---

# Erros comuns

- Usar System.out.println().
- Acoplar código diretamente ao Logback.
- Registrar dados sensíveis.
- Criar mensagens de log sem contexto.

---

# Boas práticas

- Utilizar SLF4J como padrão.
- Usar níveis corretamente.
- Utilizar placeholders `{}`.
- Adicionar informações úteis.
- Registrar exceções quando necessário.

---

# Resumo

SLF4J é uma camada de abstração que permite criar logs em Java sem depender diretamente da implementação.

Fluxo:

```text
Aplicação

↓

SLF4J

↓

Logback

↓

Logs
```

No Spring Boot, ele é o padrão recomendado para criar logs organizados, configuráveis e preparados para ambientes de produção.