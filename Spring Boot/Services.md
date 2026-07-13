# Services

**Objetivo:** Entender a responsabilidade da camada Service e por que ela concentra as regras de negócio da aplicação.

---

# O que é?

O Service é a camada responsável por implementar as regras de negócio da aplicação.

Ele recebe as informações do Controller, realiza validações, executa a lógica necessária, acessa o Repository e devolve o resultado.

Fluxo:

```text
Controller

↓

Service

↓

Repository

↓

Banco de Dados
```

---

# Quando utilizar?

Utilize um Service para:

- Implementar regras de negócio.
- Validar informações.
- Orquestrar chamadas entre Repositories.
- Chamar APIs externas.
- Manipular dados antes de salvar ou retornar.

---

# Como declarar um Service

Utilize a anotação:

```java
@Service
public class AlunoService {

}
```

Ela registra automaticamente a classe como um Bean do Spring.

---

# Exemplo

```java
@Service
@RequiredArgsConstructor
public class AlunoService {

    private final AlunoRepository alunoRepository;

    public AlunoResponseDto findById(Integer id) {

        Aluno aluno = alunoRepository.findById(id)
                .orElseThrow(() ->
                        new ResourceNotFoundException("Aluno não encontrado"));

        return new AlunoResponseDto(
                aluno.getId(),
                aluno.getName(),
                aluno.getEmail()
        );
    }

}
```

---

# O que deve ficar no Service?

Exemplos:

- Verificar se um e-mail já existe.
- Validar regras antes de salvar.
- Atualizar dados.
- Excluir registros.
- Lançar exceções.
- Chamar outros Services.

---

# O que NÃO deve ficar no Service?

- Receber requisições HTTP.
- Criar respostas HTTP.
- Manipular URLs.
- Acessar diretamente informações da requisição.

Essas responsabilidades pertencem ao Controller.

---

# Comunicação com o Repository

Exemplo:

```java
Aluno aluno = alunoRepository.save(aluno);
```

ou

```java
Aluno aluno = alunoRepository.findById(id)
        .orElseThrow(...);
```

---

# Comunicação com o Controller

O Controller apenas delega a execução.

```java
@GetMapping("/{id}")
public ResponseEntity<AlunoResponseDto> findById(
        @PathVariable Integer id) {

    return ResponseEntity.ok(
            alunoService.findById(id)
    );
}
```

---

# Cola rápida

### @Service

Registra a classe como um Bean do Spring.

---

### Responsabilidade

↓

Implementar regras de negócio.

---

### Service pode acessar

- Repository
- Outros Services
- APIs externas

---

### Service NÃO deve

- Receber requisições HTTP.
- Retornar ResponseEntity.
- Conhecer detalhes da API.

---

# Erros comuns

- Colocar regras de negócio no Controller.
- Acessar o Repository diretamente pelo Controller.
- Criar Services muito grandes.
- Misturar lógica de negócio com lógica de apresentação.

---

# Boas práticas

- Um Service deve possuir uma responsabilidade bem definida.
- Centralizar regras de negócio nessa camada.
- Utilizar exceções para regras inválidas.
- Injetar dependências pelo construtor.
- Manter os métodos pequenos e objetivos.

---

# Resumo

O Service é responsável por implementar toda a lógica de negócio da aplicação.

Fluxo:

```text
Controller

↓

Service

↓

Repository

↓

Banco de Dados
```

É a camada onde ficam as validações, regras de negócio e comunicação com os Repositories.