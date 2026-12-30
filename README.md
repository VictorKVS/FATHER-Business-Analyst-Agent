# FATHER Business Analyst Agent

**FTR-BA-001** | v0.1.1 | PROPOSED | квалификация NOT_PERFORMED

Самостоятельный профессиональный агент бизнес-анализа программного обеспечения, систем автоматизации и интеллектуальных агентов. Преобразует продуктовый пакет PM в проверяемые бизнес-документы, схемы, требования, правила и сценарии, передаваемые SA-1. Класс A2 — кандидат.

## Навигация
| Документ | Назначение |
|---|---|
| [Паспорт проекта](docs/PROJECT_PASSPORT.md) | Назначение, область и источники |
| [Паспорт идеи](docs/IDEA_PASSPORT.md) | Проблема, гипотеза, потребители, критерии |
| [Паспорт профессии](docs/profession/ROLE-BA.md) | Трудовые функции, полномочия, входы и выходы |
| [Модель чёрного ящика](docs/BLACK_BOX.md) | ICOM, входные и выходные контракты |
| [Системные требования](docs/SYSTEM_REQUIREMENTS.md) | 25 FR, 10 NFR |
| [Контракт документов](docs/DOCUMENT_CONTRACT.md) | BA-D01–10 и BA-M01–12 |
| [Профиль агента AP/SEC](docs/AGENT_PROFILE.md) | 18 свойств и 15 функций защиты |
| [Испытания](docs/QUALIFICATION.md) · [RTM](docs/RTM.csv) | 50 начальных сценариев, NOT_RUN |
| [Дорожная карта](docs/ROADMAP.md) | Этапы, гейты и ограничения |
| [Дневник](docs/DEVELOPER_DIARY.md) | Электронный след решений |
| [Исходная базовая линия](docs/SOURCE_BASELINE.md) | Происхождение, закреплённые версии и связи |

## Производственный контур
PM → Business Analyst → SA-1 → Architect → SA-2 → исполнители FATHER → QA/POLYGON. Обратная связь по причине дефекта; допуск владельца обязателен. [FATHER Engineering Loop](https://github.com/VictorKVS/FATHER-Agent-Reference-Architecture/blob/a02d31b3fed8bde99d725441b955fd467a7c7063/standards/FTR-ENG-LOOP-001.md) · [FTR-ASB-001](https://github.com/VictorKVS/FATHER-Agent-Reference-Architecture/blob/a02d31b3fed8bde99d725441b955fd467a7c7063/standards/FTR-ASB-001/CONTROL_CATALOG.md).

MVP: локальная синтетика, сначала A0 (виртуальное освещение), далее обычное ПО и агент аналитических справок. Технологии и архитектура не выбраны, реализация отсутствует. Репозиторий публичный: не добавлять персональные данные, закрытые тексты/корпусы, секреты и ключи. Экономный режим.

## Профессиональная методика и эталон
[Реестр научных и профессиональных источников](docs/profession/RESEARCH_REGISTER.md) · [20 компетенций](docs/profession/COMPETENCY_MATRIX.md) · [Методика работы](docs/profession/WORKFLOW.md) · [Кейс A0, первый документ BA-D01](examples/A0/README.md).

## Универсальная профессия и специализации
[Универсальная карта деятельности BA](docs/profession/UNIVERSAL_BUSINESS_ANALYSIS.md) · [Библиотека ГОСТов, международных стандартов и литературы](docs/profession/STANDARDS_AND_LITERATURE.md). Первые профили — ПО и агенты; более широкие организационные и производственные профили запланированы, не реализованы.
