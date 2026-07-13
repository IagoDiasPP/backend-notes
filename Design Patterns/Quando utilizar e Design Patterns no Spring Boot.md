# Quando utilizar e Design Patterns no Spring Boot

**Objetivo:** Entender quando aplicar Design Patterns em projetos reais, evitar uso exagerado e identificar padrões já utilizados pelo próprio Spring Boot.

---

# Quando utilizar Design Patterns?

Design Patterns devem ser utilizados quando resolvem um problema real de arquitetura ou organização do código.

Eles ajudam principalmente quando o sistema começa a crescer.

Utilize quando:

- Existem regras de negócio complexas.
- Existem vários comportamentos diferentes.
- O código possui muita repetição.
- Classes possuem muitas responsabilidades.
- Existe dificuldade de manutenção.

---

# Não utilize por obrigação

Um erro comum é pensar:

```text
Todo código profissional precisa ter Design Patterns.
```

Isso não é verdade.

Um código simples:

```java
public class Calculadora {

    public int somar(
        int a,
        int b){

        return a + b;

    }

}
```

Não precisa de nenhum padrão.

Adicionar padrões aqui apenas aumentaria a complexidade.

---

# Identificando problemas antes do padrão

Antes de aplicar um padrão, pergunte:

```text
Existe um problema real?

Esse código está difícil de manter?

Existe repetição?

Novas funcionalidades exigem muitas alterações?
```

Se a resposta for sim, um padrão pode ajudar.

---

# Design Patterns no Spring Boot

O Spring Boot utiliza vários Design Patterns internamente.

Conhecer esses padrões ajuda a entender melhor o framework.

---

# Singleton no Spring

Por padrão, os Beans do Spring são Singleton.

Exemplo:

```java
@Service
public class AlunoService {

}
```

O Spring cria:

```text
Uma instância

↓

Gerenciada pelo ApplicationContext
```

Quando outro componente utiliza:

```java
@Autowired
AlunoService service;
```

Ele recebe a mesma instância.

---

# Factory no Spring

O Spring utiliza Factory para criar e gerenciar objetos.

Exemplo:

```text
ApplicationContext

↓

BeanFactory

↓

Criação dos Beans
```

O desenvolvedor não precisa fazer:

```java
new UsuarioService();
```

O Spring controla a criação.

---

# Strategy no Spring

Muito utilizado para regras diferentes.

Exemplo:

Sistema de pagamento:

```text
PagamentoStrategy

↓

PixPagamento

CartaoPagamento

BoletoPagamento
```

No Spring:

```java
@Component
public class PixPagamento
        implements PagamentoStrategy {

}
```

Cada implementação vira um Bean.

---

# Builder no Spring

Muito utilizado para criação de objetos.

Exemplo com Lombok:

```java
@Builder
public class UsuarioDTO {

    private String nome;

    private String email;

}
```

Uso:

```java
UsuarioDTO dto =
        UsuarioDTO.builder()
        .nome("João")
        .build();
```

Muito comum em:

- DTOs.
- Responses.
- Objetos complexos.

---

# Observer no Spring

Utilizado através dos eventos da aplicação.

Publicação:

```java
applicationEventPublisher
.publishEvent(event);
```

Consumo:

```java
@EventListener
public void executar(Event event){

}
```

Exemplo:

```text
Usuário criado

↓

Enviar email

↓

Registrar log

↓

Atualizar cache
```

---

# Design Patterns e arquitetura em camadas

Os padrões ajudam a organizar responsabilidades.

Exemplo:

```text
Controller

↓

Service

↓

Repository
```

Dentro do Service:

```text
Strategy

Factory

Observer
```

conforme a necessidade.

---

# Exemplo no projeto analise-dados

Imagine uma API de análise de arquivos.

---

Sem padrões:

```text
AnaliseService

- Ler CSV
- Ler JSON
- Validar arquivo
- Gerar relatório
- Enviar email
```

Problema:

Uma classe faz tudo.

---

Com padrões:

```text
Controller

↓

AnaliseService

↓

Strategy

↓

CsvAnalyzer

JsonAnalyzer


↓

Observer

↓

NotificacaoListener


↓

Builder

↓

AnaliseResponseDTO
```

Cada parte possui responsabilidade definida.

---

# Relação com SOLID

Design Patterns e SOLID trabalham juntos.

Exemplo:

## Strategy

Ajuda no:

```text
Open/Closed Principle
```

Permite adicionar comportamentos sem alterar código existente.

---

## Observer

Ajuda no:

```text
Single Responsibility Principle
```

Separando responsabilidades.

---

## Factory

Ajuda no:

```text
Dependency Inversion Principle
```

Centralizando criação de objetos.

---

# Como escolher um padrão?

Perguntas:

---

## Tenho muitos tipos de criação?

Exemplo:

```text
Muitos objetos diferentes

↓

Factory
```

---

## Tenho muitos comportamentos?

Exemplo:

```text
Muitas regras

↓

Strategy
```

---

## Um evento precisa avisar vários componentes?

Exemplo:

```text
Usuário criado

↓

Observer
```

---

## Tenho objetos grandes?

Exemplo:

```text
Muitos atributos

↓

Builder
```

---

## Preciso controlar uma única instância?

Exemplo:

```text
Configuração global

↓

Singleton
```

---

# Erros comuns

- Usar padrões apenas para parecer profissional.
- Criar muitas abstrações.
- Criar interfaces sem necessidade.
- Tornar código simples complexo.
- Não entender o problema antes da solução.

---

# Boas práticas

- Primeiro escreva código simples.
- Identifique problemas de manutenção.
- Escolha o padrão adequado.
- Mantenha responsabilidades claras.
- Não misture vários padrões sem necessidade.

---

# Cola rápida

## Singleton

```text
Uma instância
```

Exemplo:

```text
Spring Beans
```

---

## Factory

```text
Criação de objetos
```

---

## Strategy

```text
Vários comportamentos
```

---

## Builder

```text
Construção de objetos complexos
```

---

## Observer

```text
Eventos e notificações
```

---

# Resumo

Design Patterns são ferramentas para resolver problemas comuns de organização e evolução de software.

No Spring Boot, muitos padrões já são utilizados internamente pelo framework, como Singleton, Factory e Observer.

O objetivo não é aplicar padrões em todo lugar, mas saber reconhecer problemas e escolher a solução adequada.

Um bom desenvolvedor entende quando um padrão melhora o projeto e quando ele apenas adiciona complexidade.