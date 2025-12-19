# Задание 1: BRIN индексы и bitmap-сканирование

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

4. Создайте BRIN индекс по колонке category:
   ```sql
   CREATE INDEX t_books_brin_cat_idx ON t_books USING brin(category);
   ```

5. Найдите книги с NULL значением category:
   ```sql
   EXPLAIN ANALYZE
   SELECT * FROM t_books WHERE category IS NULL;
   ```
   
   *План выполнения:*
   Bitmap Heap Scan on t_books  (cost=12.00..16.01 rows=1 width=33) (actual time=0.017..0.018 rows=0 loops=1)
   Recheck Cond: (category IS NULL)
   ->  Bitmap Index Scan on t_books_brin_cat_idx  (cost=0.00..12.00 rows=1 width=0) (actual time=0.014..0.014 rows=0 loops=1)
         Index Cond: (category IS NULL)
 Planning Time: 0.642 ms
 Execution Time: 0.058 ms
(6 rows)

   
   *Объясните результат:*
   
Планировщик выбрал Bitmap Index Scan → Bitmap Heap Scan. Логика такая: сначала PostgreSQL сканирует индекс и строит в памяти bitmap (карту), в каких страницах таблицы могут лежать подходящие строки; затем Bitmap Heap Scan читает из таблицы только эти страницы (а не всю таблицу подряд). Это стандартный механизм “bitmap scans”. 

Bitmap Index Scan on t_books_brin_cat_idx: используется BRIN-индекс. BRIN хранит не ссылки на каждую строку, а сводную информацию по диапазонам страниц (block ranges), поэтому он быстро отбрасывает те диапазоны, где условия точно быть не может, и возвращает “кандидатные” диапазоны/страницы в виде bitmap. 

Recheck Cond: (category IS NULL): это ключевой момент. BRIN по природе неточный (lossy), т.к. работает на уровне диапазонов страниц, а не на уровне конкретных строк. Поэтому после того как по индексу выбрали страницы-кандидаты, PostgreSQL перечитывает строки из таблицы и перепроверяет условие (Recheck Cond). Это нормальное поведение для bitmap/BRIN-планов.

Почему rows=0, хотя в плане оценка rows=1: по факту в таблице не нашлось ни одной строки, где category IS NULL. Оценка (rows=1) — это прогноз планировщика по статистике, он не всегда совпадает с реальностью. В твоих тестовых данных category генерируется из массива значений, поэтому NULL действительно может отсутствовать.

По времени всё очень быстро (Execution Time ~0.058 ms), потому что индекс сразу показал, что подходящих страниц почти/совсем нет, и таблицу читать почти не пришлось.

6. Создайте BRIN индекс по автору:
   ```sql
   CREATE INDEX t_books_brin_author_idx ON t_books USING brin(author);
   ```

7. Выполните поиск по категории и автору:
   ```sql
   EXPLAIN ANALYZE
   SELECT * FROM t_books 
   WHERE category = 'INDEX' AND author = 'SYSTEM';
   ```
   
   *План выполнения:*
 Bitmap Heap Scan on t_books  (cost=12.16..2386.57 rows=1 width=33) (actual time=13.538..13.539 rows=0 loops=1)
   Recheck Cond: ((category)::text = 'INDEX'::text)
   Rows Removed by Index Recheck: 150000
   Filter: ((author)::text = 'SYSTEM'::text)
   Heap Blocks: lossy=1225
   ->  Bitmap Index Scan on t_books_brin_cat_idx  (cost=0.00..12.16 rows=76627 width=0) (actual time=0.120..0.121 rows=12250 loops=1)
         Index Cond: ((category)::text = 'INDEX'::text)
   
   *Объясните результат (обратите внимание на bitmap scan):*
   План состоит из двух стадий: Bitmap Index Scan → Bitmap Heap Scan.

Bitmap Index Scan on t_books_brin_cat_idx по BRIN-индексу строит bitmap (карту), какие страницы/строки возможно подходят под category = 'INDEX'.

