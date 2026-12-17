# [INSERT_PROJECT_NAME] Agent Harness

## Изменение проекта

- Найди owner, актуальный reference и проверяемый критерий готовности. Для docs-only reference — изменяемый contract и его реальный consumer; runtime-код нужен только при связи с изменением. Сверяй contract с кодом и проверками; сообщай существенные противоречия, допущения и неизвестные.
- Базовые invariants: `INV-ARCH-1`, `INV-SRP-1`; для нового механизма — `INV-REUSE-1`, для shared/public boundary — `INV-VER-4`. Определения и применимые ID читай адресно в [invariants.md](./docs/architecture/invariants.md).
- Перед новым механизмом или делегированием определи owner и что можно переиспользовать. Выбирай первый вариант, выполняющий contract и invariants: код проекта → стандартный механизм платформы → установленная dependency → минимальный новый код по `INV-REUSE-1`. Write scope не разрешает дублировать или подменять shared owner.
- Меняй необходимое для результата и cleanup, вызванного правкой. Выполни выбранные проверки и обязательные gates; при изменении contract обнови его owner. Workaround, ненужный compatibility shim, duplicate owner или несоразмерное разрастание — повод пересмотреть решение.
- Инструменты и проверки выбирай по конкретному риску, предпочитая настроенные средства проекта. При performance-риске оцени рост работы с данными; заявление об ускорении подтверждай сравнением до и после.

## Где искать контекст

Выбери маршрут задачи и добавь применимые маршруты риска. При известном owner читай нужную секцию и ближайшую проверку; module map нужен при неизвестном owner или новом architecture/ownership решении. Используй актуальный контекст повторно; независимые чтения объединяй. Когда контекста достаточно, действуй. Расширяй чтение только для конкретного неизвестного, противоречия или нового риска.

| Задача / риск | Читать | Invariants |
| --- | --- | --- |
| Существующая phase/step | [docs/phases/README.md](./docs/phases/README.md) → `active/` parent → step | по риску; при closure `INV-VER-*` |
| Создать phase | [Phase Authoring Guide](./docs/phases/PHASE_AUTHORING_GUIDE.md) + [phase template](./docs/phases/templates/phase-template.md) + [step template](./docs/phases/templates/step-template.md) | `INV-ARCH-*`, `INV-VER-*` |
| Переразбить или закрыть phase | [Phase Authoring Guide](./docs/phases/PHASE_AUTHORING_GUIDE.md) + `active/` parent + затронутые steps | `INV-ARCH-*`, `INV-VER-*` |
| Module, API или shared workflow | owning technical doc; неизвестный owner — [module-map.md](./docs/architecture/module-map.md) | по boundary: `INV-BND-*`, `INV-ENTRY-*`, `INV-VER-4` |
| Новое architecture/ownership решение | [module-map.md](./docs/architecture/module-map.md) + затронутый owner | `INV-ARCH-*`, `INV-BND-*` |
| Stack, scripts, env contract, CI, deploy | [Infrastructure](./docs/architecture/infrastructure.md) | `INV-ARCH-*`, `INV-VER-*` |
| Новый pattern/abstraction | [Guidelines](./docs/architecture/guidelines.md) | `INV-REUSE-*` |
| Известная ловушка, incident, повторный баг | [Gotchas](./docs/architecture/gotchas.md) | ID риска из записи |
| External input, types, sensitive output | owning technical doc; неизвестный owner — [module-map.md](./docs/architecture/module-map.md) | `INV-TYPE-*`, `INV-SEC-*` |
| Mutation, transaction, side effect | owning technical doc; неизвестный owner — [module-map.md](./docs/architecture/module-map.md) | `INV-TX-*` |
| Failure path: catch/throw, integration, callback/job, unavailable outcome, log/alert | [Error Handling Boundaries](./docs/architecture/module-map.md#error-handling-boundaries) → project error owner + live failure reference | `INV-ERR-1`, `INV-SEC-1`, применимые `INV-TX-*` |
| Verification/completion | [Definition of Done](./docs/architecture/invariants.md#definition-of-done) + нужная команда в [Infrastructure](./docs/architecture/infrastructure.md#commands) | `INV-VER-*` |
| Завершённая phase | [COMPLETED_PHASES.md](./docs/phases/COMPLETED_PHASES.md) → `completed/` parent | — |
| Неизвестная technical topic | [module-map.md](./docs/architecture/module-map.md) + адресный поиск по code/docs | после нахождения owner |

Применимые `INV-*` находи одним targeted search, не читай весь registry. Маршрут failure path обязателен при соответствующем изменении, включая feature-разработку без skill.

## Ограничения проекта

- Неоднозначность, меняющая contract, ownership или acceptance criteria, требует точечного вопроса после изучения доступного контекста.
- Не читай production .env, secrets, credentials и dumps; используй safe example/template.
- `[INSERT_*]` означает необходимость исследования. Не заполняй факты догадками.
- Ясную локальную правку вне phase/step выполняй сам: отдельный план и дополнительный reviewer не обязательны. Условия создания phase — [Phase Authoring Guide](./docs/phases/PHASE_AUTHORING_GUIDE.md#когда-нужна-фаза).
- Ограничивай вывод команд по [Command execution output](./docs/architecture/infrastructure.md#command-execution-output): шумный вывод — в локальный лог, в контекст — итог и адресная диагностика.
- Skills выбирай по действию, а не упоминанию технологии. Редактирование инструкции не запускает описанный workflow; docs-only не запускает runtime workflow, review skills — только для review/audit.

## Документация

- Ownership и размещение contract — по `INV-ARCH-1`. Index маршрутизирует; phase хранит свой contract/status/verification. Новый doc нужен только отдельному durable contract/read mode; формат и хранение — [Guidelines](./docs/architecture/guidelines.md#оформление-архитектурных-документов).
- Здесь хранятся маршруты, ограничения и стабильные особенности проекта. Статус, история, стек, команды и доменные контракты остаются у профильных owners; ссылки на них разрешены.
- В документации сохраняй contract/boundary, owner/path, phase-local status/evidence, важное why или verification hook. Не дублируй owner text; исключай пересказ, tutorial, журнал и длинные логи.
- `docs/work`, `docs/plans`, `docs/audits`, `task.md` — временный контекст. Проверяй выводы по live code и переноси durable решения в профильный owner.
- Язык документации: `[INSERT_DOCUMENTATION_LANGUAGE]`.
