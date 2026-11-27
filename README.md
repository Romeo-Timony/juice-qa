# Autonomous SDET & QAOps Platform — OWASP Juice Shop
## Инженерный подход к обеспечению качества продукта: фреймворк, датасеты, метрики и AI EvalOps

[![Python 3.12](https://img.shields.io/badge/Python-3.12-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Pytest](https://img.shields.io/badge/Pytest-8.0+-0A9EDC.svg?logo=pytest&logoColor=white)](https://docs.pytest.org/)
[![Playwright](https://img.shields.io/badge/Playwright-1.45+-2EAD33.svg?logo=playwright&logoColor=white)](https://playwright.dev/)
[![Pydantic v2](https://img.shields.io/badge/Pydantic-v2-E92063.svg?logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)
[![WireMock](https://img.shields.io/badge/WireMock-3.9.2-2B2B2B.svg)](https://wiremock.org/)
[![n8n](https://img.shields.io/badge/Orchestrator-n8n-EA4B71.svg?logo=n8n&logoColor=white)](https://n8n.io/)
[![DeepEval](https://img.shields.io/badge/EvalOps-DeepEval_%2B_Ragas_%2B_Promptfoo-8E75B2.svg)](https://docs.confident-ai.com/)
[![Allure 2](https://img.shields.io/badge/Reporting-Allure_2-FF6C37.svg?logo=qameta&logoColor=white)](https://allurereport.org/)
[![RQI](https://img.shields.io/badge/RQI-98.5--99.3%2F100_GO-brightgreen.svg)](#полная-система-метрик-качества-14-метрик-rqi--sdet-kpi)
[![Flaky Tests](https://img.shields.io/badge/Flaky_Tests-0%25-brightgreen.svg)](#датасеты-и-управление-тестовыми-данными-datasets--tdm)
[![Traceability](https://img.shields.io/badge/Traceability-100%25-brightgreen.svg)](#сквозной-цикл-и-6-контрольных-точек-quality-gates)

> **О проекте за 30 секунд (Executive Summary)**  
> Этот репозиторий — не просто набор UI/API-скриптов поверх демо-сайта, а **полноценная SDET-платформа обеспечения качества собственного сервиса**, спроектированная как промышленный продукт.  
> Мы применяем к самому контуру тестирования те же инженерные практики, что и к production-сервису: **SDD + TDD-контракты** (73 автономных unit/QAOps-теста), **строгие Pydantic-схемы**, **изоляцию через WireMock и транзакционный откат БД**, **6 Quality Gates с участием человека (Human-in-the-Loop)**, **RAG + DeepEval + Promptfoo** для контроля AI-агентов и математический **Release Quality Index (RQI)** для объективного решения `GO / NO-GO`.

---

## С чего начать чтение (маршрут по ролям)

| Ваша роль | Время | Куда смотреть в первую очередь |
| :--- | :---: | :--- |
| **HR / Рекрутер / Hiring Manager** | 2 мин | [Scorecard результатов](#верифицированный-scorecard-качества) · [Стек инструментов](#карта-инструментов-sdet--qaops-toolchain) · [Резюме-досье и кейс проекта](./QA_ENGINEER_RESUME_AND_PROJECT_DOSSIER.md) |
| **Tech Lead / QA Lead** | 5 мин | [SDET-подходы](#инженерный-подход-sdet-к-обеспечению-качества) · [14 метрик RQI](#полная-система-метрик-качества-14-метрик-rqi--sdet-kpi) · [Датасеты и TDM](#датасеты-и-управление-тестовыми-данными-datasets--tdm) · [Полный обзор платформы](./docs/COMPREHENSIVE_PROJECT_OVERVIEW_RU.md) |
| **SDET / Архитектор / Инженер** | 10+ мин | [Архитектурная спецификация (Seams 1–6)](./ARCHITECTURE_AND_QAOPS_SPECIFICATION.md) · [SDD-спецификация (66 нод + FSM)](./docs/SDD_MASTER_PRODUCT_SPECIFICATION.md) · [Пирамида тестов](./TEST_SUITE_ARCHITECTURE.md) · [Журнал ADR (DEC-001–027)](./DECISION_LOG_AND_NOTES.md) |

---

## Верифицированный Scorecard качества

Результаты сквозной верификации эпика **JS-39** (регистрация, валидация, авторизация и профиль пользователя) и автономного самотестирования самой платформы:

| Контур / Задача | Слой и файл тестов | Тесты | Design Integrity | DeepEval (Groundedness / Coverage) | Ragas Harmonic Score | Promptfoo | Static Gate | Итог RQI | Вердикт |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`JS-40` REST API** | [`tests/backend/test_js40_api.py`](./tests/backend/test_js40_api.py) | `12/12` (`3.93s`) | `100%` | `100%` / `100%` | `94.7%–98.7%` | `100% (8/8)` | `100%` | **`99.3 / 100`** | **`GO`** |
| **`JS-41` Angular UI** | [`tests/frontend/test_js41_ui.py`](./tests/frontend/test_js41_ui.py) | `12/12` (`102.83s`) | `100%` | `100%` / `100%` | `96.4%` | `100% (8/8)` | `100%` | **`98.5 / 100`** | **`GO`** |
| **`JS-42` E2E Journey** | [`tests/frontend/test_js42_ui.py`](./tests/frontend/test_js42_ui.py) | `6/6` (`114.43s`) | `100%` | `96.7%` / `100%` | `98.3%` | `100% (8/8)` | `100%` | **`98.9 / 100`** | **`GO`** |
| **Платформа (Self-Tests)** | [`tests/unit/`](./tests/unit) + [`tests/qaops/`](./tests/qaops) | **`73/73`** (`25.87s`) | — | Автономные моки & контракты | — | `100% (8/8)` | AST + Ruff | **100% Pass** | **`GREEN`** |

> **Почему 73/73 автономных теста важны для техлида:** весь движок качества ([`qaops/`](./qaops)), парсер OpenAPI, Circuit Breaker, SQLite Idempotency Guard, RAG/Ragas, Promptfoo и все 11 блоков / 66 нод n8n тестируются в полной изоляции без запущенного SUT и без внешних API.

---

## Инженерный подход SDET к обеспечению качества

Проект строится по принципу **SDET-as-a-Product** — тестовая инфраструктура имеет собственную архитектуру, спецификацию, контракты и автотесты:

1. **SDD + TDD для самой платформы качества**  
   Поведение обоих контуров зафиксировано в эталонной спецификации [`docs/SDD_MASTER_PRODUCT_SPECIFICATION.md`](./docs/SDD_MASTER_PRODUCT_SPECIFICATION.md) и проверяется набором [`tests/qaops/test_sdd_node_and_engine_contracts.py`](./tests/qaops/test_sdd_node_and_engine_contracts.py) (контракты 11 блоков / 66 нод n8n `REQ-N8N-01..66` и 10-состояний конечного автомата `PipelineTracker`).  
   Действует политика **Framework DoD**: добавление метода в [`api/client.py`](./api/client.py), модели или утилиты обязательно сопровождается unit-тестом в [`tests/unit/`](./tests/unit).
2. **5-слойная пирамида тестирования + Pre-flight Probes**  
   - **Unit ([`tests/unit/`](./tests/unit))**: 17 быстрых тестов клиента, DTO-моделей, JWT-утилит и crash-монитора (`< 10 мс`, без сети).
   - **QAOps Contracts ([`tests/qaops/`](./tests/qaops))**: 56 тестов 6 контрольных швов, SDD-контрактов, RAG/Ragas, Promptfoo, OpenAPI Drift, Event Store и WireMock Fault Injection.
   - **REST API ([`tests/backend/`](./tests/backend), `tests/api/`)**: контрактные проверки, статус-коды, Pydantic v2 схемы, негативные кейсы и OWASP-векторы (SQLi/XSS/RBAC).
   - **Component UI ([`tests/frontend/`](./tests/frontend), `tests/ui/`)**: Playwright Page Object Model ([`pages/`](./pages)) со строгим запретом `time.sleep()`.
   - **E2E Journeys ([`tests/frontend/test_js42_ui.py`](./tests/frontend/test_js42_ui.py), `tests/e2e/`)**: сквозные пользовательские пути с записью WebM-видео в Allure.
   - **Health Probes ([`tests/health/test_system_health.py`](./tests/health/test_system_health.py))**: 11 readiness-проб инфраструктуры до старта пайплайна.
3. **Разделение AI и детерминизма (Zero Blind Trust in LLM)**  
   LLM используется только там, где нужен анализ естественного языка: DoR-аудит требований (INVEST), семантическая оценка тест-кейсов (DeepEval G-Eval) и код-ревью паттернов. **Синтаксис, импорты и сбор тестов никогда не доверяются нейросети** — они блокируются детерминированным конвейером `ast.parse` -> `ruff (E9, F63, F7, F82)` -> `pytest --collect-only` внутри изолированного Docker (`--network none`). Финальное слово остаётся за человеком (HITL Gate 1 и Gate 2, строгое подтверждение `ОК` в треде Jira).
4. **Отказоустойчивость и наблюдаемость (Resilience & Observability-First)**  
   - **Idempotency Guard** ([`qaops/idempotency.py`](./qaops/idempotency.py)): `SHA-256(scope + args)` + SQLite `BEGIN IMMEDIATE` (10 мин TTL) исключают дублирование коммитов, пушей, тикетов и вложений.
   - **Circuit Breaker + Outbox** ([`qaops/resilience.py`](./qaops/resilience.py)): состояния `CLOSED/OPEN/HALF_OPEN`, Exponential Full-Jitter Backoff, учёт `Retry-After` и очередь отложенной доставки при сбоях Jira/Qase/Gemini.
   - **OpenAPI 3.0 Drift Validator** ([`qaops/openapi_validator.py`](./qaops/openapi_validator.py)): сверка ответов и Pydantic-моделей со Swagger-спецификацией SUT.
   - **PII Redaction & Tracing** ([`qaops/observability.py`](./qaops/observability.py)): маскирование `<JWT>`, `<TOKEN>`, `<API_KEY>`, `<EMAIL>`, `<PHONE>`, сохранение спанов в SQLite/JSONL, Langfuse и Sentry.

### Двухконтурная архитектура (Separation of Concerns)

```mermaid
flowchart LR
    subgraph C1["Контур 1: Облачная оркестрация (n8n + Jira + Qase)"]
        J["Jira Cloud Webhook"] --> S0["Stage 0: Health Gate (7 сервисов)"]
        S0 --> S1["Stage 1: DoR Gate (INVEST >= 80%)"]
        S1 --> S2["Stage 2-4: MindMap + Qase Sync + RTM"]
        S2 --> G1["Stage 5: HITL Gate 1 (Telegram + Jira 'ОК')"]
    end

    subgraph C2["Контур 2: Локальный Python SDET-движок (Daemon)"]
        RAG["KnowledgeBaseRAG (86 чанков) + Ragas"] --> DE["DeepEval G-Eval + Promptfoo (8/8)"]
        DE --> SB["Test Scaffolding (tests/review/ Sandbox)"]
        SB --> SG["Seam 3: AST + Ruff + Docker pytest --collect-only"]
        SG --> G2["Seam 5: Evidence Pack + HITL Gate 2 ('ОК')"]
        G2 --> GW["Git Worktree Promotion (-s Sign-off)"]
        GW --> CI["CI/CD: Pytest + Playwright + WireMock -> Allure & RQI"]
    end

    G1 -->|"Опрос демона + REST API"| RAG
    CI -->|"Webhook отчета и RQI GO/NO-GO"| J
```

---

## Сквозной цикл и 6 контрольных точек (Quality Gates)

| Контрольная точка (Seam) | Модуль реализации | Механизм контроля | Реакция при нарушении |
| :--- | :--- | :--- | :--- |
| **Seam 1: DoR Gate** | [`qaops/contracts.py`](./qaops/contracts.py) | Pydantic v2 (`JiraIssueContract`, `DorVerdictContract`) + 6 измерений INVEST (`C01–C07`) | Блокировка задачи меткой `qa-paused`, список пробелов в Jira |
| **Seam 2: Semantic Design Gate** | [`qaops/design_gate.py`](./qaops/design_gate.py), [`qaops/judge.py`](./qaops/judge.py), [`qaops/rag.py`](./qaops/rag.py) | Детерминированный аудит тегов/шагов + RAG (86 чанков) + DeepEval G-Eval + Promptfoo | Отсев неразмеченных/галлюцинированных кейсов (Pruning) |
| **Seam 3: Static Code Gate** | [`qaops/code_gate.py`](./qaops/code_gate.py), [`qaops/docker/collect.Dockerfile`](./qaops/docker/collect.Dockerfile) | `ast.parse()` + `ruff` (`E9, F63, F7, F82`) + `pytest --collect-only` в Docker `--network none` | Возврат кода на доработку, запрет промоушна из карантина |
| **Seam 4: Idempotency & Resilience** | [`qaops/idempotency.py`](./qaops/idempotency.py), [`qaops/resilience.py`](./qaops/resilience.py) | SQLite `BEGIN IMMEDIATE` + Circuit Breaker + Full-Jitter Backoff + Outbox | Повтор с джиттером, парковка мутаций в Outbox без потери событий |
| **Seam 5: HITL Evidence Pack** | [`qaops/evidence.py`](./qaops/evidence.py) | Сборка отчета в Jira: DeepEval/Ragas/Promptfoo, AST/Ruff, Allure (WebM/PNG), Langfuse, RQI | Ожидание явного комментария `ОК` от QA Lead перед слиянием |
| **Seam 6: Observability & RQI** | [`qaops/observability.py`](./qaops/observability.py), [`qaops/metrics.py`](./qaops/metrics.py) | Трейсинг спанов с маскированием PII, `p95` latency, подсчет токенов и расчет RQI | Автоматический вердикт `GO` или жесткий блок `NO-GO` |

---

## Полная система метрик качества (14 метрик RQI + SDET KPI)

Модуль [`qaops/metrics.py`](./qaops/metrics.py) рассчитывает интегральный **Release Quality Index (RQI, 0–100)** по 5 жестким гейтам, 2 консультативным оценкам и 7 метрикам AI EvalOps. Нарушение любого Hard Gate автоматически переводит релиз в **`NO-GO`**.

### 1. Жесткие гейты (Hard Gates — обязательны для `GO`)

| Метрика | Порог | Факт (`JS-40..42`) | Как проверяется |
| :--- | :---: | :---: | :--- |
| **Schema Compliance Rate** | `= 100%` | **`100%`** | Pydantic v2 валидация входных контрактов Jira и кейсов Qase |
| **Test Design Integrity** | `>= 90%` | **`100%`** | Доля кейсов, прошедших и детерминированный аудит, и DeepEval G-Eval |
| **Syntax Collect Validity** | `= 100%` | **`100%`** | `ast.parse` + Ruff (`E9, F63, F7, F82`) + изолированный `pytest --collect-only` |
| **Idempotency Leaks** | `= 0` | **`0`** | Аудит таблицы `qaops_idempotency` в SQLite (`BEGIN IMMEDIATE`) |
| **Recovery Rate** | `>= 85%` | **`>= 88%`** (`100%` в изоляции) | Доля успешных восстановлений через Retry / Circuit Breaker / Outbox |

### 2. Консультативные и AI EvalOps метрики (Advisory & AI Evaluation Gates)

| Метрика | Инструмент | Порог | Факт (`JS-40` / `JS-41` / `JS-42`) | Что гарантирует |
| :--- | :--- | :---: | :---: | :--- |
| **LLM-as-a-Judge Coverage** | DeepEval G-Eval | `>= 80%` | **`100%` / `100%` / `100%`** | Все AC (позитивные, негативные, граничные) покрыты тестами |
| **AI Code Audit Score** | PromptRegistry (`v2.0`) | `>= 70/100` | **`96 / 100`** | Соблюдение POM, AAA, Allure, Pydantic и отсутствие `time.sleep` |
| **DeepEval Groundedness** | DeepEval G-Eval | `>= 70%` (цель `>= 90%`) | **`100%` / `100%` / `96.7%`** | Шаги тест-кейсов строго опираются на AC и контракты, без галлюцинаций |
| **Ragas Context Precision** | `KnowledgeBaseRAG` | `>= 80%` | **`99.0%` / `99.0%` / `99.0%`** | Точность ранжирования top-K чанков спецификаций и кода |
| **Ragas Context Recall** | `KnowledgeBaseRAG` | `>= 80%` | **`98.0%` / `98.0%` / `96.3%`** | Полнота извлечения всех правил, полей и локаторов из базы знаний |
| **Ragas Faithfulness** | `KnowledgeBaseRAG` | `>= 85%` | **`97.2%–99.0%` / `99.0%` / `99.0%`** | Достоверность сгенерированных артефактов относительно контекста |
| **Ragas Answer Relevancy** | `KnowledgeBaseRAG` | `>= 85%` | **`86.0%–99.0%` / `90.3%` / `99.0%`** | Прямое соответствие результата бизнес-цели задачи |
| **Ragas Harmonic Score** | `KnowledgeBaseRAG` | `>= 80%` | **`94.7%–98.7%` / `96.4%` / `98.3%`** | Сбалансированное качество RAG по всем 4 осям |
| **Promptfoo Pass Rate** | `qaops/promptfoo_runner.py` | `= 100%` | **`100% (8/8)`** | `v2.0_enterprise` (`95.2%`) превосходит `v1.0_baseline` (`84.8%`) на **`+10.4 п.п.`** |

### 3. SDET-телеметрия и инженерный эффект

| Показатель | До платформы | После внедрения | Подтверждение |
| :--- | :---: | :---: | :--- |
| **Time-to-Test** (от Jira до автотестов в CI) | 2–5 рабочих дней | **`< 3 минут`** | Сквозной цикл `JS-40..42` |
| **Flaky Rate** (плавающие падения) | 5–15% | **`0%`** | Seeded Personas + UUID4 + SQLite teardown + Auto-waits |
| **Сквозная прослеживаемость (RTM)** | 15–30% | **`100%`** | Confluence <-> Jira <-> Qase ID <-> `@pytest.mark.qase` <-> Allure |
| **Latency `p95` и расход токенов** | Не измерялись | **`< 15 сек/шаг`**, полный учет in/out | `qaops_spans` + `qaops/observability.py` + Langfuse |

---

## Датасеты и управление тестовыми данными (Datasets & TDM)

Для воспроизводимости, отсутствия гонок состояний и объективной оценки AI-компонентов в проекте поддерживаются **6 изолированных датасетов**:

| Датасет | Где хранится | Состав и объем | Инженерная роль |
| :--- | :--- | :--- | :--- |
| **1. Seeded Personas Dataset** | [`data/users.py`](./data/users.py), [`conftest.py`](./conftest.py) | 3 неизменяемые роли: `admin@juice-sh.op`, `jim@juice-sh.op` (`$100`), `bender@juice-sh.op` (`$0`) | Детерминированные RBAC/Checkout/BVA тесты + автоматический откат балансов SQLite фикстурой `isolate_wallet_state` |
| **2. Dynamic Ephemeral Entities** | `tests/backend/`, `tests/frontend/`, `tests/api/` | Генератор `test_<uuid4[:8]>@juice-sh.op` на каждый тест | Полная изоляция создаваемых пользователей, адресов и заказов при параллельных прогонах (0 конфликтов `409`) |
| **3. RAG Knowledge Base Corpus** | [`qaops/rag.py`](./qaops/rag.py) | **86 чанков** по 3 доменам: `spec` ([`docs/`](./docs)), `contract` ([`schemas/models.py`](./schemas/models.py), [`qaops/contracts.py`](./qaops/contracts.py)), `code` ([`pages/`](./pages), [`api/client.py`](./api/client.py)) | Гибридный поиск (BM25 + TF-IDF Cosine), заземление тест-дизайна на реальные эндпоинты, Pydantic-поля и селекторы POM |
| **4. Promptfoo Golden Eval Dataset** | [`prompts/promptfooconfig.yaml`](./prompts/promptfooconfig.yaml), [`qaops/promptfoo_runner.py`](./qaops/promptfoo_runner.py) | **8 эталонных сценариев (`PF-01..PF-08`)** по 4 доменам промптов (`dor_evaluation`, `test_design_audit`, `code_review_audit`, `delta_refinement`) | Регрессионный бенчмарк `v1.0_baseline` vs `v2.0_enterprise`, включая негативные ловушки (`JS-BAD-DOR` без AC, `time.sleep(5)`) |
| **5. WireMock Hermetic & Fault-Injection Dataset** | [`wiremock/mappings/juiceshop_api.json`](./wiremock/mappings/juiceshop_api.json), [`wiremock/mappings/jira_and_telegram.json`](./wiremock/mappings/jira_and_telegram.json), [`wiremock/__files/openapi_spec.json`](./wiremock/__files/openapi_spec.json) | HTTP-стабы SUT/Jira/Telegram, локальный кэш OpenAPI 3.0 и сценарии инъекции сбоев (`503`, `429`, `Retry-After`, таймауты) | Герметичный прогон тестов без внешней сети и верификация Circuit Breaker + Exponential Jitter Backoff |
| **6. Qase TMS & Deduplication Dataset** | [`scripts/qase_deduplicate_evaluator.py`](./scripts/qase_deduplicate_evaluator.py) | Тест-сьюты `JS-39` (`JS-40`, `JS-41`, `JS-42`) в Qase TMS | 4-уровневая фильтрация дублей: нормализация имен, API-сигнатура, UI-контекст, индекс Жаккара `>= 85%` + RAG similarity |

---

## Карта инструментов (SDET & QAOps Toolchain)

| Направление | Инструменты и библиотеки | Назначение в проекте |
| :--- | :--- | :--- |
| **Автоматизация и контракты** | Python 3.12, Pytest 8+, Playwright 1.45+, Requests, Pydantic v2 | Пирамида тестов, Page Object Model, валидация JSON-ответов и контрактов Jira/Qase |
| **Мокинг и изоляция** | WireMock Standalone 3.9.2, SQLite `isolate_wallet_state`, OpenAPI 3.0 Validator | Герметичное API-тестирование, Fault Injection (`429/503`), откат БД, защита от API Drift |
| **AI EvalOps & PromptOps** | DeepEval (`GEval`), KnowledgeBaseRAG + Ragas, Promptfoo, `PromptRegistry`, Google Gemini Flash | Оценка Groundedness/Coverage, RAG по 86 чанкам, регресс промптов `v1.0` vs `v2.0`, откат через `.env` |
| **Статический анализ и Git** | Python `ast.parse`, Ruff (`E9, F63, F7, F82`), Docker `python:3.12-slim` (`--network none`), Git Worktrees | Карантинный аудит сгенерированного кода (`tests/review/`), безопасное слияние с DCO `-s` |
| **Оркестрация и TMS** | n8n (66 нод / 11 блоков), Atlassian Jira Cloud API, Qase TMS API, Telegram Bot (`@QApower_bot`) | Событийный пайплайн, RTM-матрица, 4-уровневая дедупликация, HITL-согласования `ОК` |
| **Наблюдаемость и отчётность** | Allure Report 2 + WebM Screencasting, Langfuse, Sentry + `crash_monitor`, SQLite / PostgreSQL 16 | Evidence Pack, трейсинг с маскированием PII, `p95` latency, расчет RQI, Event Sourcing |
| **CI/CD** | GitHub Actions ([`.github/workflows/qa_tests.yml`](./.github/workflows/qa_tests.yml)), GitHub Pages | Автопрогон на Pull Request / Dispatch, деплой Allure, обратная связь в n8n и Jira |

---

## Объект тестирования (SUT): OWASP Juice Shop

Выбор **OWASP Juice Shop** обусловлен сложностью реального e-commerce приложения:
- **Frontend**: Angular 21 SPA, Angular Material M3, RxJS, клиентская валидация форм и `TokenInterceptor` / `ErrorInterceptor`.
- **Backend**: Node.js LTS v24, Express REST API, WebSocket (`Socket.io`), Swagger OpenAPI 3.0 (`/api-docs/swagger-ui-init.js`).
- **Данные и безопасность**: SQLite3 + Sequelize ORM, in-memory MarsDB, JWT Bearer, bcrypt, 2FA/TOTP и уязвимости OWASP Top 10 (SQLi, XSS, IDOR, Broken Access Control).

---

## Навигатор по документации

| Документ | Аудитория | Содержание |
| :--- | :--- | :--- |
| [QA_ENGINEER_RESUME_AND_PROJECT_DOSSIER.md](./QA_ENGINEER_RESUME_AND_PROJECT_DOSSIER.md) | HR, рекрутеры, Hiring Managers | Проектное досье, достигнутые метрики, датасеты, готовые формулировки для резюме и разбор вопросов интервью |
| [docs/COMPREHENSIVE_PROJECT_OVERVIEW_RU.md](./docs/COMPREHENSIVE_PROJECT_OVERVIEW_RU.md) | Tech Lead, QA Lead, рекрутеры | Подробное описание двухконтурной архитектуры, 8 этапов цикла, TDM, дедупликации и 15 вопросов к интервью |
| [ARCHITECTURE_AND_QAOPS_SPECIFICATION.md](./ARCHITECTURE_AND_QAOPS_SPECIFICATION.md) | Архитекторы, SDET, QAOps | Спецификация 6 архитектурных швов (Seams 1–6), схемы отказоустойчивости, SLA и фактические показатели |
| [docs/SDD_MASTER_PRODUCT_SPECIFICATION.md](./docs/SDD_MASTER_PRODUCT_SPECIFICATION.md) | Tech Lead, разработчики, QA | Мастер-спецификация SDD v3.0: паспорта всех 11 блоков и 66 нод n8n, конечный автомат `PipelineTracker` |
| [TEST_SUITE_ARCHITECTURE.md](./TEST_SUITE_ARCHITECTURE.md) | QA Lead, инженеры автоматизации | 5-слойная структура каталогов `tests/`, пирамида тестирования и политика триггеров Framework DoD |
| [DECISION_LOG_AND_NOTES.md](./DECISION_LOG_AND_NOTES.md) | Инженерная команда | Журнал архитектурных решений (ADR `DEC-001` – `DEC-027`) с обоснованием компромиссов |
| [n8n/README.md](./n8n/README.md) | QA Automation, DevOps | Устройство мастер-воркфлоу `Dv1WydaTMC1lxR0E`, 11 блоков, 6 точек контроля и таблицы данных |
| [prompts/README.md](./prompts/README.md) | AI / PromptOps-инженеры | Архитектура `PromptRegistry`, версионирование через `.env` и бенчмарк Promptfoo (`8/8`) |
| [docs/ENTERPRISE_DEPLOYMENT_AND_CREDS.md](./docs/ENTERPRISE_DEPLOYMENT_AND_CREDS.md) | DevOps, администраторы | Руководство по развертыванию платформы в контуре предприятия (Zero Vendor Lock-in) |
| [docs/CONFLUENCE_USER_REGISTRATION_SPEC.md](./docs/CONFLUENCE_USER_REGISTRATION_SPEC.md) | Аналитики, PO, QA | Эталонная спецификация бизнес-требований Confluence по эпику `JS-39` |
| [docs/JIRA_TASKS_BREAKDOWN_REGISTRATION.md](./docs/JIRA_TASKS_BREAKDOWN_REGISTRATION.md) | Scrum-мастера, разработчики, QA | Декомпозиция `JS-39` на `JS-40` (API), `JS-41` (UI) и `JS-42` (E2E) с критериями приемки |

---

## Быстрый старт и локальная проверка

### 1. Установка окружения
```bash
git clone https://github.com/Romeo-Timony/juice-qa.git
cd juice-qa
python -m venv .venv
.venv\Scripts\activate          # Windows (Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
playwright install chromium
cp .env.example .env            # Заполните ключи для полного облачного цикла
```

### 2. Автономная проверка платформы (без запущенного Juice Shop и без внешних ключей)
```bash
# Запуск 73 автономных тестов (17 unit + 56 QAOps: Seams 1-6, SDD-контракты, RAG, Promptfoo, WireMock)
pytest tests/unit tests/qaops -o "addopts=-q"

# Запуск регрессионного бенчмарка промптов Promptfoo (пишет отчет в logs/promptfoo_benchmark_report.json)
python -m qaops.promptfoo_runner
```

### 3. Запуск тестов против OWASP Juice Shop и просмотр отчета Allure
```bash
# Предстартовая проверка инфраструктуры (11 readiness-проб)
python -m pytest tests/health/test_system_health.py -v

# Контрактные REST API тесты (JS-40)
pytest tests/backend/test_js40_api.py -v

# UI тесты Playwright POM (JS-41) и сквозные E2E сценарии (JS-42)
pytest tests/frontend/test_js41_ui.py tests/frontend/test_js42_ui.py -v

# Формирование интерактивного отчета Allure (включая скриншоты и WebM-видео)
allure serve allure-results
```

---

## Автор проекта

**Роман (Romeo Timony)** — Lead Automation QA / SDET / QAOps Architect  
- GitHub: [Romeo-Timony](https://github.com/Romeo-Timony)  
- Репозиторий: [Romeo-Timony/juice-qa](https://github.com/Romeo-Timony/juice-qa)  
- Фокус: SDET-архитектура тестовых фреймворков, контрактное тестирование API/UI, AI EvalOps (`DeepEval`, `Ragas`, `Promptfoo`), событийно-ориентированный QAOps и CI/CD.