Bitmap Heap Scan on t_books по этой карте читает данные из таблицы. Это нормальный механизм bitmap-сканов в PostgreSQL. 

Обрати внимание: в плане индекс используется только для category, поэтому сверху написано:
Recheck Cond: (category = 'INDEX')
А условие по автору идёт отдельно как обычный фильтр:
Filter: (author = 'SYSTEM')
То есть автор не помог отфильтровать чтение на стадии индекса — он проверяется уже после чтения строк из таблицы. 

Почему так много лишней работы и почему rows=0, хотя времени ~13 ms:
BRIN — это Block Range Index: он хранит сводку по диапазонам страниц и рассчитан на колонки, которые коррелируют с физическим порядком строк (например, дата/ID, когда данные вставляются “по возрастанию”). Если корреляции нет (значения “перемешаны”), BRIN плохо отсеивает страницы и отдаёт огромный объём кандидатов. 

Самое важное в твоём плане — строки:

Heap Blocks: lossy=1225

Rows Removed by Index Recheck: 150000

Это значит, что bitmap стал lossy: вместо точных “какие именно строки подходят” он хранит “на этой странице может быть что-то подходящее”. Тогда Bitmap Heap Scan вынужден прочитать страницу и перепроверить условие для каждой строки. Именно эти “лишние” строки и считаются в Rows Removed by Index Recheck.

Почему удалено 150000 строк recheck’ом: по факту в таблице вообще нет category = 'INDEX' (у тебя категории вроде Fiction/Science/…). BRIN при плохой отсеиваемости нагенерил много кандидатов, и в итоге при реальной проверке оказалось, что все 150000 строк не подходят → поэтому rows=0. (А условие author='SYSTEM' уже не важно, потому что до него строки “не дожили”.)

8. Получите список уникальных категорий:
   ```sql
   EXPLAIN ANALYZE
   SELECT DISTINCT category 
   FROM t_books 
   ORDER BY category;
   ```
   
   *План выполнения:*
Sort  (cost=3100.14..3100.15 rows=6 width=7) (actual time=29.695..29.697 rows=6 loops=1)
   Sort Key: category
   Sort Method: quicksort  Memory: 25kB
   ->  HashAggregate  (cost=3100.00..3100.06 rows=6 width=7) (actual time=29.648..29.651 rows=6 loops=1)
         Group Key: category
         Batches: 1  Memory Usage: 24kB
         ->  Seq Scan on t_books  (cost=0.00..2725.00 rows=150000 width=7) (actual time=0.007..7.288 rows=150000 loops=1)
 Planning Time: 0.100 ms
 Execution Time: 29.753 ms
(9 rows)

   
   *Объясните результат:*
   План читается снизу вверх:

Seq Scan on t_books — PostgreSQL последовательно прочитал все 150 000 строк, потому что для DISTINCT нужно “увидеть” все значения category, чтобы убрать дубли. Индекс тут обычно не спасает, если нет подходящего индекса/он не даёт выгоды: последовательное чтение часто дешевле, чем прыгать по индексу и потом по таблице. 

HashAggregate (Group Key: category) — из всех строк построил хеш-таблицу по category и оставил только уникальные значения. rows=6 означает, что уникальных категорий получилось 6 (например, 5 базовых + Databases, которую ты проставлял апдейтом). Batches: 1 и маленькая Memory Usage — всё влезло в память, поэтому быстро. 

Sort (Sort Key: category) — после того как уникальные значения получены, их нужно отсортировать из-за ORDER BY category. HashAggregate порядок не гарантирует, поэтому сортировка делается отдельным шагом. Sort Method: quicksort и Memory: 25kB — сортировали всего 6 строк, это почти бесплатно. 


Итог: запрос делает “прочитать всё → собрать уникальные → отсортировать”. Основное время ушло на чтение 150k строк и агрегацию, сортировка на 6 строк занимает копейки.

9. Подсчитайте книги, где автор начинается на 'S':
   ```sql
   EXPLAIN ANALYZE
   SELECT COUNT(*) 
   FROM t_books 
   WHERE author LIKE 'S%';
   ```
   
   *План выполнения:*
