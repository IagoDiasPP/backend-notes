# Logs

**Objetivo:** Entender como funcionam os logs em aplicações backend e como utilizá-los para monitoramento, análise de erros e manutenção do sistema.

---

# O que são Logs?

Logs são registros de eventos que acontecem durante a execução de uma aplicação.

Eles permitem acompanhar:

- Funcionamento do sistema.
- Erros.
- Comportamentos inesperados.
- Informações importantes da aplicação.

Exemplo:

```text
Usuário realizou login

↓

Sistema processou requisição

↓

Erro ao salvar dados
```

Cada etapa pode gerar um registro.

---

# Por que utilizar Logs?

Em aplicações reais, nem sempre é possível acompanhar o que aconteceu diretamente.

Os logs ajudam a responder:

```text
O que aconteceu?

Quando aconteceu?

Onde aconteceu?

Qual erro ocorreu?
```

---

# Níveis de Log

Os logs possuem diferentes níveis de importância.

---

# TRACE

Nível mais detalhado.

Utilizado para informações muito específicas durante uma execução.

Exemplo:

```text
Entrada e saída de métodos internos
```

Normalmente usado apenas em desenvolvimento.

---

# DEBUG

Informações utilizadas para diagnosticar problemas.

Exemplo:

```text
Usuário encontrado:

id=10
email=usuario@email.com
```

Muito utilizado durante desenvolvimento.

---

# INFO

Informações gerais sobre o funcionamento da aplicação.

Exemplo:

```text
Servidor iniciado

Usuário autenticado

Pedido criado
```

É o nível mais comum em produção.

---

# WARN

Indica situações inesperadas, mas que não impediram a execução.

Exemplo:

```text
Tentativa de acesso com token próximo da expiração
```

---

# ERROR

Indica falhas ou erros na aplicação.

Exemplo:

```text
Falha ao salvar usuário

Banco indisponível
```

Geralmente acompanha uma exceção.

---

# Utilizando Logs no Java

Exemplo:

```java
log.info("Usuário criado com sucesso");
```

Com variável:

```java
log.info(
    "Usuário criado: {}",
    usuario.getEmail()
);
```

---

# Logger no Spring Boot

O Spring Boot utiliza principalmente:

```text
SLF4J

+

Logback
```

O desenvolvedor utiliza a API SLF4J e o Spring gerencia a implementação.

---

# Exemplo com Lombok

Utilizando:

```java
@Slf4j
@Service
public class UsuarioService {

}
```

Podemos fazer:

```java
log.info("Criando usuário");
```

---

# Logs em exceções

Exemplo:

```java
try {

    salvarUsuario();

} catch(Exception e){

    log.error(
        "Erro ao salvar usuário",
        e
    );

}
```

Passar a exceção permite visualizar o stack trace.

---

# O que não colocar nos Logs

Evite informações sensíveis:

Não faça:

```java
log.info(password);
```

Evite:

- Senhas.
- Tokens JWT.
- Dados pessoais desnecessários.
- Informações privadas.

---

# Logs em APIs REST

Um fluxo comum:

```text
Request recebida

↓

Processamento

↓

Resposta enviada
```

Os logs ajudam a acompanhar:

- Endpoint acessado.
- Tempo de execução.
- Erros ocorridos.

---

# Logs e Produção

Em ambientes reais, logs são utilizados por ferramentas de monitoramento.

Fluxo:

```text
Aplicação

↓

Gera Logs

↓

Sistema coleta

↓

Análise dos eventos
```

Exemplos:

- ELK Stack.
- Grafana Loki.
- CloudWatch.

---

# Cola rápida

### Logs

Registros de eventos da aplicação.

---

### INFO

Funcionamento normal.

---

### DEBUG

Diagnóstico durante desenvolvimento.

---

### WARN

Situação inesperada sem falha crítica.

---

### ERROR

Erro que precisa de atenção.

---

# Quando utilizar?

Utilize logs para:

- Investigar erros.
- Monitorar aplicações.
- Acompanhar operações importantes.
- Auxiliar manutenção.

---

# Erros comuns

- Usar System.out.println().
- Registrar senhas ou tokens.
- Criar logs excessivos.
- Não registrar exceções.
- Usar ERROR para qualquer mensagem.

---

# Boas práticas

- Utilizar SLF4J.
- Escolher o nível correto.
- Não registrar dados sensíveis.
- Adicionar contexto nas mensagens.
- Registrar exceções completas.
- Manter logs objetivos.

---

# Resumo

Logs são essenciais para entender o comportamento de uma aplicação em execução.

Fluxo:

```text
Aplicação

↓

Eventos registrados

↓

Logs gerados

↓

Análise e monitoramento
```

Em aplicações Spring Boot, o padrão utilizado é SLF4J com Logback para criar registros organizados e eficientes.