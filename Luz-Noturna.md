# Comandos Para Modo noturno no Linux Usando RedShift

Para usuários do Linux Mate, ele não vem com um sistema ou configuração para luz noturna.
Existe uma ferramenta chamada "**Redshift**", Permite ativar Luz noturna no Linux (Mate).

## Como Ativar Luz Noturna

- Passo 1: Abrir o terminal 
- Passo 2: Executar:

```bash
redshift -O 3000
``` 

E assim já está ativo

No terminal pode aparecer algo como

```bash
Could not connect to wayland display, exiting.
Falhou ao iniciar o método de ajuste wayland. 
A tentar o próximo método...
A usar o método 'randr'.
```
É muito normal.

## Valores 

- 2000
- 2500
- 3000
- 3500
- 4000

Podes usar cada um desses valores

Exemplo: 

```bash
redshift -O 4000
```

## Como Desativar Luz Noturna

No terminal:

```bash
 redshift -x
```

*Comando testado no Linux Mint 22.2 Zara 64 bits Mate 1.26.2*

By: Fernando B Sebastião.