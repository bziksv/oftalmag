# oftalmag.ru

Сайт на **1C-Bitrix** — интернет-магазин офтальмологического оборудования.

Полная документация: **[docs/PROJECT.md](docs/PROJECT.md)**

## Быстрый старт

| | |
|---|---|
| GitHub | https://github.com/bziksv/oftalmag |
| Prod сейчас | `ssh almamed` → `/var/www/oftalmag_ru_usr/data/www/oftalmag.ru` |
| Новый сервер | SSH `217.28.220.186` (`oftalmag-new`), сайт `185.43.7.44`, тот же path |
| Локально | http://127.0.0.1:8087/ |

```bash
# локальная разработка
cp .local/db.env.example .local/db.env
./scripts/setup-local-db.sh --background
./scripts/start-dev.sh

# деплой (push всегда после правок; prod — только по запросу)
git push origin main
# ./scripts/deploy-prod.sh   # когда попросите выкатить
```

Git root = **эта папка** (как на сервере). `bitrix/modules/` — в git.
