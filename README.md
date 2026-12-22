[![Егор Казанцев · Веб-сервисы и автоматизация](assets/banner.png)](https://gios0201-ops.github.io/)

<p align="center">
  <a href="https://gios0201-ops.github.io/"><b>Портфолио</b></a> &nbsp;·&nbsp; 
  <a href="https://t.me/KEgor_IT"><b>Написать в Telegram</b></a> &nbsp;·&nbsp; 
  <a href="https://gios0201-ops.github.io/en/">English</a>
</p>

Меня зовут Егор. Я **Python-разработчик**. Создаю веб-сервисы для бизнеса, автоматизирую подготовку отчётов и обработку документов. В разработке использую ИИ-агентов Claude Code и Codex.

Люблю вести проект от идеи до запуска. Сначала разбираюсь, как люди решают задачу сейчас, где тратят время и какие данные приходится перепроверять вручную. Затем собираю прототип и проверяю его на примерах из повседневной работы.

## Избранные проекты

### <img src="assets/data.svg" width="22" alt="">  [Nova BI](https://github.com/gios0201-ops/business-intelligence-platform) · Управленческая отчётность

Руководитель видит, где расходы превысили план, и может перейти от общей суммы к отдельной статье. В разделе «Лимиты» видно, сколько уже потратили и какой бюджет остался. Отчёт за выбранный период можно выгрузить в Excel.

В открытом демо используются данные вымышленной компании за три года. В локальной версии доступны загрузка данных из Excel, проверка ошибок и работа с версиями бюджета.

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `React`

**[Открыть демо](https://nova-bi.novelclout2.chatgpt.site/)** &nbsp;·&nbsp; [Исходный код](https://github.com/gios0201-ops/business-intelligence-platform) &nbsp;·&nbsp; [Сравнение плана и факта](https://github.com/gios0201-ops/business-intelligence-platform/blob/main/backend/app/services/calculations/plan_fact.py)

<details>
<summary>Посмотреть годовой отчёт</summary>

[![Годовой отчёт Nova BI на демонстрационных данных](https://raw.githubusercontent.com/gios0201-ops/business-intelligence-platform/main/docs/dashboard.png)](https://nova-bi.novelclout2.chatgpt.site/)

</details>

### <img src="assets/api.svg" width="22" alt="">  [Private VLM](https://github.com/gios0201-ops/VLM-Private) · Анализ документов с ИИ

Сервис извлекает текст из PDF, распознаёт сканы и отвечает на вопросы по документам. Например, можно загрузить предложение поставщика, уточнить размер аванса и срок гарантии, а затем сравнить условия с другим предложением.

Распознанный текст сохраняется, поэтому при следующем вопросе не приходится заново обрабатывать скан. Для анализа можно использовать локальную модель через Ollama. При желании можно подключить DeepSeek через API.

`Python` `FastAPI` `SQLite` `PyMuPDF` `Ollama`

**[Код и запуск](https://github.com/gios0201-ops/VLM-Private)** &nbsp;·&nbsp; [Обработка документов](https://github.com/gios0201-ops/VLM-Private/blob/main/private_vlm_service/document_worker.py) &nbsp;·&nbsp; [Очередь запросов к модели](https://github.com/gios0201-ops/VLM-Private/blob/main/private_vlm_service/job_worker.py)

<details>
<summary>Проверить извлечение данных на примере поставки</summary>

В репозитории есть [генератор тестовых PDF](https://github.com/gios0201-ops/VLM-Private/blob/main/scripts/generate_demo_pdfs.py). Создайте примеры, откройте в сервисе файл `02_data_extraction.pdf` и задайте вопрос.

> Какой аванс нужно внести, когда оплачивается остаток и сколько действует гарантия?

В исходном документе указан аванс 30%. Оставшиеся 70% оплачиваются после приёмки. Срок гарантии составляет 24 месяца.

</details>

### <img src="assets/ui.svg" width="22" alt="">  [РОСТ 2.0](https://github.com/gios0201-ops/telegram-fitness-mini-app) · Фитнес-приложение в Telegram

[![РОСТ 2.0 — тренировки, питание и прогресс в Telegram](https://raw.githubusercontent.com/gios0201-ops/telegram-fitness-mini-app/main/docs/media/cover.webp)](https://t.me/rost_v2_beta_bot)

РОСТ 2.0 — комплексное фитнес-приложение в Telegram для планирования тренировок, ведения дневника питания и отслеживания физического прогресса. Поддерживает собственные тренировочные программы, импорт из документов и изображений, интерактивную карту мышц, 3D-демонстрацию упражнений и синхронизацию данных между устройствами.

Записи хранятся на устройстве и в облаке Telegram, поэтому отдельный сервер не нужен. Текст на фото программы распознаётся прямо на телефоне. Сейчас приложение в статусе бета.

`TypeScript` `React` `Three.js` `IndexedDB` `Telegram Mini Apps` `tesseract.js` `Playwright`

**[Открыть в Telegram](https://t.me/rost_v2_beta_bot)** &nbsp;·&nbsp; [Веб-версия](https://gios0201-ops.github.io/telegram-fitness-mini-app/v2/) &nbsp;·&nbsp; [Исходный код](https://github.com/gios0201-ops/telegram-fitness-mini-app)

<details>
<summary>Посмотреть экраны приложения</summary>

<p align="center">
  <img src="https://raw.githubusercontent.com/gios0201-ops/telegram-fitness-mini-app/main/docs/media/screens/dark/03-home.webp" width="24%" alt="Главная с тренировкой на сегодня">
  <img src="https://raw.githubusercontent.com/gios0201-ops/telegram-fitness-mini-app/main/docs/media/screens/dark/06-workout.webp" width="24%" alt="Запись подхода во время тренировки">
  <img src="https://raw.githubusercontent.com/gios0201-ops/telegram-fitness-mini-app/main/docs/media/screens/dark/10-technique-3d.webp" width="24%" alt="Техника упражнения в 3D">
  <img src="https://raw.githubusercontent.com/gios0201-ops/telegram-fitness-mini-app/main/docs/media/screens/light/12-progress.webp" width="24%" alt="Графики прогресса">
</p>

</details>

## Технологии и инструменты

| Задача | Инструменты |
| --- | --- |
| Веб-сервисы и интеграции | Python, FastAPI, REST API, HTTPX |
| Хранение данных и отчётность | PostgreSQL, SQLite, SQLAlchemy, Excel, openpyxl |
| Работа с документами и ИИ | PyMuPDF, OCR, Ollama, DeepSeek API |
| Интерфейсы | React, TypeScript, Vite, Telegram Mini Apps, Three.js |
| Разработка с ИИ | Claude Code, Codex |
| Тестирование и запуск | pytest, Playwright, Vitest, Docker Compose, GitHub Actions |

## Обсудить проект

Если команда каждую неделю собирает один и тот же отчёт или вручную переносит данные из документов в таблицы, расскажите, как это устроено сейчас. Разберём, с какого шага лучше начать автоматизацию.

**[Написать в Telegram](https://t.me/KEgor_IT)** &nbsp;·&nbsp; [Описать задачу на сайте](https://gios0201-ops.github.io/)
