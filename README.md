# ALShift — дерево новин

Щодня о 05:30 і 17:30 (Київ) GitHub сам:
1. читає всі стрічки з `collector/sources.json`;
2. чистить дублікати й складає банк новин `data/news/news-РРРР-ММ.csv`;
3. просить АІ згрупувати новини в теми ланцюжка — `data/topics.csv`;
4. оновлює дерево `data/tree-latest.json` (архів — `data/archive/`);
5. надсилає зведення в Telegram.

Дерево відкривається на сторінці GitHub Pages цього репозиторію (`index.html`).

## Налаштування (один раз)
**Settings → Secrets and variables → Actions → New repository secret:**
- `OPENAI_API_KEY` — ключ OpenAI;
- `TELEGRAM_BOT_TOKEN` — токен бота;
- `TELEGRAM_CHAT_ID` — ваш чат.

**Variables** (необов'язково):
- `TREE_URL` — адреса сторінки дерева, щоб посилання було у зведенні.

**Settings → Pages:** Source — *Deploy from a branch*, гілка `main`, папка `/ (root)`.

Ручний запуск: вкладка **Actions → ALShift — збір новин → Run workflow**.

## Джерела
Додати, вимкнути чи змінити стрічку можна у `collector/sources.json` (поле `enabled`).
