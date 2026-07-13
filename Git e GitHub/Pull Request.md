# Pull Request

**Objetivo:** Entender o que é uma Pull Request, quando utilizar e como ela ajuda na revisão e integração de código em projetos.

---

## O que é?

Uma Pull Request (PR) é uma solicitação para juntar as alterações de uma branch em outra.

Normalmente é utilizada para enviar uma funcionalidade desenvolvida em uma branch para a branch principal do projeto.

Fluxo:

```text
Criar branch

      ↓

Desenvolver funcionalidade

      ↓

Commit

      ↓

Push

      ↓

Pull Request

      ↓

Revisão

      ↓

Merge na main
```

---

## Quando utilizar?

Utilize Pull Requests quando:

- Trabalhar em equipe.
- Precisar revisar código antes de juntar alterações.
- Quiser manter a qualidade do projeto.
- Desenvolver novas funcionalidades separadamente.

Em projetos pessoais, também é uma boa prática utilizar PRs para simular um ambiente profissional.

---

## Como criar uma Pull Request

Fluxo básico:

1. Criar uma branch:

```bash
git switch -c feature/login
```

2. Desenvolver a funcionalidade.

3. Criar commits:

```bash
git commit -m "feat: adiciona login com JWT"
```

4. Enviar a branch:

```bash
git push -u origin feature/login
```

5. No GitHub:
- Abrir a opção de criar Pull Request.
- Escolher a branch de destino.
- Descrever as alterações.
- Solicitar revisão.

---

## Exemplo

Alteração:

```text
Criar autenticação JWT
```

Branch:

```text
feature/jwt
```

Depois do desenvolvimento:

```text
feature/jwt

        ↓

Pull Request

        ↓

main
```

---

## Revisão de código

Antes do merge, a equipe pode analisar:

- Organização do código.
- Possíveis erros.
- Padrões utilizados.
- Segurança.
- Testes.
- Documentação.

Exemplos de comentários:

```text
"Esse método poderia ser extraído para um service."

"Esse valor deveria vir de uma variável de ambiente."
```

---

## Merge

O merge une as alterações da branch com a branch de destino.

Exemplo:

```text
feature/login

        +

main

        ↓

main atualizada
```

Depois do merge, a branch pode ser removida.

---

## Erros comuns

- Fazer merge sem revisar alterações.
- Criar PR com muitas mudanças diferentes.
- Não descrever o objetivo da alteração.
- Misturar várias funcionalidades na mesma branch.

---

## Boas práticas

- Criar uma PR por funcionalidade.
- Escrever uma descrição clara.
- Manter PRs pequenas quando possível.
- Revisar código antes do merge.
- Utilizar branches com nomes descritivos.

---

## Resumo

Uma Pull Request é uma etapa de revisão antes de integrar alterações ao projeto principal.

O fluxo profissional fica:

```text
Branch

↓

Commit

↓

Push

↓

Pull Request

↓

Review

↓

Merge
```

Ela ajuda a manter qualidade, organização e segurança no desenvolvimento.