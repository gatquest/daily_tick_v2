# daily_tick

Утренний план и вечерний факт по TickTick, сравнение и вывод от GPT по командам в Telegram.

## Конфиг (файл .env)

Создайте файл **.env** в корне проекта:

```env
TELEGRAM_BOT_TOKEN=...
TELEGRAM_OWNER_ID=658652135
TICKTICK_ACCESS_TOKEN=...
TICKTICK_V2_TOKEN=...
OPENAI_API_KEY=...
OPENAI_BASE_URL=https://api.proxyapi.ru/openai/v1
```

- `TELEGRAM_BOT_TOKEN` — токен бота (BotFather)
- `TELEGRAM_OWNER_ID` — ваш Telegram user_id (только вы можете вызывать команды)
- `TICKTICK_ACCESS_TOKEN` — OAuth access token Open API v1 (для запланированных на день)
- `TICKTICK_V2_TOKEN` — cookie `t` с ticktick.com (для выполненных за день, команда /evening)
- `OPENAI_API_KEY` — ключ для GPT (proxyapi.ru)
- `OPENAI_BASE_URL` — необязательно, по умолчанию `https://api.proxyapi.ru/openai/v1`

## Запуск

### Через Docker Compose (рекомендуется)

```bash
# в корне проекта, рядом с .env
docker compose up -d
```

Данные сохраняются в папку `data/` на хосте (см. volume в `docker-compose.yml`).

### Локально

```bash
pip install -r requirements.txt
python bot.py
```

Для расписания (напоминание в 11:20) уже включено: `python-telegram-bot[job-queue]` в requirements.

## Команды в Telegram

- **/morning** — получить запланированные на сегодня задачи (API v1) и сохранить в `data/planned_YYYY-MM-DD.json`
- **/evening** — получить выполненные за сегодня и сохранить в `data/completed_YYYY-MM-DD.json` (нужен скрипт `ticktickv2/get_completed_v2.py`, см. ниже)
- **/day** — загрузить план и факт за сегодня, сравнить, отправить сводку в GPT и прислать ответ в чат

**Расписание:** каждый день в **11:20 (GMT+3)** бот присылает напоминание запланировать день и отправить /morning.

Порядок: утром (после напоминания или по себе) отправить `/morning`, вечером `/evening`, затем `/day` для вывода по дню.

После `/day` в `data/` сохраняются:
- `comparison_YYYY-MM-DD.json` — результат сравнения (кто сделан, кто нет, со сдвигом);
- `summary_YYYY-MM-DD.txt` — текст, который уходит в GPT (сводка по дню);
- `gpt_reply_YYYY-MM-DD.txt` — ответ модели.

## Команда /evening и ticktickv2

Команда **/evening** вызывает внешний скрипт `ticktickv2/get_completed_v2.py` (из старого родительского проекта). Если он у вас есть — положите папку **ticktickv2** (с `get_completed_v2.py`) в корень этого проекта. Если папки нет, /evening будет выдавать ошибку «Скрипт не найден»; /morning и /day при этом работают.
