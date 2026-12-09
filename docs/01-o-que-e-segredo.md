# O que é um segredo

Na programação, segredo é qualquer informação que dá acesso a um sistema ou serviço. Quem tem o segredo consegue entrar como se fosse você ou como se fosse a Proton.

## Chave de API

É um código que identifica o seu projeto quando ele conversa com um serviço externo, como uma API de mapas, de pagamento ou de envio de e-mails. O serviço usa a chave para saber quem está fazendo o pedido e para quem mandar a conta.

## Senha

É a senha do banco de dados, do e-mail que o sistema usa para enviar mensagens ou de um painel de administração. Com ela, dá para ler, alterar e apagar dados.

## Token

Funciona como uma senha, mas normalmente é gerado pelo próprio serviço e tem prazo de validade ou permissões limitadas. Um token de acesso do GitHub, por exemplo, deixa um programa agir na sua conta.

## Por que não podem ir para o GitHub

Um repositório público pode ser lido por qualquer pessoa, e existem robôs que varrem o GitHub o tempo todo atrás de chaves. Uma chave que vaza pode ser usada em poucos minutos para gerar cobranças, copiar dados ou derrubar um sistema.

Repositório privado também não é lugar de segredo. Ele pode virar público um dia, e todo mundo que tem acesso ao código passa a ter acesso à chave.

Por isso, o valor do segredo nunca fica escrito no código. Isto aqui é o que não fazer:

```js
const chaveApi = "sua_chave_aqui"; // errado: a chave fica salva no repositório
```

Na próxima página você vê onde guardar esses valores: [Usando o arquivo .env](02-usando-env.md).
