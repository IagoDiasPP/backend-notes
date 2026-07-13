# Mockito

**Objetivo:** Aprender a utilizar o Mockito para criar objetos simulados (mocks) e testar regras de negócio sem depender de banco de dados ou outros componentes externos.

---

# O que é?

Mockito é um framework utilizado para criar objetos simulados, chamados de **mocks**.

Esses objetos substituem dependências reais durante os testes.

Exemplo:

```text
AlunoService

        ↓

AlunoRepository (Mock)

        ↓

Sem acessar banco de dados
```

---

# Por que utilizar?

Imagine o método:

```java
public AlunoResponseDto findById(Integer id)
```

Internamente ele chama:

```java
alunoRepository.findById(id);
```

Em um teste unitário não queremos acessar um banco real.

Com Mockito:

```text
AlunoRepository

↓

Mock

↓

Retorna exatamente o que o teste precisa
```

---

# Dependência

Em projetos Spring Boot:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

O Mockito já está incluído.

---

# Principais anotações

## @Mock

Cria um objeto simulado.

```java
@Mock
private AlunoRepository alunoRepository;
```

---

## @InjectMocks

Cria a classe que será testada e injeta os mocks automaticamente.

```java
@InjectMocks
private AlunoService alunoService;
```

---

## @ExtendWith

Habilita o Mockito no JUnit 5.

```java
@ExtendWith(MockitoExtension.class)
class AlunoServiceTest {

}
```

---

# Estrutura básica

```java
@ExtendWith(MockitoExtension.class)
class AlunoServiceTest {

    @Mock
    private AlunoRepository alunoRepository;

    @InjectMocks
    private AlunoService alunoService;

}
```

---

# Simulando um retorno

Método:

```java
alunoRepository.findById(1);
```

Teste:

```java
when(alunoRepository.findById(1))
        .thenReturn(Optional.of(aluno));
```

Sempre que esse método for chamado, retornará o objeto informado.

---

# Simulando exceções

```java
when(alunoRepository.findById(99))
        .thenThrow(new ResourceNotFoundException("Aluno não encontrado"));
```

Muito utilizado para testar cenários de erro.

---

# Verificando chamadas

Exemplo:

```java
verify(alunoRepository).save(aluno);
```

Verifica se o método foi executado.

---

Verificar quantidade:

```java
verify(alunoRepository, times(1))
        .save(aluno);
```

---

Nunca chamado:

```java
verify(alunoRepository, never())
        .delete(any());
```

---

# Matchers

Permitem aceitar qualquer valor.

Exemplo:

```java
any()
```

```java
anyInt()
```

```java
anyString()
```

Uso:

```java
when(alunoRepository.findById(anyInt()))
        .thenReturn(Optional.of(aluno));
```

---

# Exemplo completo

```java
@Test
void deveBuscarAlunoPorId() {

    // Arrange
    Aluno aluno = new Aluno();
    aluno.setId(1);

    when(alunoRepository.findById(1))
            .thenReturn(Optional.of(aluno));

    // Act
    AlunoResponseDto response = alunoService.findById(1);

    // Assert
    assertNotNull(response);

    verify(alunoRepository).findById(1);
}
```

---

# Testando exceções

```java
@Test
void deveLancarExcecaoQuandoAlunoNaoExistir() {

    when(alunoRepository.findById(99))
            .thenReturn(Optional.empty());

    assertThrows(
            ResourceNotFoundException.class,
            () -> alunoService.findById(99)
    );
}
```

---

# Quando usar Mockito?

Utilize Mockito para testar:

- Services.
- Regras de negócio.
- Validações.
- Fluxos de decisão.

Evite utilizá-lo para testar:

- Banco de dados.
- JPA.
- Controllers completos.
- Integração entre componentes.

---

# Erros comuns

- Esquecer `@ExtendWith(MockitoExtension.class)`.
- Criar mocks desnecessários.
- Testar o comportamento do Mockito em vez da regra de negócio.
- Não verificar cenários de erro.
- Usar banco real em testes unitários.

---

# Boas práticas

- Criar mocks apenas das dependências.
- Testar um comportamento por método.
- Utilizar `verify()` quando fizer sentido.
- Utilizar `when().thenReturn()` para controlar os retornos.
- Manter os testes simples e legíveis.

---

# Resumo

Mockito permite testar classes isoladamente, simulando o comportamento de suas dependências.

Fluxo:

```text
Service

        ↓

Repository (Mock)

        ↓

Resultado controlado pelo teste
```

Anotações principais:

```java
@Mock

@InjectMocks

@ExtendWith(MockitoExtension.class)
```

Métodos mais utilizados:

```java
when()

thenReturn()

thenThrow()

verify()

times()

never()

any()
```

Mockito é a principal ferramenta para escrever testes unitários de regras de negócio em aplicações Spring Boot.