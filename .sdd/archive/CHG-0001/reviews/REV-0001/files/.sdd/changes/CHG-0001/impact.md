# CHG-0001 — анализ влияния

## Изменение и база

`ADD REQ-0001` на пустой исходной базе версии 1. В форме корреспондентского счёта появятся IRR и TJS. Область правки — `src/main/java/demo/domain/Currency.java`. Архитектурная карта определила цепочку для перепроверки по исходникам.

## Затронутые элементы

### REQ-0001 — ADD

1. **Модуль.** Генерация тестовых счетов в Web Edition, `MOD-0001` на карте.
2. **Компоненты.** Источник списка — `demo.domain.Currency` (EV-0033). Форма — `demo.web.ui.AccountsView` (EV-0034, EV-0035).
3. **API.** Расширяется публичное перечисление. `Currency.code()`, `Currency.toString()`, сервисная сигнатура и сигнатура генератора используются в прежнем виде (EV-0033, EV-0036–EV-0038).
4. **Потребители.** `AccountsView` строит список из перечисления. Сервис и генератор получают строковый код. Форма овердрафта может получить скопированный результат через строковое поле (EV-0034–EV-0038, EV-0040, EV-0041).
5. **Инварианты.** Шесть текущих позиций идут в прежнем порядке, `810 (RUR)` остаётся первым. В номере 20 цифр, код в позициях 6–8, контрольная цифра в позиции 9 (EV-0033, EV-0034, EV-0038, EV-0039).
6. **Совместимость и миграция.** Добавление в конец сохраняет прежние позиции перечисления. Потенциальные клиенты с предположением о точных шести значениях требуют внимания. В исследованном потоке нет сохраняемого валютного справочника (EV-0033–EV-0038).
7. **Регрессии.** Ошибки составления списка, переноса кода, контрольной цифры и использования результата в форме овердрафта покрыты таблицей ниже.
8. **Пробелы.** Внешние потребители и настольная версия вне области. README допускает изменения при явном намерении, и пользователь явно запросил расширение списка Web Edition. Сравнение двух новых позиций с настольной версией не выполнялось (EV-0042).
9. **Проверки.** Четыре браузерных сценария связаны с AC и рисками. Запуск документирован в README, проект объявляет Java 21 (EV-0043, EV-0044).

## Зависимости и потребители

Обратный поиск по `src` для `Currency`, `generateCorrespAccount` и `AccountGenerator.generateAccount` дал цепочку `AccountsView → GeneratorService → DefaultGeneratorService → AccountGenerator`. Овердрафт рассмотрен как сценарий повторного использования результата через форму. По Git в `src/test` отслеживаемых тестов не найдено.

## Evidence

Источники EV-0033–EV-0044 зарегистрированы в [evidence.md](../../evidence.md). Receipt хранит пути, хеши и диапазоны строк. Выводы получены статическим чтением, браузерное поведение ещё предстоит проверить.

## Риски и проверки

| Риск и триггер | Затронутые AC/потребители | Основание | Проверка/блокировка |
| --- | --- | --- | --- |
| RISK-LIST — порядок, подписи и выбор по умолчанию | AC-REQ-0001-01, AC-REQ-0001-02 | EV-0033, EV-0034 | CHECK-CHG-0001-01, CHECK-CHG-0001-03 |
| RISK-NUMBER — код, формат и контрольная цифра | AC-REQ-0001-03, AC-REQ-0001-04, генерация с прежними валютами | EV-0035, EV-0037, EV-0038, EV-0039 | CHECK-CHG-0001-02, CHECK-CHG-0001-03 |
| RISK-OVERDRAFT — приём готового номера | Форма овердрафта | EV-0040, EV-0041 | CHECK-CHG-0001-04 |

## Неизменённые AC

В исходной базе нет утверждённых AC. Совместимость текущего сценария проверяют CHECK-CHG-0001-01, CHECK-CHG-0001-03 и CHECK-CHG-0001-04.

## Coverage и продолжение

Частичная карта использована для навигации. Выборочный inspect не обнаружил изменения checkpoint, общая свежесть карты осталась unknown. Актуальность прямых зависимостей подтверждена исходными байтами и хешами. Следующий шаг — review черновика и затем браузерные проверки после реализации.

