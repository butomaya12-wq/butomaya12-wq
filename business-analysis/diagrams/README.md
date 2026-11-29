# BPMN 2.0 и UML — аналитические модели

**Автор кейсов: Майя Буто · 2026**

Редактируемые модели и векторные превью к [портфолио бизнес-анализа](../README.md). Модели показывают декомпозицию процесса, варианты использования, ответственность и интеграционную архитектуру. Это портфолийные модели, а не утверждённые заказчиком регламенты или доказательство внедрения всех описанных этапов.

| Диаграмма | Что показывает | Исходник | Превью |
|---|---|---|---|
| Электронный замер — BPMN 2.0 | Заявка, назначение ответственных, замер и проверка, ветки возврата, смета, согласование, оформление заказа | [BPMN XML](measurement-order-process.bpmn) | [BPMN SVG (полный размер)](measurement-order-bpmn.svg) · [Обзор процесса](measurement-order-overview.svg) |
| Электронный замер — UML Use Case | Роли замерщика и менеджера, ввод, проверка, утверждение | [PlantUML](measurement-use-case.puml) | [SVG](measurement-use-case.svg) |
| Beauty AI Agent — UML Use Case | Сценарии клиента и специалиста, эскалация и уведомления | [PlantUML](beauty-use-case.puml) | [SVG](beauty-use-case.svg) |
| Beauty AI Agent — UML Component Diagram | Instagram, ManyChat, n8n, AI Agent, Google Sheets и Telegram | [PlantUML](beauty-components.puml) | [SVG](beauty-components.svg) |

## 1. Электронный замер — BPMN 2.0

[Открыть полную BPMN-диаграмму в SVG](measurement-order-bpmn.svg). В ней сохранены координаты BPMN DI из исходного редактора.

![BPMN 2.0 — процесс оформления заказа](measurement-order-bpmn.svg)

Для быстрого чтения: [компактная обзорная схема процесса](measurement-order-overview.svg) (это визуализация связей, не нотация BPMN).

**Исходник:** [measurement-order-process.bpmn](measurement-order-process.bpmn). Экспорт bpmn.io, сохранена структура авторской модели с исправлением опечаток в названиях задач. Модель содержит стартовое событие, задачи, три исключающих шлюза, обратные переходы и два конечных события. Дорожки (swimlanes) в этой версии не выделены. Файл не предназначен для исполнения в BPMN-движке.

**Проверка:** XML читается; ссылки переходов и граф достижимости проверены. Полная формальная семантическая валидация BPMN, клиентское согласование и эксплуатационные метрики не заявляются. Модель сквозного оформления заказа включает шаги вне границ реализованной V1.

## 2. Электронный замер — UML Use Case

![UML Use Case — система электронных замеров](measurement-use-case.svg)

[Исходник PlantUML](measurement-use-case.puml) · [Аналитический кейс](../01-field-measurement.md).

## 3. Beauty AI Agent — UML Use Case

![UML Use Case — Beauty AI Agent](beauty-use-case.svg)

[Исходник PlantUML](beauty-use-case.puml). Восстановлен по предоставленной диаграмме вариантов использования.

## 4. Beauty AI Agent — UML Component Diagram

![UML Component Diagram — Beauty AI Agent](beauty-components.svg)

[Исходник PlantUML](beauty-components.puml) · [Аналитический кейс](../03-customer-workflows.md).

Модель восстановлена по предоставленному финальному изображению: n8n — интеграционный узел между ManyChat, AI Agent, Google Sheets и Telegram. Связи обозначают взаимодействие компонентов, а не направление вызовов API или проверенный экспорт workflow.

## Как открыть исходники

- `.bpmn`: открыть в редакторе [bpmn.io](https://demo.bpmn.io/) или совместимом BPMN-редакторе.
- `.puml`: открыть в PlantUML-редакторе или IDE с расширением PlantUML.
- `.svg`: просматривать прямо на GitHub или в браузере с масштабированием. SVG-превью UML подготовлены по содержанию исходников; это не экспорт PlantUML-движка.

[← К портфолио бизнес-анализа](../README.md)
