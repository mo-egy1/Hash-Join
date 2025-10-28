# Реализация алгоритма Hash Join в PostgreSQL 15.2

## 1. Цель и описание задачи

Цель данного отчёта — описать реализацию алгоритма **Hash Join** в системе управления базами данных **PostgreSQL 15.2**.  
Hash Join — один из ключевых методов выполнения соединений таблиц по равенству (`=`).  

Отчёт включает:
- Алгоритм работы и этапы выполнения;
- Реализацию в исходном коде PostgreSQL;
- Внутреннюю структуру хеш-таблицы;
- Обработку `NULL`;
- Поведение при нехватке памяти;
- Ссылки на исходный код PostgreSQL 15.2.

---

## 2. Общий принцип работы Hash Join

Hash Join применяется, когда условие соединения имеет вид:

```sql
SELECT * FROM t1 JOIN t2 ON t1.key = t2.key;
```

Типичный план выполнения:
```
Hash Join
  Hash Cond: (t1.a = t2.a)
  -> Seq Scan on t1
  -> Hash
       -> Seq Scan on t2
```

### 🔹 Алгоритм состоит из двух фаз:
1. **Build Phase** — создаётся хеш-таблица из внутренней таблицы (`t2`).
2. **Probe Phase** — сканируется внешняя таблица (`t1`) и выполняется поиск совпадений по хешу.

Такой подход минимизирует количество сравнений и обеспечивает высокую производительность при больших объёмах данных.

---

## 3. Реализация алгоритма в PostgreSQL

Hash Join реализован в исходных файлах:
- `src/backend/executor/nodeHash.c`
- `src/backend/executor/nodeHashjoin.c`

| Этап | Файл | Основные функции |
|------|------|------------------|
| Построение и вставка в хеш | `nodeHash.c` | [`ExecHashTableCreate`](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHash.c#L183), [`ExecHashTableInsert`](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHash.c#L490) |
| Выполнение соединения | `nodeHashjoin.c` | [`ExecHashJoin`](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHashjoin.c#L141) |
| Управление батчами | `nodeHash.c`, `nodeHashjoin.c` | [`ExecHashIncreaseNumBatches`](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHash.c#L1037), [`ExecHashJoinNewBatch`](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHashjoin.c#L879) |

---

### 🔹 Build Phase

1. Вызов [`ExecHashTableCreate`](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHash.c#L183) создаёт структуру `HashJoinTable` и выделяет память под бакеты.  
2. Каждая строка внутренней таблицы (`t2`) обрабатывается:
   - вычисляется хеш (`ExecHashGetHashValue`);
   - создаётся элемент `HashJoinTuple`;
   - вставляется в нужный бакет (`ExecHashTableInsert`).

Пример расчёта бакета:
```c
bucketno = hashvalue & (hashtable->nbuckets - 1);
```

---

### 🔹 Probe Phase

Функция [`ExecHashJoin`](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHashjoin.c#L141)  
сканирует внешнюю таблицу (`t1`) и для каждой строки:
1. Вычисляет хеш ключа;
2. Находит соответствующий бакет;
3. Проверяет строки на равенство (`ExecQual`);
4. Возвращает пары, удовлетворяющие условию соединения.

---

## 4. Внутренняя структура хеш-таблицы

Hash Join использует собственную реализацию хеш-таблицы, основанную на связных списках.

| Структура | Назначение | Определение |
|------------|-------------|-------------|
| [`HashJoinTable`](https://github.com/postgres/postgres/blob/REL_15_2/src/include/executor/hashjoin.h#L74) | Главная структура, содержит массив бакетов, параметры и статистику. | `src/include/executor/hashjoin.h` |
| [`HashJoinTuple`](https://github.com/postgres/postgres/blob/REL_15_2/src/include/executor/hashjoin.h#L165) | Узел списка в бакете, хранит строку и хеш. | `src/include/executor/hashjoin.h` |
| `HashMemoryChunk` | Управляет памятью для хранения строк. | `src/backend/executor/nodeHash.c` |

Пример логики вставки:
```c
bucketno = hashvalue & (hashtable->nbuckets - 1);
```

Хеш-таблица динамически расширяется, но ограничивается параметром `work_mem`.

---

## 5. Обработка значений NULL

Значения `NULL` не участвуют в соединении, так как `NULL ≠ NULL` по стандарту SQL.

Функция [`ExecHashGetHashValue`](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHash.c#L818):
```c
if (hasNull)
    *hashvalue = 0;
```
Если ключ содержит `NULL`, строка не вставляется в хеш-таблицу.  
То же правило применяется при фазе Probe: строки с `NULL` не участвуют в поиске совпадений.

---

## 6. Работа при нехватке памяти

Если объём данных превышает значение `work_mem`, PostgreSQL включает **батчевый режим** (batch mode).

### Механизм работы:
1. При переполнении памяти вызывается [`ExecHashIncreaseNumBatches`](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHash.c#L1037).  
2. Данные делятся на батчи:
   ```c
   batchno = hashvalue % nbatch;
   ```
3. Строки неактивных батчей сохраняются во временные файлы через [`BufFile`](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/storage/file/buffile.c).  
4. После завершения одного батча PostgreSQL очищает память и загружает следующий (`ExecHashJoinNewBatch`).

Этот подход обеспечивает стабильную работу даже при больших объёмах данных и ограниченной памяти.

---

## 7. Основные ссылки на исходный код PostgreSQL 15.2

| Компонент | Файл / Функция | Ссылка |
|------------|----------------|--------|
| Основная логика Hash Join | `nodeHashjoin.c` | [смотреть код](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHashjoin.c) |
| Создание хеш-таблицы | `ExecHashTableCreate()` | [смотреть код](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHash.c#L183) |
| Вставка в хеш | `ExecHashTableInsert()` | [смотреть код](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHash.c#L490) |
| Получение хеша | `ExecHashGetHashValue()` | [смотреть код](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHash.c#L818) |
| Увеличение числа батчей | `ExecHashIncreaseNumBatches()` | [смотреть код](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHash.c#L1037) |
| Переход между батчами | `ExecHashJoinNewBatch()` | [смотреть код](https://github.com/postgres/postgres/blob/REL_15_2/src/backend/executor/nodeHashjoin.c#L879) |

---

## 8. Итоговые выводы

- **Hash Join** — эффективный двухфазный алгоритм соединения таблиц.  
- Реализация в PostgreSQL 15.2 использует структуры `HashJoinTable` и `HashJoinTuple` для оптимального хранения данных.  
- `NULL` корректно исключаются из обработки.  
- При нехватке памяти алгоритм автоматически переходит в батчевый режим.  
- Код модульный и легко расширяемый, обеспечивая масштабируемость и стабильность системы.

---

 **Вывод:**  
Hash Join в PostgreSQL 15.2 — надёжный и масштабируемый алгоритм, обеспечивающий высокую производительность при работе с большими объёмами данных.  
Его гибкая архитектура и поддержка временных файлов делают реализацию одной из самых устойчивых в мире СУБД.