<!-- sdd:impact-receipt -->
```json
{
  "profile": "impact-2.4",
  "change_id": "CHG-0001",
  "status": "ready",
  "inputs": {
    ".sdd/project.md": "dbaee6ed62fb514990149a6663deca053b234910c654d5f14d7e1a861814f3df",
    ".sdd/evidence.md": "05418a14f8d243ca55deb1171a0b4c7cade8b5cbef072e002018a21f852c9773",
    ".sdd/specs/manifest.json": "192bb5fe1c50558aabaee0d32b6bd0860c55069de32da3d9a643b485b0c5361b",
    ".sdd/changes/CHG-0001/proposal.md": "f51422e73c26e5ef4348cb745c0624b402817b66e30bbb04f778d1df8fc868f9",
    ".sdd/changes/CHG-0001/delta.md": "256536be2cde1dc27827ddf3bbd46aae0108dbd41f520ad4d5a192af67271ec8",
    ".sdd/changes/CHG-0001/design.md": "71a798713b208206920532fb9e2677312b77ffcf5f5a3c9b748156c8c279501f"
  },
  "requirements": {
    "REQ-0001": [
      "EV-0033",
      "EV-0034",
      "EV-0035",
      "EV-0036",
      "EV-0037",
      "EV-0038",
      "EV-0039",
      "EV-0040",
      "EV-0041",
      "EV-0042",
      "EV-0043",
      "EV-0044"
    ]
  },
  "evidence": [
    {
      "id": "EV-0033",
      "kind": "code-fact",
      "statement": "Currency объявляет шесть валют в фиксированном порядке, хранит код как строку и формирует подпись вида «код (валюта)».",
      "source": {
        "path": "src/main/java/demo/domain/Currency.java",
        "sha256": "2b236e5de321c2aa5b4807f1636c38f8d7a8c5a302b4d717fd61646bff731e3e",
        "start_line": 3,
        "end_line": 25
      },
      "timestamp": "2026-12-12T10:16:15Z",
      "method": "manual-resolution",
      "scope": "CHG-0001, браузерный сценарий генерации корреспондентского счёта",
      "verification": null,
      "consequence": null
    },
    {
      "id": "EV-0034",
      "kind": "code-fact",
      "statement": "Типизированный список AccountsView получает значения demo.domain.Currency целиком и выбирает первый элемент.",
      "source": {
        "path": "src/main/java/demo/web/ui/AccountsView.java",
        "sha256": "fcf1cb66e60ad6b37eaedf32b82eec02500fdd44b3798d2540c9c39a1f8fde9d",
        "start_line": 68,
        "end_line": 71
      },
      "timestamp": "2026-12-12T10:16:15Z",
      "method": "manual-resolution",
      "scope": "CHG-0001, браузерный сценарий генерации корреспондентского счёта",
      "verification": null,
      "consequence": null
    },
    {
      "id": "EV-0035",
      "kind": "code-fact",
      "statement": "Обработчик AccountsView проверяет длину БИК и передаёт Currency.code() в типизированный GeneratorService.",
      "source": {
        "path": "src/main/java/demo/web/ui/AccountsView.java",
        "sha256": "fcf1cb66e60ad6b37eaedf32b82eec02500fdd44b3798d2540c9c39a1f8fde9d",
        "start_line": 93,
        "end_line": 115
      },
      "timestamp": "2026-12-12T10:16:15Z",
      "method": "manual-resolution",
      "scope": "CHG-0001, браузерный сценарий генерации корреспондентского счёта",
      "verification": null,
      "consequence": null
    },
    {
      "id": "EV-0036",
      "kind": "code-fact",
      "statement": "GeneratorService принимает строковый currencyCode, а для овердрафта принимает готовый номер счёта.",
      "source": {
        "path": "src/main/java/demo/service/GeneratorService.java",
        "sha256": "cefa29383739c03ff90ea2a45731c4e101f59b6674f18ea40c79bd8c2c072436",
        "start_line": 7,
        "end_line": 12
      },
      "timestamp": "2026-12-12T10:16:15Z",
      "method": "manual-resolution",
      "scope": "CHG-0001, браузерный сценарий генерации корреспондентского счёта",
      "verification": null,
      "consequence": null
    },
    {
      "id": "EV-0037",
      "kind": "code-fact",
      "statement": "DefaultGeneratorService реализует интерфейс и передаёт currencyCode в AccountGenerator.generateAccount.",
      "source": {
        "path": "src/main/java/demo/service/impl/DefaultGeneratorService.java",
        "sha256": "a446fa9e6ebe260d58d6ac6590eb13a95062706373e7179886dade54e4c6cc73",
        "start_line": 10,
        "end_line": 22
      },
      "timestamp": "2026-12-12T10:16:15Z",
      "method": "manual-resolution",
      "scope": "CHG-0001, браузерный сценарий генерации корреспондентского счёта",
      "verification": null,
      "consequence": null
    },
    {
      "id": "EV-0038",
      "kind": "code-fact",
      "statement": "Генератор добавляет код после пяти цифр префикса, собирает двадцатизначный номер и подставляет контрольную цифру.",
      "source": {
        "path": "src/main/java/demo/generators/AccountGenerator.java",
        "sha256": "7b8314d93635f10b960d18f7c4f73db2cea6c771187b1178f569afc69619ec68",
        "start_line": 27,
        "end_line": 55
      },
      "timestamp": "2026-12-12T10:16:15Z",
      "method": "manual-resolution",
      "scope": "CHG-0001, браузерный сценарий генерации корреспондентского счёта",
      "verification": null,
      "consequence": null
    },
    {
      "id": "EV-0039",
      "kind": "code-fact",
      "statement": "Контрольная цифра выбирается по сумме с весами 7, 1, 3 для последних трёх цифр БИК и номера счёта.",
      "source": {
        "path": "src/main/java/demo/generators/AccountGenerator.java",
        "sha256": "7b8314d93635f10b960d18f7c4f73db2cea6c771187b1178f569afc69619ec68",
        "start_line": 66,
        "end_line": 85
      },
      "timestamp": "2026-12-12T10:16:15Z",
      "method": "manual-resolution",
      "scope": "CHG-0001, браузерный сценарий генерации корреспондентского счёта",
      "verification": null,
      "consequence": null
    },
    {
      "id": "EV-0040",
      "kind": "code-fact",
      "statement": "Овердрафтный генератор принимает строку из двадцати цифр и заменяет символы префикса без разбора валюты.",
      "source": {
        "path": "src/main/java/demo/generators/OverdraftAccountsGenerator.java",
        "sha256": "2ca333517d657d89fe4fce0609e9b3a57ece6c126ef1f068287c2c21e3429f68",
        "start_line": 42,
        "end_line": 63
      },
      "timestamp": "2026-12-12T10:16:15Z",
      "method": "manual-resolution",
      "scope": "CHG-0001, браузерный сценарий генерации корреспондентского счёта",
      "verification": null,
      "consequence": null
    },
    {
      "id": "EV-0041",
      "kind": "code-fact",
      "statement": "Форма овердрафтного счёта передаёт введённый номер и выбранный префикс через GeneratorService.",
      "source": {
        "path": "src/main/java/demo/web/ui/AccountsView.java",
        "sha256": "fcf1cb66e60ad6b37eaedf32b82eec02500fdd44b3798d2540c9c39a1f8fde9d",
        "start_line": 199,
        "end_line": 222
      },
      "timestamp": "2026-12-12T10:16:15Z",
      "method": "manual-resolution",
      "scope": "CHG-0001, браузерный сценарий генерации корреспондентского счёта",
      "verification": null,
      "consequence": null
    },
    {
      "id": "EV-0042",
      "kind": "documented-requirement",
      "statement": "README описывает паритет с настольным приложением и допускает изменения при явном намерении.",
      "source": {
        "path": "README.md",
        "sha256": "e73e4894b05ab09c26ad7b97dc7f52ac13e6c127bda19b4b4638963a3a24640c",
        "start_line": 34,
        "end_line": 66
      },
      "timestamp": "2026-12-12T10:16:15Z",
      "method": "manual-document-read",
      "scope": "CHG-0001, браузерный сценарий генерации корреспондентского счёта",
      "verification": null,
      "consequence": null
    },
    {
      "id": "EV-0043",
      "kind": "code-fact",
      "statement": "Сборка объявляет Java 21 и JUnit Platform.",
      "source": {
        "path": "build.gradle",
        "sha256": "b419cd360d5a497cdd960e09e687f298b548ea453968e67eda58716e07eca75b",
        "start_line": 9,
        "end_line": 26
      },
      "timestamp": "2026-12-12T10:16:15Z",
      "method": "manual-source-read",
      "scope": "CHG-0001, браузерный сценарий генерации корреспондентского счёта",
      "verification": null,
      "consequence": null
    },
    {
      "id": "EV-0044",
      "kind": "code-fact",
      "statement": "README документирует запуск приложения через Gradle Wrapper.",
      "source": {
        "path": "README.md",
        "sha256": "e73e4894b05ab09c26ad7b97dc7f52ac13e6c127bda19b4b4638963a3a24640c",
        "start_line": 79,
        "end_line": 91
      },
      "timestamp": "2026-12-12T10:16:15Z",
      "method": "manual-document-read",
      "scope": "CHG-0001, браузерный сценарий генерации корреспондентского счёта",
      "verification": null,
      "consequence": null
    }
  ],
  "consumers": [
    {
      "name": "demo.web.ui.AccountsView.corrCard",
      "status": "confirmed",
      "evidence": [
        "EV-0034",
        "EV-0035"
      ],
      "binding": "Явный импорт demo.domain.Currency, ComboBox<Currency>, вызовы Currency.values() и Currency.code()."
    },
    {
      "name": "demo.service.impl.DefaultGeneratorService.generateCorrespAccount",
      "status": "confirmed",
      "evidence": [
        "EV-0035",
        "EV-0036",
        "EV-0037"
      ],
      "binding": "AccountsView вызывает сигнатуру GeneratorService со строковым currencyCode. DefaultGeneratorService объявлен как @Service и реализует этот интерфейс."
    },
    {
      "name": "demo.generators.AccountGenerator.generateAccount",
      "status": "confirmed",
      "evidence": [
        "EV-0037",
        "EV-0038"
      ],
      "binding": "DefaultGeneratorService передаёт четыре аргумента в статический метод с совпадающими типами и порядком параметров."
    },
    {
      "name": "demo.generators.OverdraftAccountsGenerator.generateFromPrefix",
      "status": "confirmed",
      "evidence": [
        "EV-0036",
        "EV-0037",
        "EV-0040",
        "EV-0041"
      ],
      "binding": "Пользователь может перенести номер в форму овердрафта. Типизированный вызов сервиса передаёт этот номер в OverdraftAccountsGenerator, который проверяет его длину и заменяет только область префикса."
    }
  ],
  "risks": [
    {
      "id": "RISK-LIST",
      "trigger": "Неверный порядок, подпись или первая позиция после расширения списка",
      "consequence": "Новые позиции сложно найти или меняется выбор по умолчанию",
      "severity": "significant",
      "evidence": [
        "EV-0033",
        "EV-0034"
      ],
      "checks": [
        "CHECK-CHG-0001-01",
        "CHECK-CHG-0001-03"
      ],
      "waiver": null
    },
    {
      "id": "RISK-NUMBER",
      "trigger": "Неверный код или длина при передаче значения через форму",
      "consequence": "Некорректный тестовый номер или контрольная цифра",
      "severity": "critical",
      "evidence": [
        "EV-0035",
        "EV-0037",
        "EV-0038",
        "EV-0039"
      ],
      "checks": [
        "CHECK-CHG-0001-02",
        "CHECK-CHG-0001-03"
      ],
      "waiver": null
    },
    {
      "id": "RISK-OVERDRAFT",
      "trigger": "Ввод номера с новым кодом в форму овердрафта",
      "consequence": "Последующий сценарий отклоняет номер или теряет код",
      "severity": "significant",
      "evidence": [
        "EV-0040",
        "EV-0041"
      ],
      "checks": [
        "CHECK-CHG-0001-04"
      ],
      "waiver": null
    }
  ],
  "gaps": [
    {
      "id": "GAP-EXTERNAL",
      "description": "Внешние потребители перечисления и динамические обращения не исследовались.",
      "critical": false,
      "resolution": null
    },
    {
      "id": "GAP-DESKTOP",
      "description": "Соответствие новых позиций настольной версии вне области Web Edition.",
      "critical": false,
      "resolution": null
    }
  ],
  "coverage": {
    "scope_paths": [
      "src",
      "README.md",
      "build.gradle"
    ],
    "read_paths": [
      "src/main/java/demo/domain/Currency.java",
      "src/main/java/demo/web/ui/AccountsView.java",
      "src/main/java/demo/service/GeneratorService.java",
      "src/main/java/demo/service/impl/DefaultGeneratorService.java",
      "src/main/java/demo/generators/AccountGenerator.java",
      "src/main/java/demo/generators/OverdraftAccountsGenerator.java",
      "README.md",
      "build.gradle"
    ],
    "excluded_scope": "Настольная версия, внешние интеграции, исключения Bootstrap и нерелевантные генераторы.",
    "budget": "Восемь файлов в receipt. Адресное чтение и локальный поиск обратных ссылок по src.",
    "continuation": "Цепочка от формы до номера и сценарий овердрафта разобраны. Динамические проверки запланированы.",
    "map_freshness": "unknown",
    "map_resolution": "Overview и Symbol shards использованы для навигации. Inspect выбранных путей не нашёл отличий от checkpoint. Связи и контракты сверены вручную по текущим исходникам."
  }
}

```
<!-- sdd:end-impact-receipt -->
