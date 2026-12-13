# Профиль проекта — Bootstrap draft

## Назначение и типы

- README описывает веб-версию ManualTesterHelper для генерации данных, используемых в ручном тестировании. (EV-0014; code-fact)
- README описывает браузерное Java-приложение с серверным UI на Vaadin Flow. (EV-0015; code-fact)

## Технологии и entrypoints

- Кандидаты языков по именам файлов: Java, TypeScript (heuristic, не структурный разбор)
- dependencies объявляет: @polymer/polymer, @vaadin/bundles, @vaadin/common-frontend, @vaadin/polymer-legacy-adapter, @vaadin/react-components, @vaadin/vaadin-development-mode-detector, @vaadin/vaadin-lumo-styles, @vaadin/vaadin-material-styles, @vaadin/vaadin-themable-mixin, @vaadin/vaadin-usage-statistics, construct-style-sheets-polyfill, date-fns, lit, react, react-dom, react-router (EV-0004; code-fact)
- devDependencies объявляет: @babel/preset-react, @preact/signals-react-transform, @rollup/plugin-replace, @rollup/pluginutils, @types/react, @types/react-dom, @vitejs/plugin-react, glob, magic-string, rollup-plugin-brotli, rollup-plugin-visualizer, strip-css-comments, transform-ast, typescript, vite, vite-plugin-checker, workbox-build, workbox-core, workbox-precaching (EV-0005; code-fact)
- Сборка задаёт Java 21 через Gradle toolchain. (EV-0017; code-fact)
- Gradle объявляет Spring Boot 3.5.0. (EV-0018; code-fact)
- Gradle объявляет Vaadin 24.9.7. (EV-0019; code-fact)
- Точка входа WebEditionApplication запускает приложение Spring Boot. (EV-0023; code-fact)
- Корневой маршрут Vaadin объявлен в AccountsView и использует MainLayout. (EV-0024; code-fact)

## Сборка и тесты

- README документирует запуск через Gradle Wrapper. (EV-0020; code-fact)
- README документирует сборку JAR через Gradle Wrapper. (EV-0021; code-fact)
- Gradle настраивает JUnit Platform. При выборочном просмотре Git не показал отслеживаемых файлов в src/test. Тесты не запускались. (EV-0022; code-fact)
- Обнаруженные manifest/config: build.gradle, settings.gradle, package.json
- Документация в выбранном контексте: README.md
- Запуск приложения/сборки/проверок: not_run; команды из файлов не исполняются.

## Архитектурные ограничения

- README описывает границу View → Service → Generator. Цепочка генерации корреспондентского счёта подтверждена выборочным чтением. Остальные связи требуют адресной проверки. (EV-0032; code-fact)
- README заявляет функциональный паритет с настольным приложением. Паритет не проверялся запуском или сравнением реализаций. (EV-0016; code-fact)

## Возможности среды

- capabilities: {"git": {"status": "available", "reason": "Read-only Git root verified"}, "bootstrap": {"status": "available", "reason": "Python standard library bounded discovery; optional analyzers recorded in map/index.json; project checks not run"}}

## Scope, исключения и неизвестное

