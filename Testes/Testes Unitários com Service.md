# Testes Unitários com Service

**Objetivo:** Aprender a testar a camada de Service utilizando JUnit 5 e Mockito, validando regras de negócio sem depender do banco de dados.

---

# O que é?

O teste de Service verifica se as regras de negócio da aplicação estão funcionando corretamente.

Nesse tipo de teste, as dependências (Repository, EmailService, etc.) são simuladas utilizando Mockito.

Exemplo:

```text
AlunoService

      ↓

AlunoRepository (Mock)

      ↓

Sem acessar banco de dados
```

---

# Quando utilizar?

Utilize testes de Service para validar:

- Regras de negócio.
- Validações.
- Exceções.
- Atualizações de dados.
- Exclusões.

Evite testar:

- Controllers.
- Banco de dados.
- Requisições HTTP.

---

# Estrutura básica

Exemplo:

```java
@ExtendWith(MockitoExtension.class)
class AlunoServiceTest {

    @Mock
    private AlunoRepository alunoRepository;

    @Mock
    private AlunoMapper alunoMapper;

    @InjectMocks
    private AlunoService alunoService;

}
```

---

# Exemplo

Imagine o método:

```java
public AlunoResponseDto findById(Integer id)
```

Teste:

```java
@Test
void deveBuscarAlunoPorId() {

    // Arrange
    Aluno aluno = new Aluno();
    aluno.setId(1);

    when(alunoRepository.findById(1))
            .thenReturn(Optional.of(aluno));

    when(alunoMapper.toResponseDto(aluno))
            .thenReturn(new AlunoResponseDto());

    // Act
    AlunoResponseDto response = alunoService.findById(1);

    // Assert
    assertNotNull(response);

    verify(alunoRepository).findById(1);
}
```

---

# Testando exceções

Exemplo:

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

# Cola rápida

### @Mock

Cria um objeto simulado.

Normalmente utilizado para dependências da classe testada.

Exemplo:

```java
@Mock
private AlunoRepository alunoRepository;
```

↓

Não acessa o banco de dados.

---

### @InjectMocks

Cria automaticamente a classe que será testada e injeta os mocks.

Exemplo:

```java
@InjectMocks
private AlunoService alunoService;
```

---

### when().thenReturn()

Define o retorno de um método do mock.

Exemplo:

```java
when(alunoRepository.findById(1))
        .thenReturn(Optional.of(aluno));
```

Pense como uma máquina de refrigerante:

Sempre que apertar o botão, ela entrega o mesmo refrigerante.

---

### verify()

Verifica se determinado método foi chamado.

```java
verify(alunoRepository).save(aluno);
```

---

### assertThrows()

Verifica se uma exceção foi lançada.

```java
assertThrows(
    BadRequestException.class,
    () -> alunoService.create(dto)
);
```

---

# Erros comuns

- Testar o Repository em vez do Service.
- Esquecer de configurar o retorno dos mocks.
- Não testar exceções.
- Criar vários cenários em um único teste.
- Não verificar chamadas importantes com `verify()`.

---

# Boas práticas

- Um teste deve validar apenas um comportamento.
- Utilizar nomes descritivos.
- Organizar o código em Arrange → Act → Assert.
- Testar casos de sucesso e de erro.
- Mockar apenas as dependências da classe testada.

---

# Resumo

Nos testes de Service, apenas a regra de negócio é executada.

Fluxo:

```text
AlunoService

      ↓

Repository (Mock)

      ↓

Resultado controlado pelo teste
```

Ferramentas utilizadas:

- JUnit 5
- Mockito

Esse tipo de teste é rápido, isolado e amplamente utilizado em aplicações Spring Boot.