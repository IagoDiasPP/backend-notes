# Introdução ao Git

**Objetivo:** Entender o que é Git, o que é GitHub e como eles trabalham juntos no desenvolvimento de software.

---

## O que é?

O **Git** é um sistema de controle de versão distribuído, criado para registrar e gerenciar alterações em arquivos ao longo do tempo.

Ele permite acompanhar o histórico do projeto, recuperar versões anteriores, trabalhar em equipe e manter um desenvolvimento organizado.

O **GitHub** é uma plataforma que hospeda repositórios Git na nuvem, permitindo armazenar, compartilhar e colaborar em projetos.

Resumindo:

- **Git** → ferramenta que controla as versões do projeto.
- **GitHub** → plataforma onde os repositórios Git podem ser armazenados e compartilhados.

---

## Quando utilizar?

Utilize Git sempre que desenvolver um projeto, seja ele pessoal ou em equipe.

O Git permite:

- Salvar o histórico completo do projeto.
- Recuperar versões anteriores.
- Trabalhar em diferentes funcionalidades sem perder código.
- Colaborar com outros desenvolvedores.
- Publicar projetos no GitHub para portfólio.

---

## Conceitos importantes

### Repositório (Repository)

É a pasta do projeto controlada pelo Git.

Ela contém todo o histórico das alterações realizadas.

---

### Repositório Local

É o projeto armazenado no seu computador.

Você pode criar commits, testar funcionalidades e desenvolver normalmente sem precisar de internet.

---

### Repositório Remoto

É uma cópia do projeto hospedada em uma plataforma como o GitHub.

Serve para:

- fazer backup do projeto;
- compartilhar código;
- colaborar com outros desenvolvedores.

---

### Commit

Um commit representa um "salvamento" do projeto.

Cada commit registra exatamente como o projeto estava naquele momento.

Boas mensagens de commit facilitam o entendimento do histórico.

Exemplo:

```text
feat: adiciona autenticação JWT

fix: corrige validação de login

docs: atualiza documentação
```

---

### Push

Envia os commits do repositório local para o repositório remoto.

Ou seja:

Computador → GitHub

---

### Pull

Baixa alterações do repositório remoto para o computador.

Ou seja:

GitHub → Computador

---

## Fluxo básico

Durante o desenvolvimento, normalmente seguimos este fluxo:

```text
Editar arquivos
        ↓
git add
        ↓
git commit
        ↓
git push
        ↓
GitHub
```

---

## Erros comuns

- Trabalhar sem utilizar Git.
- Fazer apenas um commit ao final do projeto.
- Criar mensagens de commit pouco descritivas.
- Esquecer de enviar as alterações para o GitHub (`git push`).
- Publicar arquivos com senhas ou informações sensíveis.

---

## Boas práticas

- Fazer commits pequenos e frequentes.
- Escrever mensagens de commit claras.
- Utilizar `.gitignore` para evitar arquivos desnecessários.
- Manter o repositório remoto sempre atualizado.
- Organizar o histórico do projeto.

---

## Resumo

O Git é responsável por controlar o histórico de um projeto.

O GitHub é uma plataforma para armazenar e compartilhar repositórios Git.

Juntos, eles permitem desenvolver aplicações de forma organizada, segura e colaborativa.