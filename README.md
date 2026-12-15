<p align="center">
  <a href="https://github.com/Gruver87/dup-policy-gate">
    <img src="https://raw.githubusercontent.com/Gruver87/Gruver87/main/assets/card-dup-policy-gate.png" alt="dup-policy-gate — Intent policy firewall" width="880" />
  </a>
</p>

# DUP Policy Gate

[![ci](https://github.com/Gruver87/dup-policy-gate/actions/workflows/ci.yml/badge.svg)](https://github.com/Gruver87/dup-policy-gate/actions/workflows/ci.yml)

**Лёгкий fail-closed фильтр намерений (intents) и лимитов риска перед выполнением действий AI-агентом. Проверяет intent — ордера сам не выставляет.**

## Что делает

- Принимает JSON-intent (действие, лимиты, режим).
- Разрешает (`ALLOW`) или отказывает (`REFUSE`) по политике.
- Пишет audit JSONL для разбора.
- Отдаёт те же проверки через MCP (`policy_status`, `policy_check_order`, `policy_check_json`).

Паттерн общий (caps, market-mode blocks). Первый стенд — spot-only контур Market Radar: futures всегда блокируются; live без ключей → refuse (dry_run можно).

## Установка

```bash
python -m pip install -e ".[dev]"
```

## Быстрый старт

```bash
make demo
# Windows: .\scripts\demo_policy.ps1

python -m policy_gate status
python -m policy_gate evaluate --file intent.json --assume-keys no
```

Exit `0` = ALLOW · `1` = REFUSE.

Новичкам: [`docs/START_HERE.md`](docs/START_HERE.md).

## MCP

См. [`mcp.json`](mcp.json).

## Документация

| Doc | Topic |
|-----|--------|
| [`docs/START_HERE.md`](docs/START_HERE.md) | Первый прогон |
| [`docs/CHANGELOG.md`](docs/CHANGELOG.md) | История |

## License

MIT — [`LICENSE`](LICENSE).

Author: **Uladzimir Dabranski (D.U.P.)** · Org: **DUP Labs** · **v0.1.3**
