# Architecture Map — первоначальная partial-карта

## Назначение

- README описывает веб-версию ManualTesterHelper для генерации данных, используемых в ручном тестировании. (EV-0014; code-fact)

## Предполагаемые типы продукта

- README описывает браузерное Java-приложение с серверным UI на Vaadin Flow. (EV-0015; code-fact)

## Модули

| ID | Ответственность | Paths | Источники |
| --- | --- | --- | --- |
| MOD-0001 | Область сборки/файлов; роль уточняется по evidence | . | EV-0001, EV-0002, EV-0006, EV-0003 |

### Уточнения ответственности

- MainLayout связывает боковую навигацию с экранами приложения, включая счета. (EV-0025; code-fact)
- GeneratorService определяет контракт генерации между экраном и прикладными генераторами. (EV-0026; code-fact)
- Currency содержит предустановленные валюты и предоставляет строковый числовой код через code(). (EV-0027; code-fact)

## Значимые компоненты

- CMP-0001: README.md; Исследованный файл; бизнес-ответственность требует уточнения; EV-0001; source: {"path": "README.md", "start_line": 1, "end_line": 182, "sha256": "e73e4894b05ab09c26ad7b97dc7f52ac13e6c127bda19b4b4638963a3a24640c"}
- CMP-0002: build.gradle; Исследованный файл; бизнес-ответственность требует уточнения; EV-0002; source: {"path": "build.gradle", "start_line": 1, "end_line": 27, "sha256": "b419cd360d5a497cdd960e09e687f298b548ea453968e67eda58716e07eca75b"}
- CMP-0003: package.json; Исследованный файл; бизнес-ответственность требует уточнения; EV-0003; source: {"path": "package.json", "start_line": 1, "end_line": 163, "sha256": "1ec4a9a2dfc8ae32411d911e5e6d1af58474c2fb7d35c184120c4c236367075b"}
- CMP-0004: settings.gradle; Исследованный файл; бизнес-ответственность требует уточнения; EV-0006; source: {"path": "settings.gradle", "start_line": 1, "end_line": 1, "sha256": "91ddafd7bd00069613cbb84e5f3fe02353d8ce10c1ee9dfcfb500480dde9c04a"}
- CMP-0005: src/main/java/demo/domain/Currency.java; Исследованный файл; бизнес-ответственность требует уточнения; EV-0007; source: {"path": "src/main/java/demo/domain/Currency.java", "start_line": 1, "end_line": 30, "sha256": "2b236e5de321c2aa5b4807f1636c38f8d7a8c5a302b4d717fd61646bff731e3e"}
- CMP-0006: src/main/java/demo/generators/AccountGenerator.java; Исследованный файл; бизнес-ответственность требует уточнения; EV-0008; source: {"path": "src/main/java/demo/generators/AccountGenerator.java", "start_line": 1, "end_line": 95, "sha256": "7b8314d93635f10b960d18f7c4f73db2cea6c771187b1178f569afc69619ec68"}
- CMP-0007: src/main/java/demo/service/GeneratorService.java; Исследованный файл; бизнес-ответственность требует уточнения; EV-0009; source: {"path": "src/main/java/demo/service/GeneratorService.java", "start_line": 1, "end_line": 31, "sha256": "cefa29383739c03ff90ea2a45731c4e101f59b6674f18ea40c79bd8c2c072436"}
- CMP-0008: src/main/java/demo/service/impl/DefaultGeneratorService.java; Исследованный файл; бизнес-ответственность требует уточнения; EV-0010; source: {"path": "src/main/java/demo/service/impl/DefaultGeneratorService.java", "start_line": 1, "end_line": 87, "sha256": "a446fa9e6ebe260d58d6ac6590eb13a95062706373e7179886dade54e4c6cc73"}
- CMP-0009: src/main/java/demo/web/WebEditionApplication.java; Исследованный файл; бизнес-ответственность требует уточнения; EV-0011; source: {"path": "src/main/java/demo/web/WebEditionApplication.java", "start_line": 1, "end_line": 11, "sha256": "c4eeed085752d4058813ec5aaf3f81bd866619c3bd9995e3080406d982861d8f"}
- CMP-0010: src/main/java/demo/web/ui/AccountsView.java; Исследованный файл; бизнес-ответственность требует уточнения; EV-0012; source: {"path": "src/main/java/demo/web/ui/AccountsView.java", "start_line": 1, "end_line": 255, "sha256": "fcf1cb66e60ad6b37eaedf32b82eec02500fdd44b3798d2540c9c39a1f8fde9d"}
- CMP-0011: src/main/java/demo/web/ui/MainLayout.java; Исследованный файл; бизнес-ответственность требует уточнения; EV-0013; source: {"path": "src/main/java/demo/web/ui/MainLayout.java", "start_line": 1, "end_line": 52, "sha256": "83c894991f73348621dded46178dd8aac9a20a6eeccd19f9fa7b1b887fae8fc9"}

## Взаимодействия

- AccountsView заполняет список валют значениями Currency.values(). (EV-0028; code-fact)
- AccountsView передаёт выбранный код валюты в GeneratorService. (EV-0029; code-fact)
- DefaultGeneratorService делегирует генерацию корреспондентского счёта AccountGenerator. (EV-0030; code-fact)
- AccountGenerator добавляет переданный код валюты в формируемый номер счёта. (EV-0031; code-fact)

## Архитектурные границы

- README описывает границу View → Service → Generator. Цепочка генерации корреспондентского счёта подтверждена выборочным чтением. Остальные связи требуют адресной проверки. (EV-0032; code-fact)

## Покрытие и происхождение

- scope_paths: ["README.md", "build.gradle", "package.json", "settings.gradle", "src/main/java/demo/domain/Currency.java", "src/main/java/demo/generators/AccountGenerator.java", "src/main/java/demo/service/GeneratorService.java", "src/main/java/demo/service/impl/DefaultGeneratorService.java", "src/main/java/demo/web/WebEditionApplication.java", "src/main/java/demo/web/ui/AccountsView.java", "src/main/java/demo/web/ui/MainLayout.java"]
- Initial inventory coverage: inventory / partial; provenance: heuristic; freshness: unknown; timestamp: 2026-12-12T09:44:14Z
- Текстовых файлов прочитано: 11; discovery bytes: 32259
- SHA-256/строки источников находятся в evidence.md и source_refs шардов; не AST/LSP.

## Component Map: gaps

- Partial bounded inventory; unvisited files and directories remain unknown
- Initial inventory is heuristic; optional declaration results and exact gaps are in map/index.json
- Назначение/типы и бизнес-ответственность без evidence остаются unknown; подтверждает человек
- Выбранные структурные декларации — в source shards; динамические связи и совместимость API неизвестны

## Symbol/API Map: gaps

- File/CLI inventory is heuristic; selected declarations and signature gaps are in source shards.

## Структурные декларации 2.2

- Покрытие: symbols/partial; тела функций, вызовы и runtime-типы не индексируются.
- Анализаторы: {"JDK Compiler Tree API": "21.0.7+6-LTS"}
- Декларации и сигнатуры загружай по ссылкам components/symbols в index.json; семантические descriptions требуют evidence.
