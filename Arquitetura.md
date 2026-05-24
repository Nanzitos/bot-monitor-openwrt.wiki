# Arquitetura

## Estrutura no router (após instalação)

```
/etc/monitor/
├── config.env          ← configuração (tokens, caminhos, limiares)
├── mac_allowlist       ← MAC autorizados (um por linha)
└── mac_blocklist       ← MAC bloqueados via nft (um por linha)

/etc/init.d/monitor     ← serviço procd

/usr/bin/
├── monitor-bot         ← loop Telegram (long-polling getUpdates)
├── monitor-network     ← checagens de rede (entry-point cron)
├── monitor-apply-mac-acl ← recria regras nftables
└── monitor-clear-logs  ← limpa ficheiros de log

/usr/lib/monitor/
├── configs.sh          ← carrega config.env, define variáveis
├── utils.sh            ← mem_usage_percent, monitor_log
├── telegram.sh         ← send_message, send_message_html, get_updates
├── checks.sh           ← toda a lógica de checagem de rede
├── mac_acl.sh          ← regras nftables para MAC
└── speed_netperf.sh    ← speedtest com netperf por WAN

/var/log/monitor/       ← logs (pode ser tmpfs)
/tmp/monitor/           ← estado temporário (STATE_DIR; limpa no reboot)
```

## Componentes

### monitor-bot

Loop infinito que:
1. Verifica prazos expirados de `/bloqueio_sim|nao` (bloqueio automático)
2. Chama `getUpdates` com long-polling (timeout 25s)
3. Para cada update do chat/user autorizados, chama `handle_command`
4. Guarda o último `update_id` para não reprocessar

Estado conversacional em `$STATE_DIR/telegram_flow_state` — ficheiro com `STEP` e variáveis do fluxo em curso.

### monitor-network

Entry-point para o cron. Aceita um modo como argumento:

| Modo | O que faz |
|---|---|
| `tick` | WAN up/down, failover, IP público wan/wan2, MACs desconhecidos |
| `ssh` | Falhas SSH em logread na última hora |
| `scan` | Eventos MONITOR_DROP no último minuto |
| `daily` | Relatório diário (load, RAM) |
| `ddos` | Heurística conntrack/netstat por IP |
| `portscan` | Pico de porta em MONITOR_DROP |
| `speed` | Velocidade RX/TX no log local (sem Telegram) |
| `speed-notify` | Speedtest netperf com relatório HTML no Telegram |
| `all` | Todos os módulos acima |

### mac_acl.sh — nftables

Recria a tabela `bridge monitor_acl` com hook `forward priority -150`:

1. **Blocklist** — regra DROP por MAC para cada entrada em `mac_blocklist`
2. **Enforce (opcional)** — se `MAC_ENFORCE=1`, cria set `allow_m` com os MAC da allowlist e adiciona regra DROP para tudo o que não esteja no set

### checks.sh — fluxo de detecção de MAC

```
check_mac()
  └── checks_collect_unknown_neighbors()   ← ip neigh + wifi cache + DHCP leases
  └── checks_block_prompt_schedule_from_collect()  ← cria ficheiro pending se MAC novo
  └── checks_log_event("CRITICAL", ...)    ← alerta HTML no Telegram
```

Ficheiros de estado para bloqueio pendente:
- `$STATE_DIR/block_prompt/<mac_slug>` — `STATUS=pending`, `ASKED_AT=<timestamp>`
- `$STATE_DIR/block_prompt_ignore/<mac_slug>` — MAC ignorado neste ciclo

### Serviço procd

```sh
USE_PROCD=1
procd_set_param respawn 3600 5 0
# threshold=3600s, delay=5s, retry=0 (ilimitado)
```

Se `monitor-bot` morrer por qualquer razão, o procd reinicia-o após 5 segundos.

## Fluxo de uma checagem MAC (tick)

```
cron → monitor-network tick
  → checks_tick()
    → checks_build_wifi_cache()         # iw dev + ubus hostapd
    → ip neigh show                     # vizinhos ARP IPv4
    → filtra MAC não na allowlist/blocklist
    → para cada MAC novo:
        cria block_prompt/<slug>
        envia Telegram: "Novo MAC — /bloqueio_sim ou /bloqueio_nao"
    → envia alerta HTML com lista completa

monitor-bot (2s loop)
  → process_block_prompt_deadlines()
    → para cada pending expirado (>600s):
        move para blocklist
        monitor_apply_mac_acl()
        envia "MAC bloqueado automaticamente"
```
