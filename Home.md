# Monitor — Documentação

Pacote OpenWrt para monitoramento de rede e automação via Telegram. Corre em produção num router com OpenWrt.

## Páginas

| Página | Descrição |
|---|---|
| [Instalação](Instalacao) | Pré-requisitos, instalação do .ipk, configuração inicial |
| [Configuração](Configuracao) | Todas as variáveis de `config.env` explicadas |
| [Comandos Telegram](Comandos-Telegram) | Referência de todos os comandos do bot |
| [Arquitetura](Arquitetura) | Estrutura de ficheiros, módulos e fluxo do bot |
| [Serviços e Logs](Servicos‐e‐Logs) | Serviços, cron, ficheiros de log e limpeza |
| [Build e CI](Build-e-CI) | Build local (Docker), pipeline GitHub Actions, versionamento |

## Resumo rápido

```
Router OpenWrt
├── /etc/init.d/monitor        ← serviço procd (auto-restart)
├── /etc/monitor/config.env    ← tokens, caminhos, limiares
├── /usr/bin/monitor-bot       ← bot Telegram (loop polling)
├── /usr/bin/monitor-network   ← checagens de rede (cron)
└── /usr/lib/monitor/          ← módulos: checks, mac_acl, telegram, speed
```

O bot responde a comandos no Telegram. As checagens de rede correm pelo cron e enviam alertas automaticamente.
