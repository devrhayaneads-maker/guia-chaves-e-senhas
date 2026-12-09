# Guia de Chaves e Senhas

Documentação técnica da Proton sobre como lidar com chaves de API, senhas e tokens nos nossos projetos.

## Objetivo

Ajudar os membros da Proton a guardar segredos do jeito certo, para que nenhuma chave de API ou senha acabe publicada no GitHub.

## O que tem aqui

São páginas curtas, com exemplos, explicando o que é um segredo, onde guardar esses valores no projeto, como evitar que eles entrem nos commits e o que fazer se algum vazar. Na pasta exemplo tem um modelo de .env.example para você copiar nos seus projetos.

## Estrutura do repositório

```
guia-chaves-e-senhas/
├── docs/
│   ├── 01-o-que-e-segredo.md
│   ├── 02-usando-env.md
│   ├── 03-gitignore.md
│   └── 04-vazou-e-agora.md
├── exemplo/
│   └── .env.example
├── .gitignore
└── README.md
```

## Sumário

1. [O que é um segredo](docs/01-o-que-e-segredo.md): chave de API, senha e token (comece por aqui)
2. [Usando o arquivo .env](docs/02-usando-env.md)
3. [Ignorando o .env com o .gitignore](docs/03-gitignore.md)
4. [Vazou uma chave. E agora?](docs/04-vazou-e-agora.md)

## Como usar a documentação

O melhor é ler as páginas na ordem do sumário. Elas são rápidas e cada uma termina com o link para a próxima.

Se você está começando um projeto agora, use a página 03 como checklist: crie o .gitignore antes do primeiro commit e copie o .env.example da pasta exemplo.

## Como colaborar

Para corrigir alguma coisa ou adicionar uma página, atualize a main e crie uma branch nova:

```bash
git checkout main
git pull
git checkout -b docs/nome-da-mudanca
```

Faça commits pequenos, no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/), em português e sem acento. Por exemplo: "docs: adiciona pagina sobre tokens do GitHub" ou "fix: corrige link quebrado no sumario".

Quando terminar, envie a branch:

```bash
git push -u origin docs/nome-da-mudanca
```

Depois abra um Pull Request para a main contando o que mudou e por quê, e espere alguém da equipe revisar antes do merge.

Nos exemplos, use só valores falsos, como sua_chave_aqui. Nunca coloque uma chave de verdade, nem para testar.
