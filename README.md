# Guia de Chaves e Senhas

Documentação técnica da Proton sobre como lidar com chaves de API, senhas e tokens nos nossos projetos.

## Objetivo

Ajudar os membros da Proton a guardar segredos do jeito certo, para que nenhuma chave de API ou senha acabe publicada no GitHub.

## O que tem aqui

Páginas curtas, com exemplos, que explicam o que é um segredo, onde guardar esses valores no projeto, como impedir que eles entrem nos commits e o que fazer se algum vazar. A pasta `exemplo` tem um modelo de `.env.example` para copiar nos seus projetos.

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

1. [O que é um segredo](docs/01-o-que-e-segredo.md)
2. [Usando o arquivo .env](docs/02-usando-env.md)
3. [Ignorando o .env com o .gitignore](docs/03-gitignore.md)
4. [Vazou uma chave. E agora?](docs/04-vazou-e-agora.md)

## Como usar a documentação

Leia as páginas na ordem do sumário. Cada uma leva poucos minutos e termina com o link para a próxima.

Se você vai começar um projeto agora, use a página 03 como checklist: crie o `.gitignore` antes do primeiro commit e copie o `.env.example` da pasta `exemplo`.

## Como colaborar

Quer corrigir alguma coisa ou adicionar uma página? Siga estes passos:

1. Atualize a `main` e crie uma branch para a sua mudança:

   ```bash
   git checkout main
   git pull
   git checkout -b docs/nome-da-mudanca
   ```

2. Faça commits pequenos, no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/), em português e sem acentos:

   ```
   docs: adiciona pagina sobre tokens do GitHub
   fix: corrige link quebrado no sumario
   ```

3. Envie a branch e abra um Pull Request para a `main`, explicando o que mudou e por quê:

   ```bash
   git push -u origin docs/nome-da-mudanca
   ```

4. Espere a revisão de outro membro antes do merge.

Nos exemplos, use só valores obviamente falsos, como `sua_chave_aqui`. Nunca coloque uma chave de verdade, nem para testar.
