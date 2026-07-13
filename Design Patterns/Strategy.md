# Strategy

**Objetivo:** Entender o padrão Strategy, quando utilizar, qual problema ele resolve e como ele ajuda a organizar regras de negócio que possuem diferentes comportamentos.

---

# O que é?

Strategy é um Design Pattern comportamental que permite definir uma família de algoritmos, encapsular cada um deles e permitir que sejam trocados independentemente.

Em outras palavras:

```text
Mesmo objetivo

↓

Diferentes formas de executar
```

---

# Qual problema resolve?

Um problema comum em aplicações é ter muitas regras condicionais.

Exemplo:

```java
if(tipo.equals("PIX")){

    calcularPix();

}

else if(tipo.equals("CARTAO")){

    calcularCartao();

}

else if(tipo.equals("BOLETO")){

    calcularBoleto();

}
```

Problemas:

- Código cresce rapidamente.
- Difícil manutenção.
- Mistura várias regras em uma classe.
- Violação do Open/Closed Principle.

---

# Solução com Strategy

Criamos uma interface que representa o comportamento.

```text
PagamentoStrategy

↓

PixPagamento

CartaoPagamento

BoletoPagamento
```

Cada implementação possui sua própria regra.

---

# Estrutura do Strategy

```text
Contexto

↓

Strategy

↓

Implementações
```

Exemplo:

```text
PagamentoService

↓

PagamentoStrategy

↓

PixStrategy

CartaoStrategy
```

---

# Exemplo prático

Interface:

```java
public interface PagamentoStrategy {


    void pagar(
        BigDecimal valor
    );


}
```

---

Implementação PIX:

```java
public class PixStrategy 
        implements PagamentoStrategy {


    @Override
    public void pagar(
            BigDecimal valor){

        System.out.println(
            "Pagamento PIX: "
            + valor
        );

    }

}
```

---

Implementação Cartão:

```java
public class CartaoStrategy 
        implements PagamentoStrategy {


    @Override
    public void pagar(
            BigDecimal valor){

        System.out.println(
            "Pagamento cartão: "
            + valor
        );

    }

}
```

---

# Classe que utiliza Strategy

```java
public class PagamentoService {


    private final PagamentoStrategy strategy;


    public PagamentoService(
            PagamentoStrategy strategy){

        this.strategy = strategy;

    }


    public void executar(
            BigDecimal valor){

        strategy.pagar(valor);

    }

}
```

---

# Benefício principal

Adicionar um novo comportamento não exige alterar código existente.

Antes:

```java
Adicionar novo if
```

Depois:

```text
Criar nova implementação

↓

Nova Strategy
```

---

# Strategy no Spring Boot

O Spring facilita bastante o uso desse padrão.

Exemplo:

Interface:

```java
public interface DescontoStrategy {

    BigDecimal calcular(
        BigDecimal valor
    );

}
```

Implementações:

```java
@Component
public class ClienteVipStrategy
        implements DescontoStrategy {


}
```

---

Outra implementação:

```java
@Component
public class ClienteNormalStrategy
        implements DescontoStrategy {


}
```

O Spring gerencia essas classes como Beans.

---

# Usando várias Strategies

Quando existem várias implementações:

```java
List<DescontoStrategy> strategies;
```

O Spring pode injetar todas:

```java
@Autowired
private List<DescontoStrategy> strategies;
```

Depois a aplicação escolhe qual utilizar.

---

# Exemplo com Map

Uma abordagem comum:

```java
Map<String, PagamentoStrategy>
```

Exemplo:

```text
PIX

↓

PixStrategy


CARTAO

↓

CartaoStrategy
```

Assim evitamos:

```java
if/else
```

---

# Strategy e SOLID

O padrão Strategy está muito relacionado ao:

## Open/Closed Principle

Uma classe deve estar:

```text
Aberta para extensão

Fechada para alteração
```

Exemplo:

Adicionar:

```text
BoletoStrategy
```

não precisa alterar:

```text
PagamentoService
```

---

# Strategy no projeto analise-dados

Um exemplo:

Tipos de análise:

```text
CSV

JSON

XML
```

Sem Strategy:

```java
if(tipo.equals("CSV"))

else if(tipo.equals("JSON"))
```

---

Com Strategy:

```text
AnaliseStrategy

↓

CsvAnalyzer

JsonAnalyzer

XmlAnalyzer
```

Fluxo:

```text
Arquivo recebido

↓

Escolhe Strategy

↓

Executa análise
```

---

# Quando utilizar Strategy?

Utilize quando:

- Existem várias regras para o mesmo problema.
- O comportamento muda dependendo do contexto.
- Existem muitos `if/else`.
- Quer separar regras de negócio.

Exemplos:

- Formas de pagamento.
- Cálculo de frete.
- Regras de desconto.
- Validação de documentos.
- Diferentes algoritmos de processamento.

---

# Quando NÃO utilizar?

Evite quando:

- Existe apenas uma regra.
- A diferença entre comportamentos é pequena.
- O padrão adicionaria complexidade desnecessária.

---

# Strategy x Factory

Eles podem trabalhar juntos.

Factory:

```text
Escolhe qual objeto criar
```

Strategy:

```text
Define como executar um comportamento
```

Exemplo:

```text
Factory

↓

Cria Strategy correta

↓

Executa regra
```

---

# Erros comuns

- Criar Strategy para problemas simples.
- Deixar regras dentro do Service mesmo usando Strategy.
- Criar muitas interfaces sem necessidade.
- Não ter uma forma clara de escolher a implementação.

---

# Boas práticas

- Criar uma interface com responsabilidade clara.
- Cada Strategy deve possuir uma única regra.
- Usar nomes que representem o comportamento.
- Integrar com Spring através de Beans.
- Evitar condicionais espalhadas.

---

# Cola rápida

### Strategy

Família de algoritmos substituíveis.

---

Estrutura:

```text
Interface

↓

Implementações
```

---

Resolve:

```text
Muitos if/else

↓

Classes separadas
```

---

Exemplo:

```text
PagamentoStrategy

↓

PIX

Cartão

Boleto
```

---

# Resumo

Strategy é um padrão comportamental utilizado para separar diferentes regras ou algoritmos em classes independentes.

Ele reduz condicionais, melhora a manutenção e facilita a evolução do sistema.

No Spring Boot, Strategy aparece frequentemente em regras de negócio onde existem diferentes comportamentos para o mesmo processo.