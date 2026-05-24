# Configuração

Todas as opções estão em `/etc/monitor/config.env` no router.  
O ficheiro não é sobrescrito em actualizações do pacote.

## Obrigatórias

| Variável | Descrição |
|---|---|
| `TELEGRAM_TOKEN` | Token do bot obtido via `@BotFather` |
| `TELEGRAM_CHAT_ID` | ID do chat ou grupo autorizado |
| `TELEGRAM_USER_ID` | ID do utilizador autorizado a enviar comandos |
| `SECRET` | Senha pedida para acções críticas (adicionar/bloquear MAC) |

## Caminhos

| Variável | Padrão | Descrição |
|---|---|---|
| `ALLOWLIST` | `/etc/monitor/mac_allowlist` | MAC autorizados (um por linha) |
| `BLOCKLIST` | `/etc/monitor/mac_blocklist` | MAC bloqueados via nft (um por linha) |
| `LOG_DIR` | `/var/log/monitor` | Directório de logs |
| `STATE_DIR` | `/tmp/monitor` | Estado temporário (limpa no reboot) |

## NAC (controlo de acesso por MAC)

| Variável | Padrão | Descrição |
|---|---|---|
| `LAN_BRIDGE` | `br-lan` | Interface bridge a filtrar (ajustar ao teu router) |
| `MAC_ENFORCE` | `0` | `1` = só MAC da allowlist passam; `0` = só blocklist dá DROP |
| `BLOCK_PROMPT_SECS` | `600` | Segundos para responder `/bloqueio_sim\|nao` antes de bloquear automaticamente |

**Modo `MAC_ENFORCE=0` (padrão):** apenas os MAC na blocklist são bloqueados. Todos os outros passam.  
**Modo `MAC_ENFORCE=1`:** apenas os MAC na allowlist passam. Todos os outros são bloqueados na bridge.

## Limiares de alerta

| Variável | Padrão | Descrição |
|---|---|---|
| `DDOS_MAX_PER_IP` | `200` | Conexões por IP antes de alertar (nf_conntrack) |
| `PORT_SPIKE_MIN` | `15` | Eventos `MONITOR_DROP` na mesma porta/minuto antes de alertar |

## Speedtest (netperf)

| Variável | Padrão | Descrição |
|---|---|---|
| `SPEEDTEST_HOST` | `netperf.bufferbloat.net` | Servidor netperf para o teste de velocidade |
| `SPEEDTEST_DURATION` | `25` | Duração em segundos por direção (download/upload) |
| `SPEEDTEST_STREAMS` | `4` | Streams paralelos por teste |

## Exemplo completo

```sh
TELEGRAM_TOKEN="123456789:AABBcc..."
TELEGRAM_CHAT_ID="-100123456789"
TELEGRAM_USER_ID="987654321"
SECRET="senha-segura-aqui"

ALLOWLIST="/etc/monitor/mac_allowlist"
BLOCKLIST="/etc/monitor/mac_blocklist"
LAN_BRIDGE="br-lan"
MAC_ENFORCE=0
BLOCK_PROMPT_SECS=600

LOG_DIR="/var/log/monitor"
STATE_DIR="/tmp/monitor"

DDOS_MAX_PER_IP=200
PORT_SPIKE_MIN=15

SPEEDTEST_HOST="netperf.bufferbloat.net"
SPEEDTEST_DURATION=25
SPEEDTEST_STREAMS=4
```

## Firewall — marca MONITOR_DROP

O monitor detecta scans internos e picos de porta procurando a marca `MONITOR_DROP` nos logs do kernel. As regras nftables/iptables do router devem logar pacotes DROP com essa marca:

```sh
# Exemplo nftables:
nft add rule inet fw4 forward drop log prefix "MONITOR_DROP "
```
