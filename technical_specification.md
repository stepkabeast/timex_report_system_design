# Техническое задание на разработку системы мониторинга посещений на предприятии

## Цель проекта

Разработка веб-сервиса для отображения нарушений распорядка рабочего дня и правил пользования пропускной системой предприятия.

---

## Требования по структуре и функционалу веб-сервиса

### 1. Раздел «Нарушения распорядка»

**Описание:** Отображается таблица представлений нарушений сотрудниками распорядка рабочего дня.

| Поле                   | Описание                         |
|------------------------|----------------------------------|
| №                      | Порядковый номер                 |
| ФИО сотрудника          | Фамилия Имя Отчество              |
| Тип нарушения           | Нарушение графика                |
| Рабочий график сотрудника | Расписание рабочего времени     |
| Дата и время обнаружения нарушения | Когда обнаружено нарушение   |

**Дополнительные требования:**
- Возможность выбрать отчет за определённую дату через календарь.

![Раздел "Нарушение распорядка"](./1.png)
---

### 2. Раздел «Нарушения пропуска»

**Описание:** Представляется таблица нарушений сотрудников пропускного режима.

| Поле            | Описание                          |
|-----------------|-----------------------------------|
| №               | Порядковый номер                  |
| ФИО сотрудника   | Фамилия Имя Отчество               |
| Тип нарушения    | Вид допущенного нарушения пропуска |

**Дополнительные требования:**
- Выбор отчёта за определённый период через календарь.

![Раздел "Нарушение пользования пропуском"](./2.png)
---

### 3. Раздел «Несанкционированный доступ»

**Описание:** Таблица представления случаев несанкционированного доступа сотрудников.

| Поле                     | Описание                            |
|-------------------------|-------------------------------------|
| №                        | Порядковый номер                    |
| ФИО сотрудника            | Фамилия Имя Отчество                 |
| Статус сотрудника         | Например, больничный, увольнение    |
| Тип события пропуска      | Вход, выход                         |
| Дата и время выявления    | Время регистрации инцидента         |

**Дополнительные требования:**
- Календарь для фильтрации по датам.
- Панель статистики по видам событий несанкционированного доступа.

![Раздел "Несанкционированный доступ"](./3.png)

### 4. Дамп БД

```sql
-- 1. СОТРУДНИКИ
CREATE TABLE IF NOT EXISTS "employees" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "created_at" TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    "full_name" VARCHAR(150) NOT NULL,
    "status" VARCHAR(20) CHECK ("status" IN ('active', 'fired', 'vacation', 'sick_leave')),
    UNIQUE("full_name")
);

-- 2. ГРАФИКИ РАБОТЫ (один сотрудник может иметь несколько графиков)
CREATE TABLE IF NOT EXISTS "work_schedules" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "employee_id" INTEGER NOT NULL,
    "schedule_name" VARCHAR(50) DEFAULT 'Основной',
    "work_days" VARCHAR(13) NOT NULL DEFAULT '1,2,3,4,5',
    "start_time" TIME NOT NULL DEFAULT '08:00',
    "end_time" TIME NOT NULL DEFAULT '17:00',
    "is_active" BOOLEAN DEFAULT 1,
    "created_at" TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY ("employee_id") REFERENCES "employees"("id") ON DELETE CASCADE
);

-- 3. СОБЫТИЯ ВХОДА/ВЫХОДА
CREATE TABLE IF NOT EXISTS "access_events" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "employee_id" INTEGER NOT NULL,
    "event_time" DATETIME NOT NULL,
    "event_type" VARCHAR(3) NOT NULL CHECK ("event_type" IN ('IN', 'OUT')),
    "source" VARCHAR(100),
    FOREIGN KEY ("employee_id") REFERENCES "employees"("id") ON DELETE CASCADE
);

-- 4. ОТСУТСТВИЯ
CREATE TABLE IF NOT EXISTS "absences" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "employee_id" INTEGER NOT NULL,
    "type" VARCHAR(30) NOT NULL DEFAULT 'vacation',
    "start_date" DATE NOT NULL,
    "end_date" DATE NOT NULL,
    "description" TEXT,
    FOREIGN KEY ("employee_id") REFERENCES "employees"("id") ON DELETE CASCADE,
    CHECK ("end_date" >= "start_date")
);

-- 5. НАРУШЕНИЯ (основная таблица)
CREATE TABLE IF NOT EXISTS "violations" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "employee_id" INTEGER NOT NULL,
    "date" DATE NOT NULL,
    "type" VARCHAR(30) NOT NULL,
    "description" TEXT,
    "detected_at" TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY ("employee_id") REFERENCES "employees"("id") ON DELETE CASCADE
);

-- 6. ОТЧЕТЫ О НАРУШЕНИЯХ (сводные отчеты)
CREATE TABLE IF NOT EXISTS "violation_reports" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "report_date" DATE NOT NULL,
    "report_type" VARCHAR(50) NOT NULL,
    "created_at" TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE("report_date", "report_type")
);

-- 7. ОТЧЕТЫ: НАРУШЕНИЯ РАСПОРЯДКА
CREATE TABLE IF NOT EXISTS "schedule_violation_reports" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "report_id" INTEGER NOT NULL,
    "employee_id" INTEGER NOT NULL,
    "violation_type" VARCHAR(50) NOT NULL,
    "violation_date" DATE NOT NULL,
    "violation_datetime" DATETIME,
    "minutes_late" INTEGER,
    "recorded_at" TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY ("report_id") REFERENCES "violation_reports"("id") ON DELETE CASCADE,
    FOREIGN KEY ("employee_id") REFERENCES "employees"("id") ON DELETE CASCADE
);

-- 8. ОТЧЕТЫ: НАРУШЕНИЯ ПОЛЬЗОВАНИЯ ПРОПУСКОМ
CREATE TABLE IF NOT EXISTS "pass_violation_reports" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "report_id" INTEGER NOT NULL,
    "employee_id" INTEGER NOT NULL,
    "violation_type" VARCHAR(50) NOT NULL,
    "violation_date" DATE NOT NULL,
    "recorded_at" TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY ("report_id") REFERENCES "violation_reports"("id") ON DELETE CASCADE,
    FOREIGN KEY ("employee_id") REFERENCES "employees"("id") ON DELETE CASCADE
);

-- 9. Создаем индексы для быстрого поиска
CREATE INDEX IF NOT EXISTS "idx_access_events_employee_date" ON "access_events" ("employee_id", DATE("event_time"));
CREATE INDEX IF NOT EXISTS "idx_violations_employee_date" ON "violations" ("employee_id", "date");
CREATE INDEX IF NOT EXISTS "idx_schedule_violations_date" ON "schedule_violation_reports" ("violation_date");
CREATE INDEX IF NOT EXISTS "idx_pass_violations_date" ON "pass_violation_reports" ("violation_date");
CREATE INDEX IF NOT EXISTS "idx_employees_status" ON "employees" ("status");
CREATE INDEX IF NOT EXISTS "idx_work_schedules_active" ON "work_schedules" ("employee_id", "is_active");  
```
