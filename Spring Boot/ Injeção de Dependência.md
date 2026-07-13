# Injeção de Dependência

**Objetivo:** Entender como o Spring gerencia objetos automaticamente e como utilizar a Injeção de Dependência para reduzir acoplamento entre as classes.

---

# O que é?

Injeção de Dependência é um recurso do Spring que permite que uma classe receba suas dependências automaticamente, sem precisar criar os objetos manualmente.

Sem Injeção de Dependência:

```java
public class AlunoService {

    private AlunoRepository repository;

    public AlunoService() {
        this.repository = new AlunoRepository();
    }

}
```

Problemas:

- Alto acoplamento.
- Dificuldade para testar.
- A classe fica responsável por criar seus próprios objetos.

Com Spring:

```text
Spring Container

↓

Cria os objetos

↓

Injeta nas classes que precisam deles
```

---

# Como funciona?

O Spring possui um container chamado:

```text
Application Context
```

Ele é responsável por criar e gerenciar objetos chamados de **Beans**.

Exemplo:

```java
@Service
public class AlunoService {

}
```

O Spring cria uma instância dessa classe e disponibiliza para outras partes da aplicação.

---

# Tipos de Injeção

Existem três formas principais:

- Injeção por construtor.
- Injeção por campo.
- Injeção por setter.

A mais recomendada é a injeção por construtor.

---

# Injeção por construtor

Exemplo:

```java
@Service
public class AlunoService {

    private final AlunoRepository alunoRepository;


    public AlunoService(AlunoRepository alunoRepository) {
        this.alunoRepository = alunoRepository;
    }

}
```

O Spring identifica a dependência e realiza a injeção automaticamente.

---

# Usando Lombok

Com Lombok, podemos simplificar utilizando:

```java
@RequiredArgsConstructor
```

Exemplo:

```java
@Service
@RequiredArgsConstructor
public class AlunoService {

    private final AlunoRepository alunoRepository;

}
```

O Lombok cria o construtor automaticamente.

---

# Beans do Spring

Um Bean é um objeto gerenciado pelo Spring.

Principais anotações que criam Beans:

---

## @Component

Classe genérica gerenciada pelo Spring.

```java
@Component
public class Calculadora {

}
```

---

## @Service

Utilizado para classes de regra de negócio.

```java
@Service
public class AlunoService {

}
```

---

## @Repository

Utilizado para classes de acesso aos dados.

```java
@Repository
public interface AlunoRepository 
        extends JpaRepository<Aluno, Integer> {

}
```

---

## @Controller / @RestController

Utilizado para classes responsáveis pelas requisições HTTP.

```java
@RestController
public class AlunoController {

}
```

---

# Exemplo completo

Fluxo de dependências:

```text
Controller

↓

Service

↓

Repository
```

Controller:

```java
@RestController
@RequiredArgsConstructor
public class AlunoController {

    private final AlunoService alunoService;

}
```

Service:

```java
@Service
@RequiredArgsConstructor
public class AlunoService {

    private final AlunoRepository alunoRepository;

}
```

Repository:

```java
@Repository
public interface AlunoRepository 
        extends JpaRepository<Aluno, Integer> {

}
```

O Spring cria e conecta todos os objetos automaticamente.

---

# Por que utilizar?

A Injeção de Dependência permite:

- Menor acoplamento.
- Código mais organizado.
- Facilidade para testes.
- Melhor manutenção.
- Controle dos objetos pelo Spring.

---

# Cola rápida

### Injeção de Dependência

Permite que o Spring forneça objetos automaticamente.

---

### Bean

Objeto gerenciado pelo Spring.

---

### Forma recomendada

↓

Injeção por construtor.

---

### Anotações principais:

```java
@Component

@Service

@Repository

@RestController
```

---

# Erros comuns

- Criar objetos manualmente com `new`.
- Utilizar injeção por campo com `@Autowired`.
- Criar dependências desnecessárias.
- Misturar responsabilidades das classes.

---

# Boas práticas

- Preferir injeção por construtor.
- Utilizar `final` nas dependências.
- Utilizar `@RequiredArgsConstructor` com Lombok.
- Manter baixo acoplamento entre classes.

---

# Resumo

Injeção de Dependência permite que o Spring gerencie e forneça objetos automaticamente.

Fluxo:

```text
Spring Container

↓

Criação dos Beans

↓

Injeção das dependências

↓

Classes utilizando os objetos
```

É um dos principais conceitos do Spring Framework e base para construir aplicações organizadas e fáceis de testar.