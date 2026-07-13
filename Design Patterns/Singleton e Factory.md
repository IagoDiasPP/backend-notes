# Singleton e Factory

**Objetivo:** Entender dois padrões criacionais muito utilizados em aplicações Java: Singleton e Factory, compreendendo seus problemas, aplicações e como aparecem no ecossistema Spring Boot.

---

# Singleton

## O que é?

Singleton é um Design Pattern que garante que uma classe possua apenas uma única instância durante toda a execução da aplicação.

Fluxo:

```text
Classe

↓

Uma única instância

↓

Compartilhada pela aplicação
```

---

# Qual problema resolve?

Imagine uma classe responsável por controlar uma configuração ou recurso compartilhado.

Sem Singleton:

```text
Objeto A

↓

Configuração


Objeto B

↓

Outra configuração
```

Podemos acabar criando várias instâncias desnecessárias.

---

Com Singleton:

```text
Aplicação

↓

Uma instância

↓

Todos utilizam
```

---

# Exemplo simples

Sem Singleton:

```java
public class Config {

}
```

Cada vez que fazemos:

```java
Config config = new Config();
```

Uma nova instância é criada.

---

# Implementação Singleton

Exemplo:

```java
public class Config {


    private static Config instancia;


    private Config(){

    }


    public static Config getInstance(){

        if(instancia == null){

            instancia = new Config();

        }

        return instancia;

    }

}
```

---

Uso:

```java
Config config = Config.getInstance();
```

Sempre retorna a mesma instância.

---

# Singleton no Spring Boot

No Spring, os Beans são Singleton por padrão.

Exemplo:

```java
@Service
public class UsuarioService {

}
```

O Spring cria:

```text
Uma instância do UsuarioService

↓

Utilizada pela aplicação
```

---

# Alterando comportamento do Bean

Por padrão:

```java
@Scope("singleton")
```

Também é possível criar outros escopos:

```java
@Scope("prototype")
```

Nesse caso:

```text
Cada solicitação

↓

Nova instância
```

---

# Quando utilizar Singleton?

Utilize quando:

- Precisa de uma única instância.
- O objeto não possui estado variável.
- O recurso deve ser compartilhado.

Exemplos:

- Configurações.
- Clientes de serviços.
- Gerenciadores.

---

# Cuidados com Singleton

Singleton com estado pode causar problemas.

Exemplo ruim:

```java
public class Carrinho {

    private List<Item> itens;

}
```

Como existe uma única instância:

```text
Usuário A

↓

Itens


Usuário B

↓

Mesmo objeto
```

Pode gerar conflitos.

---

# Factory

## O que é?

Factory é um padrão utilizado para criar objetos sem expor diretamente a lógica de criação.

A responsabilidade de criar objetos fica centralizada.

Fluxo:

```text
Cliente

↓

Factory

↓

Objeto criado
```

---

# Qual problema resolve?

Imagine vários tipos de pagamento.

Sem Factory:

```java
if(tipo.equals("PIX")){

    return new PixPagamento();

}

else if(tipo.equals("CARTAO")){

    return new CartaoPagamento();

}
```

A classe fica responsável por conhecer todos os detalhes.

---

Com Factory:

```text
PagamentoFactory

↓

PixPagamento

CartaoPagamento

BoletoPagamento
```

A criação fica isolada.

---

# Exemplo simples

Interface:

```java
public interface Pagamento {

    void pagar();

}
```

Implementações:

```java
public class PixPagamento 
        implements Pagamento {


    public void pagar(){

        System.out.println(
            "Pagamento PIX"
        );

    }

}
```

---

```java
public class CartaoPagamento 
        implements Pagamento {


    public void pagar(){

        System.out.println(
            "Pagamento cartão"
        );

    }

}
```

---

Factory:

```java
public class PagamentoFactory {


    public static Pagamento criar(
            String tipo){


        if(tipo.equals("PIX")){

            return new PixPagamento();

        }


        if(tipo.equals("CARTAO")){

            return new CartaoPagamento();

        }


        throw new IllegalArgumentException(
            "Tipo inválido"
        );

    }

}
```

---

Uso:

```java
Pagamento pagamento =
        PagamentoFactory.criar("PIX");


pagamento.pagar();
```

---

# Factory no Spring Boot

O Spring utiliza bastante esse conceito.

Exemplo:

```text
ApplicationContext

↓

Criação dos Beans

↓

Objetos gerenciados
```

O desenvolvedor solicita:

```java
@Autowired
UsuarioService service;
```

E o Spring decide como criar e entregar o objeto.

---

# Factory Method

Existe também o conceito de Factory Method.

A ideia:

Uma classe define um método responsável pela criação.

Exemplo:

```java
public abstract class DocumentoFactory {


    public abstract Documento criar();

}
```

As subclasses definem qual objeto criar.

---

# Singleton x Factory

| Singleton | Factory |
|---|---|
| Controla quantidade de instâncias | Controla criação de objetos |
| Uma única instância | Pode criar vários objetos |
| Gerenciamento de ciclo de vida | Encapsula criação |
| Ex: Spring Beans | Ex: criação de serviços |

---

# Exemplo juntos

Imagine uma aplicação com serviços de pagamento.

Factory:

```text
PagamentoFactory

↓

Escolhe implementação
```

Singleton:

```text
PagamentoService

↓

Uma instância gerenciada pelo Spring
```

---

# Exemplo no projeto analise-dados

Imagine diferentes analisadores:

```text
ArquivoAnalyzer

↓

CSV

JSON

XML
```

Factory:

```text
AnalyzerFactory

↓

Escolhe analisador correto
```

Spring:

```java
@Service
public class AnalyzerService {

}
```

Mantém o serviço como Singleton.

---

# Boas práticas

## Singleton

- Evitar guardar estado mutável.
- Preferir gerenciamento do Spring.
- Não criar Singleton manualmente sem necessidade.

---

## Factory

- Centralizar criação complexa.
- Utilizar quando existem várias implementações.
- Evitar muitos `if/else` espalhados.

---

# Erros comuns

## Singleton

- Usar para tudo.
- Guardar dados de usuários.
- Criar estado global.

---

## Factory

- Criar Factory para objetos simples.
- Tornar código mais complexo sem necessidade.

---

# Cola rápida

## Singleton

```text
Uma classe

↓

Uma instância
```

Spring:

```java
@Service
```

---

## Factory

```text
Cliente

↓

Factory

↓

Objeto criado
```

---

# Resumo

Singleton controla a criação de uma única instância de uma classe, sendo muito utilizado pelo Spring Boot através do gerenciamento de Beans.

Factory encapsula a criação de objetos, evitando que o código principal conheça detalhes de implementação.

Ambos são padrões criacionais importantes no desenvolvimento Java e aparecem frequentemente em aplicações Spring profissionais.