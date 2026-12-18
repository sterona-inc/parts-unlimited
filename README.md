# Parts Unlimited

[![Project](https://img.shields.io/badge/project-Parts%20Unlimited-6e40c9?style=flat-square&logo=github)](https://github.com/orgs/sterona-inc/projects/1)
[![Issues](https://img.shields.io/github/issues/sterona-inc/parts-unlimited?style=flat-square)](https://github.com/sterona-inc/parts-unlimited/issues)
[![DoD](https://img.shields.io/badge/DoD-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-informational?style=flat-square)](.github/ISSUE_TEMPLATE/definition-of-done.md)

> [!TIP]
> Учебный проект для отработки управления работами: иерархия задач, итерации,
> канбан-доска с приоритетами и дорожками, зависимости между задачами и план
> поставки на несколько команд.

## Содержание

- [Структура проекта](#структура-проекта)
- [Поля и статусы](#поля-и-статусы)
- [Как мы работаем](#как-мы-работаем)
- [Определение готовности](#определение-готовности)
- [Календарный план](#календарный-план)
- [Быстрые ссылки](#быстрые-ссылки)

## Структура проекта

| Представление | Назначение | Ссылка |
|---|---|---|
| Backlog | Таблица работ: статус, итерация, срок | [open](https://github.com/orgs/sterona-inc/projects/1/views/1) |
| Board | Канбан: колонки по статусу, дорожки по приоритету | [open](https://github.com/orgs/sterona-inc/projects/1/views/2) |
| Веб-задачи | Выборка задач команды PUL-Web | [open](https://github.com/orgs/sterona-inc/projects/1/views/4) |
| External integrations | Задачи внешней команды | [open](https://github.com/orgs/sterona-inc/projects/1/views/5) |
| Высокий приоритет | Только срочные задачи | [open](https://github.com/orgs/sterona-inc/projects/1/views/6) |
| Roadmap | План поставки по срокам | [open](https://github.com/orgs/sterona-inc/projects/1/views/3) |

![Доска](docs/images/board.png)

## Поля и статусы

| Поле | Значения | Назначение |
|---|---|---|
| `Status` | New → Approved → Committed → QA Doing → QA Done → Done | этап работ (колонки доски) |
| `Priority` | High / Medium / Low | приоритет (дорожки доски) |
| `Team` | PUL-Web / External integrations | команда-исполнитель |
| `Sprint` | Sprint 1…3, Итерация 50, Итерация 51 | итерация |
| `Activity` | Development / Design / Testing | вид работ |
| `Remaining Work` | число | оценка оставшихся часов |
| `Срок` | дата | срок для Roadmap |
| `Lane` | Standard / Ускоренная | отдельная дорожка |

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Approved: владелец продукта подтвердил
    Approved --> Committed: команда взяла в работу
    Committed --> QA_Doing: код готов
    QA_Doing --> QA_Done: проверка пройдена
    QA_Done --> Done: приёмка
    Done --> [*]
```

## Как мы работаем

### Приоритеты

| Приоритет | Задачи |
|---|---|
| High | [#3](https://github.com/sterona-inc/parts-unlimited/issues/3), [#4](https://github.com/sterona-inc/parts-unlimited/issues/4), [#6](https://github.com/sterona-inc/parts-unlimited/issues/6), [#9](https://github.com/sterona-inc/parts-unlimited/issues/9) |
| Medium | [#1](https://github.com/sterona-inc/parts-unlimited/issues/1), [#2](https://github.com/sterona-inc/parts-unlimited/issues/2), [#5](https://github.com/sterona-inc/parts-unlimited/issues/5), [#7](https://github.com/sterona-inc/parts-unlimited/issues/7) |
| Low | [#8](https://github.com/sterona-inc/parts-unlimited/issues/8) |

На доске добавлена группировка **Swimlanes → Priority**: задачи с высоким
приоритетом выносятся в отдельную горизонтальную дорожку.

### Передача задач командам

- поле `Team` показывает текущего исполнителя;
- передача оформляется комментарием в задаче и сменой поля;
- у внешней команды свой план — представление «External integrations».

### Блокеры

Зависимости ведутся штатным механизмом GitHub **blocked by**:

| Задача | Заблокирована | Причина |
|---|---|---|
| [#4](https://github.com/sterona-inc/parts-unlimited/issues/4) | [#9](https://github.com/sterona-inc/parts-unlimited/issues/9) | нужны данные интеграции с доставками |
| [#7](https://github.com/sterona-inc/parts-unlimited/issues/7) | [#6](https://github.com/sterona-inc/parts-unlimited/issues/6) | оптимизировать нечего, пока нет страницы |

Дополнительно ставятся метки `blocked` (заблокирована) и `blocker` (блокирует).

## Определение готовности

- [ ] код прошёл ревью;
- [ ] все тесты проходят;
- [ ] обновлена документация;
- [ ] проверено на тестовом окружении.

Шаблон для новых задач лежит в
[`.github/ISSUE_TEMPLATE/definition-of-done.md`](.github/ISSUE_TEMPLATE/definition-of-done.md).

## Календарный план

```mermaid
gantt
    title План поставки Parts Unlimited
    dateFormat YYYY-MM-DD
    axisFormat %d.%m

    section Основная команда
    Просмотр новых учебников        :done,    p3, 2026-12-01, 2026-12-07
    Недавно просмотренные учебники  :active,  p4, 2026-12-04, 2026-12-09
    Запрос новых учебников          :done,    p5, 2026-12-01, 2026-12-21
    Страница последних учебников    :         p6, 2026-12-09, 2026-12-10
    Оптимизация запроса             :crit,    p7, 2026-12-10, 2026-12-12
    Обучение продуктам              :         p1, 2026-12-01, 2026-12-21

    section External integrations
    Интеграция с корпоративными данными доставок :crit, i50, 2027-01-11, 2027-01-24
    Интеграция с метеорологической службой        :      i51, 2027-02-01, 2027-02-14
```

## Быстрые ссылки

- [Доска](https://github.com/orgs/sterona-inc/projects/1/views/2)
- [Задачи](https://github.com/sterona-inc/parts-unlimited/issues)
- [Веха «Команда в отпуске»](https://github.com/sterona-inc/parts-unlimited/milestones)
- [Основной проект](https://github.com/sterona-inc/software-engineering)

---

<sub>Проект ведётся в рамках лабораторных по программной инженерии.</sub>
