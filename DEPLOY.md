# Como publicar a apresentação (link compartilhável)

Siga **uma** das opções abaixo para gerar um link que outras pessoas possam abrir no navegador.

---

## Opção 1: Netlify Drop (mais simples)

1. Acesse: **https://app.netlify.com/drop**
2. Crie uma conta gratuita (ou faça login) se solicitado
3. **Arraste** a pasta inteira do projeto (`reveal.js`) para a área de upload
4. Em alguns segundos, o Netlify mostrará um link como: `https://nome-aleatorio-123.netlify.app`
5. **Copie o link** e compartilhe com quem precisa

---

## Opção 2: Surge (via terminal)

1. Abra o terminal/prompt na pasta do projeto:
   ```bash
   cd C:\Users\ICF\Documents\reveal.js
   ```

2. Execute:
   ```bash
   npx surge . --domain qualiteit-apresentacao.surge.sh
   ```

3. Na primeira vez, crie uma conta gratuita (e-mail e senha)
4. O link será algo como: `https://qualiteit-apresentacao.surge.sh`

---

## Opção 3: GitHub Pages (se usar GitHub)

1. Crie um repositório no GitHub e faça o push do projeto
2. Em **Settings → Pages**, escolha o branch **main** e a pasta **root**
3. Salve: em alguns minutos o link será `https://seu-usuario.github.io/nome-do-repo/`

---

## Aviso importante

A apresentação contém chamadas à API do Azure DevOps com dados de autenticação (PAT). Se você publicar em um site público, qualquer pessoa com o link poderá ver o código-fonte. Para maior segurança, considere usar uma **PAT de leitura** com escopo limitado e rotacioná-la periodicamente.
