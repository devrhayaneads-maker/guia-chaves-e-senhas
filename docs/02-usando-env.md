# Usando o arquivo .env

O `.env` é um arquivo de texto que fica na raiz do projeto e guarda os valores sensíveis, um por linha, no formato `NOME=valor`. Ele existe só no seu computador e não vai para o GitHub.

## Como é um .env

```
API_KEY=sua_chave_aqui
DB_USER=seu_usuario_aqui
DB_PASSWORD=sua_senha_aqui
```

## Como usar no código

Em vez de escrever o valor no código, você lê a variável pelo nome. Em Node.js, com o pacote dotenv:

```js
require("dotenv").config();

const chaveApi = process.env.API_KEY;
```

Em Python, com o pacote python-dotenv:

```python
import os
from dotenv import load_dotenv

load_dotenv()
chave_api = os.getenv("API_KEY")
```

Assim o código pode ir para o GitHub tranquilo, porque nele só aparece o nome da variável, nunca o valor.

## Para que serve o .env.example

Se o `.env` não vai para o repositório, como alguém que acabou de entrar no projeto sabe quais variáveis precisa criar? É para isso que existe o `.env.example`: uma cópia do `.env` só com os nomes, sem nenhum valor.

```
API_KEY=
DB_USER=
DB_PASSWORD=
```

O `.env.example` vai para o GitHub. Quem clonar o projeto faz uma cópia dele com o nome `.env` e preenche com os próprios valores:

```bash
cp .env.example .env
```

Tem um modelo pronto na pasta [exemplo](../exemplo/.env.example).

Próxima página: [Ignorando o .env com o .gitignore](03-gitignore.md).
