# Passo a passo para subir o projeto no GitHub

## Pré-requisitos

- [Git](https://git-scm.com/download/win) instalado no computador
- Conta no [GitHub](https://github.com)

---

## Passo 1: Criar o repositório no GitHub

1. Acesse **https://github.com** e faça login
2. Clique no botão **+** (canto superior direito) → **New repository**
3. preencha:
   - **Repository name:** `qualiteit-apresentacao` (ou outro nome)
   - **Description:** (opcional) "Apresentação Quali IT - Métricas e Dashboards"
   - **Public** ou **Private**
   - **Não** marque "Add a README file" (o projeto já tem arquivos)
4. Clique em **Create repository**

---

## Passo 2: Abrir o terminal na pasta do projeto

1. Abra o **PowerShell** ou **Prompt de Comando**
2. Navegue até a pasta do projeto:
   ```bash
   cd C:\Users\ICF\Documents\reveal.js
   ```

---

## Passo 3: Inicializar o Git (se ainda não estiver)

Execute:

```bash
git init
```

*(Se aparecer "Reinitialized" ou "already exists", ignore — o Git já está configurado.)*

---

## Passo 4: Criar o arquivo .gitignore (se não existir)

Verifique se existe `.gitignore`. Se quiser ignorar `node_modules` e arquivos temporários, inclua:

```
node_modules/
.DS_Store
*.log
```

---

## Passo 5: Adicionar os arquivos

```bash
git add .
```

---

## Passo 6: Fazer o primeiro commit

```bash
git commit -m "Quali IT - Apresentação finalizada"
```

---

## Passo 7: Conectar ao repositório do GitHub

Substitua `SEU_USUARIO` e `NOME_DO_REPO` pelos valores do seu repositório:

```bash
git remote add origin https://github.com/SEU_USUARIO/NOME_DO_REPO.git
```

**Exemplo:**
```bash
git remote add origin https://github.com/joaosilva/qualiteit-apresentacao.git
```

Se o comando `remote add` disser que já existe, corrija:

```bash
git remote set-url origin https://github.com/SEU_USUARIO/NOME_DO_REPO.git
```

---

## Passo 8: Enviar o código para o GitHub

```bash
git branch -M main
git push -u origin main
```

O Git pedirá seu usuário e senha. Use:
- **Usuário:** seu e-mail ou nome de usuário do GitHub
- **Senha:** um **Personal Access Token** (PAT), não a senha normal do GitHub

### Como criar um Personal Access Token (PAT)

1. GitHub → **Settings** → **Developer settings** → **Personal access tokens**
2. Clique em **Generate new token (classic)**
3. Dê um nome (ex: "Quali IT apresentação")
4. Marque o escopo **repo**
5. Clique em **Generate token**
6. **Copie o token** e use-o como senha no `git push`

---

## Resumo dos comandos

```bash
cd C:\Users\ICF\Documents\reveal.js
git init
git add .
git commit -m "Quali IT - Apresentação finalizada"
git remote add origin https://github.com/SEU_USUARIO/NOME_DO_REPO.git
git branch -M main
git push -u origin main
```

---

## Atualizações futuras

Quando alterar o projeto e quiser enviar as mudanças:

```bash
git add .
git commit -m "Descrição da alteração"
git push
```