Aggregate  (cost=3100.03..3100.05 rows=1 width=8) (actual time=10.960..10.962 rows=1 loops=1)
   ->  Seq Scan on t_books  (cost=0.00..3100.00 rows=14 width=0) (actual time=10.955..10.956 rows=0 loops=1)
         Filter: ((author)::text ~~ 'S%'::text)
         Rows Removed by Filter: 150000
 Planning Time: 0.418 ms
 Execution Time: 10.987 ms
(6 rows)

   *Объясните результат:*
План Aggregate → Seq Scan означает: PostgreSQL прочитал всю таблицу (Seq Scan on t_books), отфильтровал строки по условию author LIKE 'S%', а потом узел Aggregate посчитал COUNT(*) по оставшимся строкам. Это стандартное поведение для COUNT(*) — сначала получить подходящие строки, затем агрегировать. 

Rows Removed by Filter: 150000 говорит, что движок проверил 150000 строк и все 150000 откинул фильтром author LIKE 'S%', поэтому actual rows=0 и итоговый COUNT(*) = 0. Строка “Rows Removed …” показывается именно в EXPLAIN ANALYZE, когда реально видно, сколько строк отфильтровали. 

Почему не использовался индекс (хотя ты делал BRIN по author): BRIN эффективен, когда значения колонки “коррелируют” с физическим порядком строк (данные примерно лежат “кучками” по автору). Если значения распределены случайно, BRIN почти не умеет отсеивать блоки и планировщик часто выбирает Seq Scan.

Почему оценка rows=14, а по факту rows=0: это просто ошибка оценки селективности по статистике — планировщик не обязан угадать точно. EXPLAIN ANALYZE как раз и полезен тем, что показывает расхождение “оценка vs факт”. 
CYBERTEC PostgreSQL | Services & Support

10. Создайте индекс для регистронезависимого поиска:
    ```sql
    CREATE INDEX t_books_lower_title_idx ON t_books(LOWER(title));
    ```

11. Подсчитайте книги, начинающиеся на 'O':
    ```sql
    EXPLAIN ANALYZE
    SELECT COUNT(*) 
    FROM t_books 
    WHERE LOWER(title) LIKE 'o%';
    ```
   
   *План выполнения:*

 Aggregate  (cost=3476.88..3476.89 rows=1 width=8) (actual time=30.220..30.221 rows=1 loops=1)
   ->  Seq Scan on t_books  (cost=0.00..3475.00 rows=750 width=0) (actual time=30.212..30.214 rows=1 loops=1)
         Filter: (lower((title)::text) ~~ 'o%'::text)
         Rows Removed by Filter: 149999
 Planning Time: 0.439 ms
 Execution Time: 30.242 ms
(6 rows)

   *Объясните результат:*
План Aggregate → Seq Scan означает: PostgreSQL прочитал всю таблицу t_books (150 000 строк), для каждой строки посчитал lower(title) и проверил условие LIKE 'o%', после чего узел Aggregate посчитал COUNT(*).
Это видно по строкам:

Seq Scan on t_books ... Filter: (lower(title) ~~ 'o%')

Rows Removed by Filter: 149999 (почти всё отфильтровано)

actual rows=1 (нашлась 1 строка, начинающаяся на “O”, у тебя это как раз "Oracle Core"). 

Почему не использовался индекс t_books_lower_title_idx ON t_books(LOWER(title)), хотя он есть:
Индекс на выражение lower(title) действительно “правильный” для регистронезависимого поиска (это прямо рекомендуемый подход). 

Но для LIKE 'o%' обычного btree-индекса часто недостаточно из-за правил сравнения строк при не-C колляции: чтобы btree надёжно поддерживал префиксный LIKE, обычно используют операторный класс text_pattern_ops / varchar_pattern_ops или индекс с COLLATE "C". Поэтому планировщик может выбрать Seq Scan. 

