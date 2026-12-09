# Ignorando o .env com o .gitignore

O .gitignore é um arquivo na raiz do projeto com a lista do que o Git deve ignorar. O que estiver nessa lista não aparece no git status e não entra nos commits.

## Como ignorar o .env

Abra o .gitignore (ou crie, se ainda não existir) e coloque:

```
.env
.env.*
!.env.example
```

A primeira linha ignora o .env. A segunda pega as variações, como .env.local e .env.production. A terceira, com o ponto de exclamação na frente, abre uma exceção para o .env.example, que precisa ir para o repositório.

O ideal é fazer isso antes do primeiro commit do projeto, antes mesmo de criar o .env.

## Como conferir

Rode:

```bash
git status
```

O .env não pode aparecer na lista de arquivos. Para ter certeza de que ele está sendo ignorado, e não só esquecido, rode:

```bash
git status --ignored
```

Ele tem que aparecer na parte "Ignored files".

## Cuidado: se o .env já foi commitado

O .gitignore só funciona para arquivos que o Git ainda não acompanha. Se o .env já entrou em algum commit, colocar ele no .gitignore não resolve: o Git continua acompanhando o arquivo e mandando cada alteração.

Nesse caso, tire o arquivo do controle do Git sem apagar do seu computador:

```bash
git rm --cached .env
git commit -m "chore: remove .env do repositorio"
```

Isso resolve dali para frente, mas a chave continua guardada nos commits antigos. Se esse commit já foi enviado para o GitHub, trate a chave como vazada e troque por uma nova.
