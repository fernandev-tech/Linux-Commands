# Criando uma Rede MAN Entre O Instituto Politécnico Privado "O Pensador do Futuro I E O Instituto Politécnico Privado "O Pensador do Futuro II

Nesta documentação, apresento os passos e as configurações que tive que seguir para poder simular uma rede MAN no Cisco Paket Tracer.

## Como ativar a conexão entre o Switch e o Router
- PASSO 1 — CLICA NO ROUTER
- PASSO 2 — VAI EM CLI
- PASSO 3 — RESPONDER “NO”

Se aparecer:

```bash
Would you like to enter the initial configuration dialog?
```
Digita:

```bash
no
```

e pressiona Enter.

- PASSO 4 — ENTRAR NO MODO PRIVILEGIADO

Quando aparecer:

```bash
Router>
```

digita:

```bash
enable
```

- PASSO 5 — ENTRAR EM CONFIGURAÇÃO

```bash
configure terminal
```
- PASSO 6 — ENTRAR NA INTERFACE

```bash
interface gig0/0
```

PASSO 7 — LIGAR A PORTA

Agora o comando MAIS IMPORTANTE:

```bash
no shutdown
```

### O QUE DEVE ACONTECER

Vai aparecer algo parecido:
```
Interface GigabitEthernet0/0 changed state to up
```
ou:

```
Line protocol changed state to up
```

