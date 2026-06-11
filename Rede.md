# Comandos de Rede Linux

Neste arquivo contém comandos úteis de rede para linux.

---

# Verificar IP

## Mostrar IP da máquina

```bash
ip a
```

### O que faz
Mostra os endereços IP e interfaces de rede.

### Quando usar
Quando quiser verificar:
- IP local
- nome das interfaces
- estado da rede

---

# Testar conexão

## Verificar internet com ping

```bash
ping google.com
```

### O que faz
Testa se existe conexão com a internet.

### Dica
Para parar o ping:
```bash
Ctrl + C
```

---

# Reiniciar Rede

## Reiniciar NetworkManager

```bash
sudo systemctl restart NetworkManager
```

### O que faz
Reinicia o serviço de rede do Linux.

### Quando usar
- internet não funciona
- Wi-Fi desapareceu
- rede instável

# Verificar se Sistema deteta a Placa de Rede

## Verificar a Placa de Rede

```bash
lspci | grep -i network
```
### O que faz
Apresenta o nome da placa de rede ou seu modelo

### Exemplo

```bash
02:00.0 Network controller: Qualcomm Atheros QCA9377 802.11ac Wireless Network Adapter (rev 31)
```
**Isso mostra a Placa de Rede e seu modelo**
