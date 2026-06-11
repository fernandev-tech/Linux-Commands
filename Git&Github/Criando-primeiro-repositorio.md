# Criando Primeiro Repositório 

Este Documento apresenta como criar um repositório git em uma pasta e mandar a pasta e todos os seus arquivos ao github passo apasso.

## PASSO 1 — Criar a pasta

### Criando Pasta Manualmente
Ir me documentos ou pc ou a pasta principal do computador, e criá-la manualmente. 

### Criando Pelo Terminal

No terminal, digita:

```bash
mkdir nome-da-pasta
```

#### Entrando na Pasta

Entrar nela:

```bash
cd nome-da-pasta
```

## Passo 2 - Inicializar Git

```bash
git init
```
## PASSO 3 — Adicionar arquivos

```bash
git add .
```
## PASSO 4 — Criar commit

```bash
git commit -m "Escreva aqui um comentário básico sobre a pasta ou o projeto"
```

## PASSO 5 — Criar repositório no GitHub

Vai em:

GitHub (Isto é,na sua conta Github)

Depois:

- Selecione:

```bash
New repository
```
- Escreva o nome do repostório

```bash
nome-do-repositorio
```

**IMPORTANTE:**

NÃO marcar README

Porque já tens localmente.

Depois:

```bash
Create repository
```

## PASSO 6 — Conectar ao GitHub

após criar um novo repositório no github:

O GitHub vai mostrar um link.

Exemplo:

```bash
git remote add origin https://github.com/nome-de-usuario/nome-do-repositorio.git
```

Copie o link e cole no termnal.

## PASSO 7 — Renomear branch

```bash
git branch -M main
```

### PASSO 8 — Enviar para GitHub

```bash
git push -u origin main
```
Após executar este comando, por ser a primeira vez, se estiver a usar linux, o git pede para inserir o **username da sua conta github e a sua senha**

**NOTA**

Preencha o campo com o teu username manualmente sem problemas.

Mas ao inserir a senha, o git não vai aceitar digitar a senha manualmente por motivos de segurança.

A solução para isso é usar token. Ou seja com o teu username, o github vai gerar um token que normalmente expira a um tempo limitado.

### Pensa assim
**Senha normal**

Serve para:

- entrar no site
- login no navegador

**Token**

Serve para:

git push
- terminal
- aplicações externas

### Por que isso é mais seguro?

Porque o token pode:

expirar
ser apagado
ter permissões limitadas

Enquanto tua senha principal controla toda tua conta.

#### Vai em 

GitHub Tokens

#### Clica:

```bash
Generate new token
```

Depois:

```
Generate new token (classic)
```
#### Em "Note"

Escreve:

Linux Mint

Só para identificar.

#### Expiration

Escolhe:

```
90 days
```

ou:

```
No expiration
```
