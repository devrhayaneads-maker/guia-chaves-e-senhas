# Vazou uma chave. E agora?

Aconteceu: uma chave de API, senha ou token foi parar no GitHub. Não entre em pânico, mas aja rápido. A ordem dos passos importa.

## 1. Revogue a chave na hora

Entre no painel do serviço dono da chave e revogue (ou apague) a chave que vazou. Depois, gere uma nova. Esse é o único passo que realmente resolve, porque a chave antiga para de funcionar.

Faça isso antes de mexer no repositório. Robôs encontram chaves no GitHub em minutos, então cada minuto com a chave ativa é um risco.

## 2. Atualize quem usa a chave

Coloque a chave nova no seu `.env` e em todo lugar que usava a antiga: o `.env` dos colegas, o servidor e a plataforma de deploy. Mande a chave nova por um canal privado, nunca pelo repositório nem por grupo aberto.

## 3. Por que apagar o arquivo não basta

Apagar o `.env` ou fazer um commit tirando a chave do código não resolve. O Git guarda todas as versões, e a chave continua nos commits antigos. Qualquer pessoa consegue ver com:

```bash
git log -p -- .env
```

Por isso a troca da chave vem primeiro. Limpar o histórico é trabalhoso e não adianta nada se a chave antiga continuar funcionando.

## 4. Arrume o repositório

Tire o arquivo do controle do Git e confira o `.gitignore`, como explicado em [Ignorando o .env com o .gitignore](03-gitignore.md):

```bash
git rm --cached .env
git commit -m "chore: remove .env do repositorio"
```

## 5. Confira e avise

Veja no painel do serviço se houve uso estranho no período em que a chave ficou exposta, como cobranças ou acessos fora do comum. Avise o responsável pelo projeto, mesmo que pareça que nada aconteceu.