- Первоначальный source checkpoint охватывает только выбранные файлы, не весь проект.
- Scope и coverage: {"scope_paths": ["README.md", "build.gradle", "package.json", "settings.gradle", "src/main/java/demo/domain/Currency.java", "src/main/java/demo/generators/AccountGenerator.java", "src/main/java/demo/service/GeneratorService.java", "src/main/java/demo/service/impl/DefaultGeneratorService.java", "src/main/java/demo/web/WebEditionApplication.java", "src/main/java/demo/web/ui/AccountsView.java", "src/main/java/demo/web/ui/MainLayout.java"], "scanned_files": ["README.md", "build.gradle", "package.json", "settings.gradle", "src/main/java/demo/domain/Currency.java", "src/main/java/demo/generators/AccountGenerator.java", "src/main/java/demo/service/GeneratorService.java", "src/main/java/demo/service/impl/DefaultGeneratorService.java", "src/main/java/demo/web/WebEditionApplication.java", "src/main/java/demo/web/ui/AccountsView.java", "src/main/java/demo/web/ui/MainLayout.java"], "excluded_paths": [".DS_Store", ".agents", ".aws", ".azure", ".boto", ".bundle", ".cache", ".cargo", ".codex", ".curlrc", ".docker", ".dockercfg", ".env", ".envrc", ".gem", ".git", ".git-credentials", ".gitconfig", ".gitcookies", ".gnupg", ".gradle", ".htpasswd", ".idea", ".kube", ".kubeconfig", ".m2", ".my.cnf", ".mypy_cache", ".netrc", ".npmrc", ".password-store", ".pg_service.conf", ".pgpass", ".pypirc", ".pytest_cache", ".rclone.conf", ".renviron", ".ruff_cache", ".s3cfg", ".sdd", ".ssh", ".terraform", ".terraformrc", ".vault-token", ".venv", ".wgetrc", ".yarnrc", ".yarnrc.yaml", ".yarnrc.yml", "__MACOSX", "__pycache__", "_netrc", "application_default_credentials.json", "auth.json", "credentials", "credentials.json", "docker-config.json", "dockerconfig.json", "gradle.properties", "id_dsa", "id_ecdsa", "id_ed25519", "id_rsa", "kubeconfig", "local.properties", "node_modules", "nuget.config", "pip.conf", "pip.ini", "screenshots", "secret", "secrets", "secrets.json", "settings-security.xml", "terraform.plan", "terraform.rc", "tfplan"], "unparsed_files": {"README.md": "No enabled structural adapter for this file", "build.gradle": "No enabled structural adapter for this file", "package.json": "No enabled structural adapter for this file", "settings.gradle": "No enabled structural adapter for this file", "src/main/java/demo/domain/Currency.java": "Non-public declaration omitted by api selection; Runtime calls, reflection, dynamic imports and semantic type/binding resolution are unknown", "src/main/java/demo/generators/AccountGenerator.java": "Non-public declaration omitted by api selection; Runtime calls, reflection, dynamic imports and semantic type/binding resolution are unknown", "src/main/java/demo/web/ui/AccountsView.java": "Non-public declaration omitted by api selection; Runtime calls, reflection, dynamic imports and semantic type/binding resolution are unknown", "src/main/java/demo/web/ui/MainLayout.java": "Non-public declaration omitted by api selection; Runtime calls, reflection, dynamic imports and semantic type/binding resolution are unknown"}, "depth": "symbols", "unknown_edges": ["Runtime calls, reflection, dynamic imports and semantic type/binding resolution are unknown"], "completeness": "partial"}
- Partial bounded inventory; unvisited files and directories remain unknown
- Initial inventory is heuristic; optional declaration results and exact gaps are in map/index.json
- Назначение/типы и бизнес-ответственность без evidence остаются unknown; подтверждает человек
- Выбранные структурные декларации — в source shards; динамические связи и совместимость API неизвестны
- Ограниченный inventory (имена, не текст): .gitignore, README.md, build.gradle, gradle, gradlew, gradlew.bat, package.json, settings.gradle, src, tsconfig.json, types.d.ts, vite.config.ts, vite.generated.ts, gradle/wrapper, src/main, src/test, gradle/wrapper/gradle-wrapper.jar, gradle/wrapper/gradle-wrapper.properties, src/main/bundles, src/main/frontend, src/main/java, src/main/resources, src/test/java, src/test/resources
- Пропущенные области/причины: {"src/main/bundles": "directory depth budget: not traversed", "src/main/frontend": "directory depth budget: not traversed", "src/main/java": "directory depth budget: not traversed", "src/main/resources": "directory depth budget: not traversed", "src/test/java": "directory depth budget: not traversed", "src/test/resources": "directory depth budget: not traversed"}

## Начальный набор требований

- Пустой; исходники и наблюдения не превращаются в REQ автоматически.
- Baseline approval и публикация manifest ещё не выполнены.

## Структурные декларации 2.2

- Покрытие: symbols/partial; тела функций, вызовы и runtime-типы не индексируются.
- Анализаторы: {"JDK Compiler Tree API": "21.0.7+6-LTS"}
- Декларации и сигнатуры загружай по ссылкам components/symbols в index.json; семантические descriptions требуют evidence.
