# Encontro 01 — Git e GitHub para quem está começando

Este material é um primeiro contato com **Git** (controle de versão no seu computador) e **GitHub** (um lugar na internet para guardar e compartilhar o projeto). A ideia é ir devagar e com uma imagem mental simples.

---

## A analogia: mesa, caixa e etiqueta

Imagine o seu projeto assim:

| Na vida real | No Git |
|--------------|--------|
| **Mesa de trabalho** | Pasta do projeto no disco: arquivos que você cria e edita agora |
| **Caixa de envio aberta** | *Área de preparação* (staging): só o que você **escolhe** entra aqui |
| **Fechar a caixa e colar uma etiqueta** | **Commit**: você “fecha” um pacote com uma **mensagem** que descreve o que mudou |
| **Histórico no seu computador** | Commits guardados **localmente** — a “linha do tempo” do projeto |
| **Depósito na internet (GitHub)** | **Repositório remoto**: cópia do projeto acessível online |

**`git add`** — Você pega itens da **mesa** e coloca na **caixa aberta**. O que não entrou na caixa não vai no próximo “fechamento”.

**`git commit`** — Você **fecha a caixa**, cola uma **etiqueta** (a mensagem com `-m "..."`) e guarda esse pacote no **seu histórico local**. A partir daí, aquele conjunto de mudanças fica registrado como um passo da história do projeto.

**`git push`** — Você **envia** para o GitHub os commits que ainda não estavam lá (como levar caixas fechadas até o depósito).

Fluxo resumido:

```text
Mesa (arquivos no disco)
  → git add (coloca na caixa)
  → git commit (fecha a caixa e cola a etiqueta)
  → git push (manda as caixas para o GitHub)
```

```mermaid
flowchart LR
  mesa["Mesa de trabalho"]
  caixa["Caixa aberta staging"]
  fechada["Commit com etiqueta"]
  remoto["GitHub remoto"]

  mesa -->|"git add"| caixa
  caixa -->|"git commit"| fechada
  fechada -->|"git push"| remoto
```

---

## Objetivo deste encontro

1. Criar um **repositório** no GitHub (pela interface do site).
2. No seu computador, preparar um projeto com Git e **subir o primeiro arquivo** (por exemplo, um `README.md`).

Sugestão de ordem: crie o repositório vazio no GitHub; depois siga os comandos abaixo na pasta do projeto no seu computador.

---

## Comandos, com a analogia

Substitua `USUARIO` e `NOME-DO-REPO` pelo seu usuário e pelo nome do repositório no GitHub.  
A URL costuma ser a que o próprio GitHub mostra (SSH ou HTTPS).

### `git init`

**Analogia:** começar o “sistema de caixas e etiquetas” **nesta pasta**.

**Quando:** primeira vez que você usa Git nesse projeto, na pasta que será a raiz do repositório.

```bash
git init
```

### `git status`

**Analogia:** olhar a **mesa** e a **caixa aberta** — o que mudou, o que já está pronto para “fechar”, o que ainda não foi commitado.

```bash
git status
```

### `git add`

**Analogia:** escolher o que sai da **mesa** e vai para a **caixa aberta** antes de fechar com `commit`.

- Tudo que estiver na pasta atual (e subpastas) de uma vez:

  ```bash
  git add .
  ```

  Útil no começo; em projetos maiores, às vezes é melhor adicionar **arquivo por arquivo** para não mandar coisa errada para a caixa.

- Um arquivo específico:

  ```bash
  git add README.md
  ```

- Tudo dentro de uma pasta:

  ```bash
  git add nome-da-pasta/
  ```

### `git commit`

**Analogia:** **fechar a caixa** e colar a **etiqueta** (`-m "mensagem"`). Use mensagens curtas e claras, no presente ou no passado, no idioma que preferir.

```bash
git commit -m "Adiciona README principal do projeto"
```

Se o Git pedir nome e e-mail na primeira vez, configure com as instruções que ele mostrar (`git config`).

### `git remote add origin`

**Analogia:** anotar o **endereço do depósito** no GitHub para o seu Git saber **para onde enviar** (`push`).

```bash
git remote add origin git@github.com:USUARIO/NOME-DO-REPO.git
```

(Se você usar HTTPS, a URL será parecida com `https://github.com/USUARIO/NOME-DO-REPO.git`.)

### `git push`

**Analogia:** **enviar** as caixas já fechadas e etiquetadas para o GitHub.

Na primeira vez neste repositório, o GitHub costuma esperar que você defina o **nome da branch** principal. Muitos repositórios usam `main`:

```bash
git push -u origin main
```

Se o seu repositório usar **`master`** em vez de `main`, troque o nome:

```bash
git push -u origin master
```

Depois da primeira vez com `-u`, em geral basta `git push`.

### `git clone`

**Analogia:** **trazer do depósito** uma cópia completa do projeto **para uma pasta nova** na sua máquina — é outro caminho em relação a `git init` + `remote` (serve quando o repositório **já existe** no GitHub).

```bash
git clone git@github.com:USUARIO/NOME-DO-REPO.git
```

---

## Checklist — você conseguiu?

- [ ] Repositório criado no GitHub.
- [ ] `git init` e pelo menos um `git add` + `git commit` feitos na pasta certa.
- [ ] `git remote add origin` com a URL correta do seu repositório.
- [ ] `git push` executado com sucesso; o arquivo aparece no site do GitHub.
- [ ] (Opcional) Consegui explicar para alguém: o que é “mesa”, “caixa aberta” e “etiqueta” no Git.

Quando esses itens estiverem ok, você já usou o fluxo básico: preparar mudanças, registrar um passo na história e publicar no remoto.
