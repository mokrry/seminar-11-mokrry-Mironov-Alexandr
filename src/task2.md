## Задание 2

1. Удалите старую базу данных, если есть:
    ```shell
    docker compose down
    ```

2. Поднимите базу данных из src/docker-compose.yml:
    ```shell
    docker compose down && docker compose up -d
    ```

3. Обновите статистику:
    ```sql
    ANALYZE t_books;
    ```

4. Создайте полнотекстовый индекс:
    ```sql
    CREATE INDEX t_books_fts_idx ON t_books 
    USING GIN (to_tsvector('english', title));
    ```

5. Найдите книги, содержащие слово 'expert':
    ```sql
    EXPLAIN ANALYZE
    SELECT * FROM t_books 
    WHERE to_tsvector('english', title) @@ to_tsquery('english', 'expert');
    ```
    
    *План выполнения:*
Bitmap Heap Scan on t_books  (cost=21.03..1336.08 rows=750 width=33) (actual time=0.150..0.151 rows=1 loops=1)
   Recheck Cond: (to_tsvector('english'::regconfig, (title)::text) @@ '''expert'''::tsquery)
   Heap Blocks: exact=1
   ->  Bitmap Index Scan on t_books_fts_idx  (cost=0.00..20.84 rows=750 width=0) (actual time=0.138..0.138 rows=1 loops=1)
         Index Cond: (to_tsvector('english'::regconfig, (title)::text) @@ '''expert'''::tsquery)
 Planning Time: 1.244 ms
 Execution Time: 0.195 ms
(7 rows)

    
    *Объясните результат:*

Запрос использует полнотекстовый GIN-индекс t_books_fts_idx, поэтому PostgreSQL не делает полный проход по таблице, а сначала ищет совпадения в индексе: это узел Bitmap Index Scan on t_books_fts_idx. GIN для FTS как раз и создают на to_tsvector(...), чтобы ускорять @@. 

Почему именно Bitmap: GIN индекс возвращает набор подходящих мест (TID’ов), и PostgreSQL складывает их в bitmap (карту). Затем узел Bitmap Heap Scan идёт в таблицу и достаёт реальные строки по этой карте. Это стандартная связка “Bitmap Index Scan → Bitmap Heap Scan”. 

Recheck Cond означает “условие будет/может быть перепроверено при чтении строк из таблицы”. У bitmap-планов это обычная история, особенно если bitmap становится lossy (когда памяти мало и он хранит отметки на уровне страниц). В твоём случае важно, что Heap Blocks: exact=1 — то есть bitmap получился точным (прочитали ровно 1 блок), поэтому перепроверка почти ничего не стоит. 

По факту найдено rows=1: значит в таблице реально есть ровно одна книга, где в title встречается слово expert (у тебя это логично совпадает с Expert PostgreSQL Architecture). Оценка планировщика была rows=750, но оценки могут сильно расходиться с реальностью — это нормально для статистики и текстового поиска.

6. Удалите индекс:
    ```sql
    DROP INDEX t_books_fts_idx;
    ```

7. Создайте таблицу lookup:
    ```sql
    CREATE TABLE t_lookup (
         item_key VARCHAR(10) NOT NULL,
         item_value VARCHAR(100)
    );
    ```

8. Добавьте первичный ключ:
    ```sql
    ALTER TABLE t_lookup 
    ADD CONSTRAINT t_lookup_pk PRIMARY KEY (item_key);
    ```

9. Заполните данными:
    ```sql
    INSERT INTO t_lookup 
    SELECT 
         LPAD(CAST(generate_series(1, 150000) AS TEXT), 10, '0'),
         'Value_' || generate_series(1, 150000);
    ```

10. Создайте кластеризованную таблицу:
     ```sql
     CREATE TABLE t_lookup_clustered (
          item_key VARCHAR(10) PRIMARY KEY,
          item_value VARCHAR(100)
     );
     ```

11. Заполните её теми же данными:
     ```sql
     INSERT INTO t_lookup_clustered 
     SELECT * FROM t_lookup;
     
     CLUSTER t_lookup_clustered USING t_lookup_clustered_pkey;
     ```

12. Обновите статистику:
     ```sql
     ANALYZE t_lookup;
     ANALYZE t_lookup_clustered;
     ```

13. Выполните поиск по ключу в обычной таблице:
     ```sql
     EXPLAIN ANALYZE
     SELECT * FROM t_lookup WHERE item_key = '0000000455';
     ```
     
     *План выполнения:*
 Index Scan using t_lookup_pk on t_lookup  (cost=0.42..8.44 rows=1 width=23) (actual time=0.017..0.017 rows=1 loops=1)
   Index Cond: ((item_key)::text = '0000000455'::text)
 Planning Time: 0.234 ms
 Execution Time: 0.033 ms
(4 rows)
     
     *Объясните результат:*

Здесь выбран Index Scan using t_lookup_pk — это значит, что PostgreSQL пошёл не по всей таблице, а по индексу первичного ключа t_lookup_pk, чтобы найти строку с нужным item_key. Для точечного поиска по = это самый выгодный вариант. 

Почему вообще есть индекс t_lookup_pk: когда ты добавил PRIMARY KEY (item_key), PostgreSQL автоматически создал уникальный B-tree индекс на этот столбец (это и есть t_lookup_pk). 

Строка Index Cond: (item_key = '0000000455') — это условие, которое реально “отрабатывается” на уровне индекса: по нему движок находит ровно нужную запись в дереве индекса. 

По цифрам видно, что всё идеально:

actual rows=1 — нашли 1 строку (как и ожидается по уникальному ключу),

loops=1 — узел выполнялся один раз,

Execution Time: 0.033 ms — очень быстро, потому что не пришлось читать 150k строк таблицы. Что такое cost/rows/width/actual time/loops в плане — это стандартные поля EXPLAIN. 


14. Выполните поиск по ключу в кластеризованной таблице:
     ```sql
     EXPLAIN ANALYZE
     SELECT * FROM t_lookup_clustered WHERE item_key = '0000000455';
     ```
     
     *План выполнения:*
     [Вставьте план выполнения]
     
     *Объясните результат:*
     [Ваше объяснение]

15. Создайте индекс по значению для обычной таблицы:
     ```sql
     CREATE INDEX t_lookup_value_idx ON t_lookup(item_value);
     ```

16. Создайте индекс по значению для кластеризованной таблицы:
     ```sql
     CREATE INDEX t_lookup_clustered_value_idx 
     ON t_lookup_clustered(item_value);
     ```

17. Выполните поиск по значению в обычной таблице:
     ```sql
     EXPLAIN ANALYZE
     SELECT * FROM t_lookup WHERE item_value = 'T_BOOKS';
     ```
     
     *План выполнения:*
     [Вставьте план выполнения]
     
     *Объясните результат:*
     [Ваше объяснение]

18. Выполните поиск по значению в кластеризованной таблице:
     ```sql
     EXPLAIN ANALYZE
     SELECT * FROM t_lookup_clustered WHERE item_value = 'T_BOOKS';
     ```
     
     *План выполнения:*
     [Вставьте план выполнения]
     
     *Объясните результат:*
     [Ваше объяснение]

19. Сравните производительность поиска по значению в обычной и кластеризованной таблицах:
     
     *Сравнение:*
     [Ваше сравнение]