Почему он вообще решил, что Seq Scan ок: в оценке стоит rows=750 (планировщик думал, что совпадений будет заметно больше), и при такой оценке + небольшом размере таблицы он мог посчитать, что пробежать 150k строк подряд дешевле, чем идти через индекс и делать дополнительные обращения к таблице.

12. Удалите созданные индексы:
    ```sql
    DROP INDEX t_books_brin_cat_idx;
    DROP INDEX t_books_brin_author_idx;
    DROP INDEX t_books_lower_title_idx;
    ```

13. Создайте составной BRIN индекс:
    ```sql
    CREATE INDEX t_books_brin_cat_auth_idx ON t_books 
    USING brin(category, author);
    ```

14. Повторите запрос из шага 7:
    ```sql
    EXPLAIN ANALYZE
    SELECT * FROM t_books 
    WHERE category = 'INDEX' AND author = 'SYSTEM';
    ```
   
   *План выполнения:*
    Bitmap Heap Scan on t_books  (cost=12.16..2386.57 rows=1 width=33) (actual time=0.967..0.968 rows=0 loops=1)
   Recheck Cond: (((category)::text = 'INDEX'::text) AND ((author)::text = 'SYSTEM'::text))
   Rows Removed by Index Recheck: 8856
   Heap Blocks: lossy=73
   ->  Bitmap Index Scan on t_books_brin_cat_auth_idx  (cost=0.00..12.16 rows=76627 width=0) (actual time=0.030..0.031 rows=730 loops=1)
         Index Cond: (((category)::text = 'INDEX'::text) AND ((author)::text = 'SYSTEM'::text))
 Planning Time: 0.299 ms

   
   *Объясните результат:*
   План снова bitmap-типa:
Bitmap Index Scan по индексу строит в памяти bitmap (карту), какие страницы таблицы могут содержать подходящие строки, а Bitmap Heap Scan потом читает по этой карте данные из самой таблицы. 

Главное отличие от шага 7: теперь используется составной BRIN-индекс t_books_brin_cat_auth_idx (category, author), поэтому условие по двум колонкам попало прямо в Index Cond:
Index Cond: (category='INDEX' AND author='SYSTEM')
Мультиколоночный BRIN умеет работать с условиями по любому подмножеству своих колонок, и в твоём случае он сразу пытается отсеять блоки по обоим условиям. 

Почему Recheck Cond всё равно есть:
BRIN — lossy индекс (он хранит “сводку” по диапазонам страниц, а не точные указатели на строки). Поэтому Postgres сначала находит кандидатные страницы, а затем перепроверяет условие на реальных строках таблицы — это и есть Recheck Cond. 

Heap Blocks: lossy=73 означает, что bitmap получился частично неточным на уровне страниц (вместо “точных строк” помечаются целые страницы). Тогда при Bitmap Heap Scan PostgreSQL вынужден читать страницу и проверять строки вручную. Такое “lossy bitmap” обычно связано с тем, что bitmap-структура оптимизируется/уплотняется, если ей тесно в рабочей памяти (work_mem). 

Rows Removed by Index Recheck: 8856: из строк, которые попали в кандидаты по bitmap, 8856 строк были отброшены именно на этапе перепроверки (то есть индекс “на уровне блоков” сказал “возможно”, но строка не подошла). Это типично для lossy bitmap и/или lossy индексов вроде BRIN. 

Почему стало сильно быстрее, чем в шаге 7:
В шаге 7 BRIN по одной category дал огромный пул кандидатов (и ты перепроверил очень много строк). Здесь составной BRIN оказался заметно более “селективным”: кандидатов меньше (rows=730 на bitmap-скане, lossy блоков всего 73), поэтому перепроверка тоже меньше (8856 вместо гигантского числа ранее) → отсюда ~0.97 ms вместо ~13.5 ms.

Итог по результату: rows=0 — подходящих книг всё равно нет (значения 'INDEX' и 'SYSTEM' в твоих данных, похоже, не встречаются), но важно, что план показывает работу составного BRIN + bitmap scan и то, как уменьшается объём перепроверок по сравнению с одиночным индексом.