# Comandos Para Pendrive

No Linux Mint há várias formas simples de descobrir o que está ocupando espaço numa pendrive. Vou mostrar as melhores, do jeito mais prático possível.

# Ver espaço usado e livre rapidamente

Abra o terminal e digite:

```bash
Comando
df -h
```
Vai aparecer algo parecido:
```bash
Filesystem      Size  Used Avail Use%
/dev/sdb1        32G   20G   12G  63%
```
- Size = tamanho total
- Used = espaço usado
- Avail = espaço livre

A pendrive geralmente aparece como:
- /dev/sdb1
- /media/seu_usuario/NOME_DA_PENDRIVE

# Descobrir exatamente quais pastas ocupam mais espaço

Esse é o melhor método.

Primeiro entre na pendrive:

```bash
cd /media/$USER/NOME_DA_PENDRIVE
```

### Exemplo

```bash
cd /media/fernando/KINGSTON
```
---
Depois execute:

```bash
du -h --max-depth=1
```
