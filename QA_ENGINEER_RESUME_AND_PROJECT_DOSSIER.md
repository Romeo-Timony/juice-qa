# Проектное досье и материалы для резюме QA / SDET / QAOps инженера

> Назначение документа: Комплексное резюме-досье (Project Case Study) для составления и обогащения резюме инженера по автоматизации тестирования (AQA / SDET / QA Lead / QAOps).  
> GitHub-репозиторий проекта: [https://github.com/Romeo-Timony/juice-qa](https://github.com/Romeo-Timony/juice-qa)  
> Целевое приложение (SUT): [OWASP Juice Shop](https://github.com/juice-shop/juice-shop)  
> Роль: Lead Automation QA / SDET / QAOps Architect  

---

## 1. Краткое описание проекта (Elevator Pitch для резюме)

Проектирование и сквозное внедрение автономной экосистемы обеспечения качества нового поколения (Autonomous QA & QAOps Ecosystem) для высоконагруженной e-commerce платформы OWASP Juice Shop.  
Комплекс объединяет:
1. Фреймворк автоматизации тестирования на Python 3.12 (Pytest + Playwright + Requests + Pydantic v2 + Allure);
2. Событийно-ориентированную оркестрацию на n8n и Python Daemon;
3. AI-агентов и платформы оценки качества ИИ: DeepEval G-Eval (Gemini 2.5 Flash) для семантического аудита тест-дизайна (Groundedness, Coverage), KnowledgeBaseRAG + Ragas для обогащения требований реальным контекстом кодовой базы (Context Precision, Context Recall, Faithfulness, Answer Relevancy) и Promptfoo для автоматизированного бенчмаркинга и регрессионного тестирования системных промптов (v1.0_baseline vs v2.0_enterprise);
4. Промышленный контур QAOps с 6 архитектурными швами (Seams 1-6): контрактный контроль (INVEST), идемпотентность, персистентный Circuit Breaker, человеко-машинный контроль (HITL) и телеметрия со сквозным расчетом Release Quality Index (RQI);
5. CI/CD в GitHub Actions с параллельным запуском, записью видео-скринкастов (WebM), публикацией отчетов Allure на GitHub Pages и мгновенными оповещениями команды в Telegram.

---

## 2. Описание тестируемого приложения (System Under Test)

OWASP Juice Shop - сложная распределенная одностраничная платформа (SPA) для электронной коммерции:
- Frontend: Angular 21, TypeScript, RxJS, Angular Material (M3), компонентная архитектура, SPA hash-routing, HTTP Interceptors (JWT Bearer injection, error handling);
- Backend: Node.js (LTS v24), Express 4.x REST API, Socket.io (двусторонние WebSocket-уведомления и чат-бот JuiceBot);
- Базы данных: SQLite3 + Sequelize ORM (реляционные данные: пользователи, корзины, заказы, адреса, платежи), MarsDB (in-memory NoSQL хранилище для отзывов и чатов);
- Безопасность и авторизация: Stateless JWT (jsonwebtoken), bcrypt хэширование, 2FA/TOTP аутентификация.

### Основные тестируемые бизнес-домены:
1. Идентификация и безопасность: Регистрация, логин (JWT), смена и сброс паролей с секретными вопросами, 2FA, редактирование профиля и загрузка аватаров (multipart/form-data и URL);
2. Каталог и витрина: Полнотекстовый поиск, динамическая фильтрация, карточки товаров, древовидные отзывы с лайками;
3. Корзина и чекаут: Мультитоварные корзины, динамический расчет стоимости доставки, валидация платежных карт, генерация PDF-инвойсов;
4. Клиентский сервис: Форма обратной связи с CAPTCHA, оформление рекламаций с вложениями, чат-бот;
5. Безопасность (Security Testing): Предотвращение регресса уязвимостей (SQLi, IDOR, XSS, Broken Object Level Auth).

---

## 3. Архитектура тестового фреймворка и QAOps-контура

```text
                                  +-------------------------------------------------------------+
                                  |                 Jira Cloud (Backlog / User Stories)         |
                                  +------------------------------+------------------------------+
                                                                 | Webhook: Ready for QA
                                                                 v
+-----------------------------------------------------------------------------------------------+
|                       ОРКЕСТРАЦИЯ И AI ТЕСТ-ДИЗАЙН (n8n + Gemini Flash)                      |
|                                                                                               |
|  [Seam 1: DoR Gate]           --> [Seam 2: Semantic Test Design]  --> [Qase TMS Sync]         |
|  - Валидация INVEST (Pydantic)    - Генерация кейсов по AC            - Двусторонний синк     |
|  - Авто-пауза при дефекте ТЗ      - LLM-as-a-Judge (G-Eval)           - Управление сьютами    |
+------------------------------------------------+----------------------------------------------+
                                                 |
                                                 v
+-----------------------------------------------------------------------------------------------+
|                     ИЗОЛИРОВАННАЯ ГЕНЕРАЦИЯ И СТАТИЧЕСКИЙ АУДИТ (Python Daemon)               |
|                                                                                               |
|  [Git Worktree Isolation]     --> [Seam 3: Static Code Gate]      --> [Seam 4: Resilience]    |
|  - Ветка qa/<issue-key>           - AST-парсер + Ruff linter          - SQLite транзакции     |
|  - Изоляция окружения             - Docker collect-only (--net none)  - Circuit Breaker       |
+------------------------------------------------+----------------------------------------------+
                                                 |
                                                 v
+-----------------------------------------------------------------------------------------------+
|                        ВЕРИФИКАЦИЯ, ПРОГОН И CI/CD (GitHub Actions)                           |
|                                                                                               |
|  [Seam 5: HITL Gate 2]        --> [CI/CD Execution & Allure]      --> [Seam 6: Observability] |
|  - Evidence Pack в Jira           - Playwright UI + Requests API      - Маскирование PII      |
|  - Аппрув лида перед слиянием     - WebM видео + cURL шаги            - Release Quality Index |
|                                   - Live Allure на GitHub Pages       - Итоговый вердикт      |
+-----------------------------------------------------------------------------------------------+
```

### Ключевые компоненты решения:
1. E2E UI Автоматизация (Playwright):
   - Реализован классический паттерн Page Object Model (POM): `BasePage`, `LoginPage`, `RegisterPage`, `ProfilePage`, `ChangePasswordPage`;
   - Надежные стратегии ожидания (`wait_for_selector`, `expect(locator).to_be_visible()`) без жестких `time.sleep()`;
   - Автоматический перехват скриншотов при падениях и запись полного видео прогона в формате WebM с прикреплением к Allure.
2. Backend API Автоматизация (Requests + Pydantic v2):
   - Клиент `JuiceShopApiClient` с поддержкой сохранения сессий, Bearer-токенов, multipart-загрузок;
   - Автоматическое формирование cURL команд для каждого запроса прямо в шагах Allure (упрощает мгновенное ручное воспроизведение багов разработчиками);
   - Валидация схем ответов API через строгие Pydantic v2 модели (`UserRegistrationResponse`, `LoginResponse`, `AddressResponse`).
3. Двусторонняя интеграция с Qase TMS (`sync_qase_tests.py`, `qase_lifecycle_sync.py`):
   - AST-анализатор кодовой базы: сканирует декораторы `@pytest.mark.qase(id=...)` и сопоставляет с тест-планами в Qase TMS;
   - Автоматическое обнаружение расхождений (Drift Detection) и обновление статусов тестов (`Automated` / `To-be-automated`);
   - Генерация отчетов покрытия в формате Markdown и прикрепление к Jira.
4. Контур QAOps: 6 Архитектурных Швов (Industrial Seams):
   - Seam 1 (DoR Gate): Проверка контракта User Story по критериям INVEST (Independent, Negotiable, Valuable, Estimable, Small, Testable). При неполноте требований задача автоматически блокируется меткой `qa-paused` без допуска в спринт.
   - Seam 2 (Semantic Design Gate + RAG/Ragas + Promptfoo + DeepEval): Обогащение Acceptance Criteria через гибридный поиск KnowledgeBaseRAG (BM25 + TF-IDF) по спецификациям, Pydantic-контрактам и Page Objects; верификация контекста по 4 метрикам Ragas (Context Precision, Context Recall, Faithfulness, Answer Relevancy, порог >= 0.80); проверка версий системных промптов через Promptfoo (Pass Rate 100%); оценка сгенерированных кейсов AI-судьей DeepEval G-Eval на предмет привязки к требованиям (Groundedness >= 0.90) и полноты покрытия (Coverage >= 0.85) с автоматическим отсевом галлюцинаций.
   - Seam 3 (Static Code Gate): Валидация синтаксического дерева через `ast.parse`, проверка линтером Ruff (блокирующие ошибки E9, F82), проверка сбора через `pytest --collect-only` в изолированном Docker-контейнере без доступа в сеть (`--network none`).
   - Seam 4 (Idempotency & External Resilience): Гарантия ровно одного выполнения мутаций (Jira, Qase, Git push) через SQLite `BEGIN IMMEDIATE` транзакции (ключи `SHA-256(scope + args)`). Персистентный Circuit Breaker (CLOSED/OPEN/HALF_OPEN), повторные попытки с экспоненциальным Backoff и полным джиттером, Outbox-паттерн с CLI-реплеем.
   - Seam 5 (Human-in-the-Loop Quality Gate 2): Сборка структурированного Evidence Pack в комментарии Jira (метрики LLM-Judge, AST, Ruff, Allure-вложения, ссылка на трейс). Автоматический переход к слиянию только после аппрува инженера (`ok` / эмодзи).
   - Seam 6 (Observability & Release Decision Engine): Трейсинг выполнения с автоматическим маскированием секретов (JWT, пароли, email, токены). Расчет Release Quality Index (RQI) от 0 до 100 баллов на основе взвешенных метрик и вынесение жесткого вердикта: GO или NO-GO.
5. Telegram Bot Notifier (`scripts/telegram_notifier.py`):
   - Строгий конечный автомат состояний уведомлений;
   - Информирование о статусе прохождения DoR, готовности тестов к ревью, старте пайплайна GitHub Actions и финальном вердикте релиза.

---

## 4. Достигнутые результаты, метрики качества и датасеты

### 4.1. Верифицированные метрики (Release Quality Index & AI EvalOps)

| Метрика | Порог / Цель | Факт (`JS-40` / `JS-41` / `JS-42`) | Как измеряется | Бизнес-эффект |
| :--- | :---: | :---: | :--- | :--- |
| Schema Compliance Rate (DoR Gate) | `= 100%` | **`100%`** | Pydantic v2 валидация в Seam 1 | Полное исключение задач с неполными требованиями из разработки |
| Test Design Integrity | `>= 90%` | **`100%`** | DeepEval G-Eval + детерминированный аудит тегов | 0 галлюцинированных или оторванных от требований тест-кейсов |
| DeepEval Groundedness / Coverage | `>= 70%` / `>= 80%` | **`96.7–100%` / `100%`** | DeepEval `GEval` (`qaops/judge.py`) | 100% покрытие AC (позитив, негатив, BVA, OWASP) с опорой на контекст |
| Ragas RAG Harmonic Score (4 метрики) | `>= 80%` | **`94.7–98.7%` / `96.4%` / `98.3%`** | Context Precision, Context Recall, Faithfulness, Answer Relevancy | Точное извлечение селекторов Page Objects, эндпоинтов API и Pydantic-контрактов |
| Promptfoo Regression Benchmark | `= 100%` | **`100% (8/8)`**, `84.8% -> 95.2%` (`+10.4 п.п.`) | Автосравнение промптов `v1.0_baseline` vs `v2.0_enterprise` | Защита от регрессии промптов в 4 доменах (DoR, Test Design, Code Review, Delta) |
| Syntax & Collect Validity | `= 100%` | **`100%`** | AST parse + Ruff + Docker изолированный collect | Предотвращение поломки CI/CD из-за синтаксических ошибок в сгенерированном коде |
| Idempotency Leaks | `= 0` | **`0`** | SQLite `qaops_idempotency` audit | Исключение дублирования тикетов, веток, пушей и прогонов |
| Recovery Rate (External Outages) | `>= 85%` | **`>= 88%`** | Статистика Circuit Breaker и Outbox | Бесперебойная работа при сбоях внешних API (Jira/Qase/Gemini) |
| Release Quality Index (RQI) | `GO` (`0–100`) | **`99.3` / `98.5` / `98.9`** (`GO`) | Модуль `qaops.metrics` (5 Hard Gates + 2 Advisory + 7 AI Eval) | Объективное математическое решение о допуске релиза в прод (`GO / NO-GO`) |
| Время полного прогона тестов | `< 3 мин` | `3.93s` API / `102.83s` UI / `114.43s` E2E | Параллельное исполнение в CI/CD | Быстрый Time-to-Feedback для инженеров |
| Автономное покрытие самой платформы | `100% pass` | **`73 теста` (`17 unit + 56 qaops`)** | Pytest в `tests/unit/` и `tests/qaops/` (`25.87s`) | Стабильность и предсказуемость самого тестового фреймворка без живого SUT |

### 4.2. Используемые датасеты и управление тестовыми данными (Datasets & TDM)

| Датасет | Источник в репозитории | Назначение и объем |
| :--- | :--- | :--- |
| **Seeded Personas** | `data/users.py`, `conftest.py` | 3 эталонные роли (`admin@juice-sh.op`, `jim@juice-sh.op` с `$100`, `bender@juice-sh.op` с `$0`) + SQLite откат балансов `isolate_wallet_state` |
| **Dynamic UUID4 Entities** | `tests/backend/`, `tests/frontend/`, `tests/api/` | Изолированные email вида `test_<uuid8>@juice-sh.op` (0 конфликтов `409` при параллельных прогонах) |
| **RAG Knowledge Corpus** | `qaops/rag.py` | **86 чанков** по 3 доменам: спецификации Confluence/Jira (`docs/`), контракты Pydantic/OpenAPI (`schemas/`, `qaops/`), код `pages/` и `api/` |
| **Promptfoo Golden Matrix** | `prompts/promptfooconfig.yaml` | **8 эталонных сценариев** (`PF-01..PF-08`) для `JS-40..42` + негативные антипаттерны (`JS-BAD-DOR`, `time.sleep(5)`) |
| **WireMock & OpenAPI Cache** | `wiremock/mappings/`, `wiremock/__files/openapi_spec.json` | Герметичные стабы SUT/Jira/Telegram, локальный кэш OpenAPI 3.0 и сценарии Fault Injection (`429/503`) |
| **Qase TMS Deduplication Set** | `scripts/qase_deduplicate_evaluator.py` | Тест-сьюты `JS-39` с 4-уровневой дедупликацией (нормализация, API-сигнатура, UI-контекст, Jaccard `>= 85%`) |

---

## 5. Готовые формулировки для резюме (Bullet Points)

### Вариант 1: Для позиции Senior Automation QA Engineer / SDET
- Спроектировал и с нуля внедрил модульный фреймворк автоматизации тестирования на Python 3.12 (Pytest, Playwright, Requests, Pydantic v2, Allure) для SPA-приложения OWASP Juice Shop (Angular 21 / Node.js Express).
- Разработал библиотеку Page Object Model (POM) для Playwright с автоматическим перехватом видеозаписей прогонов (WebM) и скриншотов при падениях.
- Создал REST API клиент с автоматическим формированием cURL-команд в отчетах Allure и валидацией контрактов через схемы Pydantic v2.
- Настроил двустороннюю синхронизацию тестов с Qase TMS через AST-парсер кодовой базы, сократив расхождения документации и кода (Test Drift) до 0%.
- Интегрировал сквозной пайплайн в GitHub Actions с параллельным запуском, публикацией интерактивных отчетов Allure на GitHub Pages и нотификациями в Telegram.

### Вариант 2: Для позиции QA Lead / QAOps Architect
- Разработал архитектуру автономного контура обеспечения качества QAOps на базе 6 контрольных швов (Seams 1-6), снизив время подготовки тестового покрытия на 70%.
- Внедрил автоматический DoR Gate (Seam 1) на базе Pydantic-контрактов для аудита пользовательских историй в Jira Cloud по критериям INVEST.
- Развернул подсистему семантического тест-дизайна с использованием гибридного поиска KnowledgeBaseRAG + Ragas (Context Precision/Recall >= 0.95), регрессионного бенчмаркинга промптов Promptfoo (100% Pass Rate на 4 доменах) и LLM-as-a-Judge DeepEval G-Eval (Gemini Flash, Groundedness >= 90%, Coverage >= 85%).
- Спроектировал подсистему отказоустойчивости и идемпотентности (Seam 4): транзакции SQLite `BEGIN IMMEDIATE`, Circuit Breaker, Exponential Jitter Backoff и Outbox-паттерн, гарантировавшие 0 утечек дублирующих операций.
- Разработал модуль расчета индекса качества релиза (Release Quality Index, RQI 0-100) с жесткими гейтами (Hard Gates) для автоматического принятия решения GO / NO-GO перед релизом.
- Настроил процесс Human-in-the-Loop (Gate 2) с автоматической генерацией Evidence Pack в Jira и аппрувом слияния веток через Git Worktree.

---

## 6. Технологический стек и ключевые навыки (Skills Matrix)

| Категория | Технологии и инструменты |
| :--- | :--- |
| Языки программирования | Python 3.12, TypeScript, JavaScript, SQL (SQLite3), Bash/PowerShell |
| Фреймворки автоматизации | Pytest, Playwright (Sync/Async), Requests, Pydantic v2 |
| Архитектурные паттерны | Page Object Model (POM), Circuit Breaker, Outbox Pattern, Idempotency Guard, AST Analysis |
| Тестовая отчетность и TMS | Allure Report, Qase TMS (REST API & Webhooks), Allure Steps & cURL attachments, WebM screencasting |
| CI/CD и DevOps | GitHub Actions, Git Worktree, Docker (`python:3.12-slim`), GitHub Pages, ngrok/Cloudflare Tunnels |
| Оркестрация и автоматизация процессов | n8n (Webhooks, Node workflow logic), Atlassian Jira Cloud (REST API, Webhooks, JQL, Transitions) |
| AI в тестировании (AI in QA & EvalOps) | Gemini 2.5 Flash, DeepEval (G-Eval Groundedness & Coverage), KnowledgeBaseRAG + Ragas (Context Precision, Context Recall, Faithfulness, Answer Relevancy), Promptfoo (Prompt Versioning & Regression Benchmarks), LLM-as-a-Judge |
| Наблюдаемость и телеметрия | Langfuse Tracing, PII Sanitization, SQLite WAL storage, p95 latency tracking, Release Quality Index (RQI) |
| Мессенджеры и алертинг | Telegram Bot API, линейные стейт-машины уведомлений |

---

## 7. Вопросы для собеседования и готовые ответы на базе проекта

<details>
<summary><b>1. Как вы решали проблему нестабильности (flaky-тестов) в UI?</b></summary>

- В фреймворке Playwright исключены любые статические ожидания (`time.sleep`).
- Использованы умные авто-ожидания Playwright (`expect(locator).to_be_visible()`) и явные ожидания завершения сетевых запросов (`page.wait_for_response()`) при динамической загрузке данных в Angular SPA.
- Реализована запись видео каждого теста: при локализации проблемы инженер изучает не только лог ошибки, но и посекундный видео-скринкаст WebM, прикрепленный к Allure.
</details>

<details>
<summary><b>2. Как была обеспечена идемпотентность и защита от повторных срабатываний вебхуков?</b></summary>

- Внедрен модуль `qaops/idempotency.py`. Каждая мутирующая операция (создание коммита, пуш в Git, перевод статуса в Jira, синхронизация с Qase) заворачивается в контекстный менеджер `idempotent(scope, key)`.
- Ключ операции вычисляется как SHA-256 от параметров. В SQLite базе транзакцией `BEGIN IMMEDIATE` фиксируется статус `IN_FLIGHT`. При повторном вебхуке второй процесс либо блокируется, либо получает закэшированный результат завершенной операции. При зависании предусмотрен 10-минутный TTL.
</details>

<details>
<summary><b>3. Как вы гарантировали качество сгенерированных AI автотестов перед их запуском?</b></summary>

- Реализован трехуровневый шлюз:
  1. Семантический шлюз (Seam 2): LLM-as-a-Judge оценивает соответствие критериям приемки (Groundedness >= 90%).
  2. Статический шлюз (Seam 3): Файл проверяется через абстрактное синтаксическое дерево `ast.parse()` и линтер Ruff (E9, F82).
  3. Изолированный запуск (Seam 3): `pytest --collect-only` запускается в песочнице Docker без доступа к сети. Только после этого код отправляется на согласование человеку (Gate 2 HITL).
</details>
