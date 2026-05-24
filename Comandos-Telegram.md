# Comandos Telegram

Todos os comandos são enviados no chat/grupo configurado em `TELEGRAM_CHAT_ID`, pelo utilizador `TELEGRAM_USER_ID`.

## Estado

| Comando | Descrição |
|---|---|
| `/status` | Uptime, load, RAM, IP público de WAN e WAN2, rota default |

## MAC — allowlist / blocklist

| Comando | Descrição |
|---|---|
| `/adiciona_mac` | Inicia fluxo para autorizar um MAC (allowlist + nft). Pede MAC e depois a `SECRET`. Sem reserva DHCP estática. |
| `/bloqueia_mac` | Inicia fluxo para bloquear um MAC (blocklist + DROP na bridge). Pede MAC e `SECRET`. Remove da allowlist se estiver. |
| `/nao_autorizados` | Lista todos os dispositivos visíveis no ARP que não estão na allowlist |
| `/cancelar` | Cancela o fluxo conversacional em curso |

### Alerta de MAC desconhecido

Quando o monitor detecta um MAC não autorizado, envia automaticamente:

```
Novo(s) MAC fora da allowlist.
Responder em 10 min (senão vai para a blocklist):
• aa:bb:cc:dd:ee:ff

/bloqueio_sim aa:bb:cc:dd:ee:ff
/bloqueio_nao aa:bb:cc:dd:ee:ff
```

| Comando | Efeito |
|---|---|
| `/bloqueio_sim aa:bb:cc:dd:ee:ff` | Confirma bloqueio imediato do MAC |
| `/bloqueio_nao aa:bb:cc:dd:ee:ff` | Ignora o alerta neste ciclo (MAC não bloqueado por agora) |

Sem resposta em `BLOCK_PROMPT_SECS` (padrão 10 min) → MAC vai automaticamente para a blocklist.

## Checagens de rede

Todos correm em background e enviam o resultado via Telegram.

| Comando | Descrição |
|---|---|
| `/checks` | Executa todas as checagens (WAN, failover, IP, MAC, SSH, scan, DDoS, portas, velocidade) |
| `/check_rede` | WAN up/down, failover, IP público wan/wan2, MACs desconhecidos |
| `/check_ssh` | Tentativas SSH falhadas no log da última hora |
| `/check_scan` | Eventos `MONITOR_DROP` no último minuto (possível scan interno) |
| `/check_ddos` | Diagnóstico de conexões (nf_conntrack, netstat/ss) |
| `/check_portas` | Pico de eventos `MONITOR_DROP` na mesma porta no último minuto |
| `/check_velocidade` | Speedtest netperf com bind ao IP de cada WAN (download + upload) |

## Sistema

| Comando | Descrição |
|---|---|
| `/restart` | Reinicia o serviço monitor (procd sobe automaticamente) |
| `/logs` | Mostra as últimas 20 linhas de `monitor.log` e 10 de `telegram_audit.log` |

## Ajuda

| Comando | Descrição |
|---|---|
| `/help` ou `/ajuda` ou `/start` | Mostra a lista de todos os comandos |

## Fluxos conversacionais

Alguns comandos iniciam um fluxo multi-passo. O bot fica à espera da próxima mensagem:

```
/adiciona_mac
  → bot pede o MAC (aa:bb:cc:dd:ee:ff)
  → bot pede a SECRET
  → MAC adicionado à allowlist + nft reaplicado

/bloqueia_mac
  → bot pede o MAC
  → bot pede a SECRET
  → MAC adicionado à blocklist + removido da allowlist + nft reaplicado
```

Usa `/cancelar` a qualquer momento para sair do fluxo.
