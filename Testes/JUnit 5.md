# JUnit 5

**Objetivo:** Aprender a criar testes unitários utilizando JUnit 5, entendendo sua estrutura, anotações e principais assertions.

---

# O que é?

JUnit 5 é o framework mais utilizado para escrever testes em aplicações Java.

Ele permite verificar se métodos e classes se comportam conforme o esperado.

Exemplo:

```text
Método Java

        ↓

Teste JUnit

        ↓

Resultado
```

---

# Dependência

Em projetos Spring Boot normalmente basta utilizar:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

Essa dependência já inclui o JUnit 5.

---

# Estrutura dos testes

Os testes ficam em:

```text
src

└── test

    └── java
```

Exemplo:

```text
AlunoServiceTest.java
```

---

# Primeiro teste

```java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class CalculadoraTest {

    @Test
    void deveSomarDoisNumeros() {

        int resultado = 2 + 3;

        assertEquals(5, resultado);
    }
}
```

---

# A anotação @Test

Marca um método como um teste.

Exemplo:

```java
@Test
void deveRetornarAluno() {

}
```

Sempre que os testes forem executados, esse método será chamado.

---

# Assertions

Assertions verificam se o resultado obtido é o esperado.

## assertEquals

Verifica igualdade.

```java
assertEquals(10, resultado);
```

---

## assertNotEquals

Verifica se são diferentes.

```java
assertNotEquals(5, resultado);
```

---

## assertTrue

Verifica se é verdadeiro.

```java
assertTrue(lista.isEmpty());
```

---

## assertFalse

Verifica se é falso.

```java
assertFalse(lista.isEmpty());
```

---

## assertNull

Verifica se o valor é nulo.

```java
assertNull(objeto);
```

---

## assertNotNull

Verifica se o valor não é nulo.

```java
assertNotNull(aluno);
```

---

## assertThrows

Verifica se uma exceção é lançada.

Exemplo:

```java
assertThrows(
    BadRequestException.class,
    () -> alunoService.create(dto)
);
```

Muito utilizado em validações.

---

# BeforeEach

Executa antes de cada teste.

```java
@BeforeEach
void setup() {

}
```

Utilizado para preparar objetos comuns aos testes.

Exemplo:

```java
@BeforeEach
void setup() {

    aluno = new Aluno();

    aluno.setId(1);

    aluno.setName("Iago");
}
```

---

# AfterEach

Executa após cada teste.

```java
@AfterEach
void tearDown() {

}
```

É útil para limpar recursos quando necessário.

---

# DisplayName

Permite dar um nome mais descritivo ao teste.

```java
@DisplayName("Deve criar aluno com sucesso")
@Test
void deveCriarAluno() {

}
```

---

# Organização (AAA)

Uma boa prática é organizar os testes em três etapas:

```text
Arrange

Preparação dos dados


↓

Act

Execução do método


↓

Assert

Verificação do resultado
```

Exemplo:

```java
@Test
void deveSomar() {

    // Arrange
    int a = 2;
    int b = 3;

    // Act
    int resultado = a + b;

    // Assert
    assertEquals(5, resultado);
}
```

---

# Testando exceções

Exemplo:

```java
@Test
void deveLancarExcecaoQuandoAlunoNaoExistir() {

    assertThrows(
        ResourceNotFoundException.class,
        () -> alunoService.findById(999)
    );
}
```

---

# Executando os testes

No IntelliJ:

- Clique com o botão direito na classe de teste.
- Selecione **Run**.

Ou execute todos os testes do projeto.

---

# Erros comuns

- Esquecer a anotação `@Test`.
- Testar vários comportamentos em um único método.
- Não verificar exceções.
- Utilizar nomes genéricos como `teste1()`.
- Compartilhar estado entre testes.

---

# Boas práticas

- Criar um teste para cada comportamento.
- Utilizar nomes descritivos.
- Organizar os testes com o padrão Arrange → Act → Assert.
- Testar casos de sucesso e de erro.
- Manter os testes independentes.

---

# Resumo

JUnit 5 é a principal ferramenta para testes em Java.

As anotações mais utilizadas são:

```java
@Test

@BeforeEach

@AfterEach

@DisplayName
```

As assertions mais comuns são:

```java
assertEquals()

assertTrue()

assertFalse()

assertNull()

assertNotNull()

assertThrows()
```

JUnit 5 fornece a base para escrever testes unitários claros, organizados e confiáveis.