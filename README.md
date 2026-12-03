# Antigravity User Config (`~/.gemini`)

Репозиторий для синхронизации глобальных правил и пользовательских скиллов Antigravity между компьютерами.

## Что синхронизируется

В [.gitignore](.gitignore) включён строгий allowlist: по умолчанию игнорируется всё, а в Git попадают только:

- `GEMINI.md` — глобальные инструкции агента
- `README.md`, `.gitignore`, `.gitmodules` — документация и конфигурация репозитория
- `config/skills/` — локальные скиллы и одиночные скилл-сабмодули
- `config/vendor/` — внешние мультискилл-репозитории (подключены как сабмодули)
- `config/skills.json` — подключение нужных скиллов из `config/vendor/`

Локальные токены, настройки, кэш, логи и история диалогов (`oauth_creds.json`, `google_accounts.json`, `mcp_oauth_tokens.json`, `config.json`, `mcp_config.json`, `antigravity/`) **не отслеживаются**.

---

## Установленные скиллы и источники

| Скилл | Автор / источник | Способ подключения | Назначение |
| :--- | :--- | :--- | :--- |
| `humanizer` | [blader/humanizer](https://github.com/blader/humanizer) | Submodule: `config/skills/humanizer` | Удаление штампов AI-письма из текстов |
| `naming` | [glacierphonk/naming](https://github.com/glacierphonk/naming) | Submodule: `config/skills/naming` | Брендинг и нейминг продуктов, CLI, пакетов |
| `no-ai-slop` | [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) | Submodule: `config/vendor/no-ai-slop` (`skills.json`) | Поиск и чистка паттернов «AI-слопа» |
| `security-audit` | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Submodule: `config/vendor/security-audit-skill` (`skills.json`) | Аудит безопасности кода и архитектуры |
| `ponytail`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`, `ponytail-help`, `ponytail-review` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Submodule: `config/vendor/ponytail` (`skills.json`) | Профилактика оверинжиниринга (YAGNI), ревью и аудит |
| `skill-creator`, `frontend-design` | [anthropics/skills](https://github.com/anthropics/skills) | Submodule: `config/vendor/anthropics-skills` (`skills.json`, `include_only`) | Создание/оценка скиллов и дизайн интерфейсов |
| `seo-optimization` | [Hack23/homepage](https://github.com/Hack23/homepage/blob/master/.github/skills/quality/seo-optimization/SKILL.md) | Файл: `config/skills/seo-optimization/SKILL.md` *(репо ~829 МБ)* | Техническое SEO, Schema.org, hreflang |
| `turnstile-spin` | Cloudflare ([developers.cloudflare.com/turnstile/spin](https://developers.cloudflare.com/turnstile/spin)) | Файл: `config/skills/turnstile-spin/SKILL.md` | Интеграция Cloudflare Turnstile в проект |
| `i-have-adhd` | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | Submodule: `config/vendor/i-have-adhd` (`skills.json`) | Структурирование ответов ИИ для читателей с СДВГ (без воды, шаг за шагом) |

> [!NOTE]
> В `config/skills.json` используются относительные пути от `config/` (например, `vendor/ponytail/skills`), чтобы конфигурация одинаково работала на Windows, macOS и Linux.

---

## Шпаргалка по использованию

### 1. Развернуть на новом компьютере

Если в `~/.gemini` уже есть локальные файлы Antigravity (после первого входа в аккаунт):

```powershell
# 1. Инициализировать Git в ~/.gemini и привязать remote
cd ~/.gemini
git init -b main
git remote add origin <URL_ВАШЕГО_РЕПО>
git fetch origin

# 2. Если на новом ПК уже есть стандартный GEMINI.md, переименуйте его перед checkout:
# mv GEMINI.md GEMINI.md.bak

# 3. Подтянуть файлы и все сабмодули
git checkout -b main origin/main
git submodule update --init --recursive
```

### 2. Обычная синхронизация между ПК

Получить свои изменения и обновления сабмодулей:
```powershell
git -C ~/.gemini pull --recurse-submodules
```

Зафиксировать и отправить свои правки (`GEMINI.md`, локальные скиллы, ссылки на сабмодули):
```powershell
git -C ~/.gemini status
git -C ~/.gemini add <файлы>
git -C ~/.gemini commit -m "chore: update skills/rules"
git -C ~/.gemini push
```

### 3. Обновить чужие скиллы из upstream

```powershell
# Скачать последние коммиты во всех сабмодулях
git -C ~/.gemini submodule update --remote

# Посмотреть, что поменялось, и зафиксировать новые версии
git -C ~/.gemini diff --submodule
git -C ~/.gemini add .
git -C ~/.gemini commit -m "chore: update skill submodules"
```

### 4. Подключить новый скилл

- **Одиночный скилл** (`SKILL.md` лежит в корне чужого репо):
  ```powershell
  git -C ~/.gemini submodule add <URL_РЕПО> config/skills/<skill-name>
  ```
- **Мультискилл-репозиторий** (скиллы лежат внутри `skills/<name>/SKILL.md`):
  1. Добавить сабмодуль в `config/vendor/<repo-name>`:
     ```powershell
     git -C ~/.gemini submodule add <URL_РЕПО> config/vendor/<repo-name>
     ```
  2. Добавить запись в `config/skills.json` (при желании ограничить список через `include_only`):
     ```json
     {
       "path": "vendor/<repo-name>/skills",
       "include_only": ["needed-skill"]
     }
     ```
- **Один файл из огромного репо:** скачать `SKILL.md` в `config/skills/<skill-name>/SKILL.md` и закоммитить как обычный файл.
