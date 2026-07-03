# LMS Lite — курсовой проект

Корпоративная система обучения сотрудников (практические задания 2.1–2.4).

## Порядок работы

| Этап              | Отчёт      | Статус |
| ----------------- | ---------- | ------ |
| 1. Требования     | `docs/ИЗ1` | ✅     |
| 2. Проектирование | `docs/ИЗ2` | ✅     |
| 3. Разработка     | `docs/ИЗ3` | ✅     |
| 4. Интеграция     | `docs/ИЗ4` | ✅     |

## Запуск приложения

```bash
npm install
npm run install:all
npm run db:push
npm run db:seed
npm run dev
```

- API: http://localhost:3001
- UI: http://localhost:5173

```bash
npm test   # тесты backend + frontend
```
# lms-lite
