# Instalação

## Pré-requisitos

O router precisa de ter instalado:

```sh
opkg update
opkg install curl jsonfilter
```

> `netperf` é instalado automaticamente como dependência do pacote `monitor`.  
> `nft` (nftables) já vem incluído no OpenWrt — necessário para o NAC por MAC.

## 1. Descarregar o .ipk

Vai à [página de Releases](https://github.com/Nanzitos/bot-monitor-openwrt/releases/latest) e copia o link do ficheiro `monitor_*.ipk`.

No router:

```sh
cd /tmp
wget https://github.com/Nanzitos/bot-monitor-openwrt/releases/download/vX.Y.Z/monitor.ipk
opkg install monitor.ipk
```

Ou transfere o ficheiro para o router via `scp`:

```sh
scp monitor.ipk root@192.168.1.1:/tmp/
ssh root@192.168.1.1 "opkg install /tmp/monitor.ipk"
```

## 2. Configurar

Edita `/etc/monitor/config.env`:

```sh
vi /etc/monitor/config.env
```

Preenche no mínimo:

```sh
TELEGRAM_TOKEN="123456:ABC..."   # token do bot (@BotFather)
TELEGRAM_CHAT_ID="987654321"     # ID do chat/grupo
TELEGRAM_USER_ID="987654321"     # ID do utilizador autorizado
SECRET="uma-senha-segura"        # confirmação de acções críticas
```

Ver a página [Configuração](Configuracao) para todas as opções.

## 3. Activar e iniciar o serviço

```sh
/etc/init.d/monitor enable
/etc/init.d/monitor start
```

O serviço é gerido pelo **procd** — reinicia automaticamente se o processo cair.

## 4. Verificar

```sh
# Ver se o processo está a correr:
ps | grep monitor-bot | grep -v grep

# Ver logs:
logread | grep monitor

# Testar o bot: envia /status no Telegram
```

## Actualização

```sh
opkg install monitor_*.ipk   # sobrescreve a versão anterior
/etc/init.d/monitor restart
```

O `config.env` é marcado como `conffile` — o opkg **não o sobrescreve** numa actualização.

## Remoção

```sh
opkg remove monitor
# Remove também as entradas do cron adicionadas pelo pacote.
```
