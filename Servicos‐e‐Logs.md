# Serviços e Logs

## Serviços em execução

| Componente | Ficheiro | Função |
|---|---|---|
| **Init (procd)** | `/etc/init.d/monitor` | Aplica regras nft de MAC e sobe o `monitor-bot` com auto-restart |
| **ACL MAC** | `/usr/bin/monitor-apply-mac-acl` | Recria tabela `bridge monitor_acl` (nftables). Chamado no boot e após `/adiciona_mac` / `/bloqueia_mac` |
| **Bot Telegram** | `/usr/bin/monitor-bot` | Loop polling; comandos `/status`, `/adiciona_mac`, `/bloqueia_mac`, `/restart`, `/logs`, etc. |
| **Checagens de rede** | `/usr/bin/monitor-network` | Invocado pelo cron. `network-monitor` é symlink para o mesmo binário |

## Crontab (instalado automaticamente pelo pacote)

| Agendamento | Comando |
|---|---|
| A cada 5 min | `monitor-network tick` — WAN, failover, IP público, MACs |
| A cada 10 min | `monitor-network ssh` — falhas SSH em logread |
| A cada 2 h | `monitor-network scan` — MONITOR_DROP no último minuto |
| Diário 08:00 | `monitor-network daily` — relatório load/RAM |
| A cada 15 min | `monitor-network ddos` — heurística conntrack por IP |
| A cada 15 min | `monitor-network portscan` — pico de porta em MONITOR_DROP |
| A cada 30 min | `monitor-network speed` — velocidade RX/TX no log local |
| Diário 14:00 | `monitor-clear-logs` — limpa ficheiros de log |

Após instalação, se o cron já estiver a correr:

```sh
/etc/init.d/cron reload
```

## Ficheiros de log

Todos em `LOG_DIR` (padrão `/var/log/monitor`, configurável em `config.env`).

| Ficheiro | Origem |
|---|---|
| `monitor.log` | `monitor_log()` — falhas Telegram, eventos internos |
| `telegram_audit.log` | Acções do fluxo Telegram (MAC adicionado, bloqueado, senha incorrecta, restart, etc.) |
| `telegram_send_errors.log` | Falhas ao enviar mensagem HTML |

> ⚠️ Em muitos routers `/var/log` é **tmpfs** — logs grandes consomem RAM. A limpeza diária às 14h evita crescimento indefinido.

## Limpeza manual

```sh
/usr/bin/monitor-clear-logs
```

Remove e recria os três ficheiros de log vazios.

## Comandos úteis no router

```sh
# Estado do serviço:
/etc/init.d/monitor status

# Ver processos:
ps | grep -E 'monitor-bot|monitor-network' | grep -v grep

# Reiniciar:
/etc/init.d/monitor restart

# Ver logs em tempo real:
logread -f | grep -i monitor

# Ver audit log:
cat /var/log/monitor/telegram_audit.log

# Verificar regras nft do monitor:
nft list table bridge monitor_acl
```

## Remoção das entradas do cron

Na desinstalação (`opkg remove monitor`), o `prerm` remove automaticamente as entradas do crontab.

Para remover manualmente:

```sh
grep -v -e monitor-clear-logs -e '/usr/bin/monitor-network' /etc/crontabs/root \
    > /tmp/root.cron && mv /tmp/root.cron /etc/crontabs/root
/etc/init.d/cron reload
```
