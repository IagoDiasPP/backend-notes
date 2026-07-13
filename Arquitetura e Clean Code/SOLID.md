# SOLID

**Objetivo:** Entender os princípios SOLID e como eles ajudam a criar códigos mais organizados, flexíveis e fáceis de manter.

---

# O que é?

SOLID é um conjunto de cinco princípios de programação orientada a objetos que ajudam a criar sistemas com baixo acoplamento e alta organização.

Os princípios são:

```text
S → Single Responsibility Principle

O → Open/Closed Principle

L → Liskov Substitution Principle

I → Interface Segregation Principle

D → Dependency Inversion Principle
```

---

# Por que utilizar?

Aplicar SOLID ajuda a:

- Reduzir acoplamento.
- Facilitar manutenção.
- Melhorar testes.
- Permitir evolução do sistema.
- Evitar classes gigantes.
- Tornar o código mais reutilizável.

---

# S - Single Responsibility Principle

## Princípio da Responsabilidade Única

Uma classe deve possuir apenas uma responsabilidade.

Ou seja:

```text
Uma classe deve ter apenas um motivo para mudar.
```

---

## Exemplo ruim

```java
public class UsuarioService {

    public void salvarUsuario(){

    }


    public void enviarEmail(){

    }


    public void gerarRelatorio(){

    }

}
```

Essa classe possui várias responsabilidades:

- Usuário.
- Email.
- Relatório.

---

## Exemplo melhor

Separando responsabilidades:

```java
public class UsuarioService {

    public void salvarUsuario(){

    }

}
```

```java
public class EmailService {

    public void enviarEmail(){

    }

}
```

Cada classe possui uma função específica.

---

# O - Open/Closed Principle

## Princípio Aberto/Fechado

Uma classe deve estar aberta para extensão, mas fechada para alteração.

Significa:

```text
Adicionar novos comportamentos sem modificar código existente.
```

---

## Exemplo ruim

```java
public class CalculadoraDesconto {


    public double calcular(
            String tipo){

        if(tipo.equals("CLIENTE"))
            return 100 * 0.9;


        if(tipo.equals("VIP"))
            return 100 * 0.8;


        return 100;
    }

}
```

Cada novo desconto exige alterar a classe.

---

## Exemplo melhor

Criar uma abstração:

```java
public interface Desconto {

    double calcular(double valor);

}
```

Agora novos descontos podem ser adicionados sem modificar a lógica existente.

---

# L - Liskov Substitution Principle

## Princípio da Substituição de Liskov

Objetos de uma classe filha devem poder substituir objetos da classe pai sem quebrar o sistema.

Exemplo:

```java
public class Animal {

    public void emitirSom(){

    }

}
```

Classe filha:

```java
public class Cachorro extends Animal {

    public void emitirSom(){

        System.out.println("Au au");

    }

}
```

O comportamento continua válido.

---

# Exemplo de violação

```java
public class Ave {

    public void voar(){

    }

}
```

```java
public class Pinguim extends Ave {

    public void voar(){

        throw new RuntimeException();

    }

}
```

O pinguim quebra a expectativa da classe pai.

---

# I - Interface Segregation Principle

## Princípio da Segregação de Interfaces

Uma classe não deve ser obrigada a implementar métodos que não utiliza.

---

## Exemplo ruim

```java
interface Funcionario {

    void trabalhar();

    void programar();

    void dirigir();

}
```

Nem todo funcionário precisa desses métodos.

---

## Exemplo melhor

Separar interfaces:

```java
interface Trabalha {

    void trabalhar();

}
```

```java
interface Programa {

    void programar();

}
```

Cada classe implementa apenas o necessário.

---

# D - Dependency Inversion Principle

## Princípio da Inversão de Dependência

Classes de alto nível não devem depender de classes concretas.

Devem depender de abstrações.

---

## Exemplo ruim

```java
public class AlunoService {

    private MySQLRepository repository =
            new MySQLRepository();

}
```

O Service depende diretamente do banco.

---

## Exemplo melhor

```java
public class AlunoService {

    private final AlunoRepository repository;


    public AlunoService(
            AlunoRepository repository){

        this.repository = repository;

    }

}
```

Agora depende de uma abstração.

---

# SOLID no Spring Boot

O Spring utiliza muitos conceitos do SOLID.

Exemplo:

```text
Controller

↓

Service

↓

Repository
```

Cada camada possui uma responsabilidade.

---

## Dependency Injection

A Injeção de Dependência aplica:

```text
Dependency Inversion Principle
```

Exemplo:

```java
private final AlunoRepository repository;
```

A classe recebe a dependência ao invés de criar.

---

# Cola rápida

### S

Uma classe = uma responsabilidade.

---

### O

Estender comportamento sem alterar código existente.

---

### L

Classes filhas devem substituir classes pai.

---

### I

Interfaces pequenas e específicas.

---

### D

Depender de abstrações, não implementações.

---

# Quando utilizar?

Utilize SOLID quando:

- O projeto está crescendo.
- Existem muitas regras de negócio.
- O código começa a ficar difícil de manter.
- Existem muitos testes.
- É necessário evoluir funcionalidades.

---

# Erros comuns

- Criar classes gigantes.
- Misturar responsabilidades.
- Criar interfaces enormes.
- Usar herança incorretamente.
- Criar dependências fixas com `new`.

---

# Boas práticas

- Criar classes pequenas.
- Separar responsabilidades.
- Preferir composição ao invés de herança quando necessário.
- Utilizar interfaces quando existir necessidade real.
- Aplicar princípios conforme o problema exige.

---

# Resumo

SOLID são princípios que ajudam a criar códigos mais organizados e fáceis de evoluir.

Aplicando SOLID:

```text
Menos acoplamento

↓

Mais organização

↓

Mais facilidade de manutenção

↓

Código mais preparado para crescer
```