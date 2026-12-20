# Звіт з лабораторної роботи 3. Модифікація даних та транзакції

**Виконав:** Пахольчук Максим
**Група:** ІПЗ-33
**Варіант:** Система управління бібліотекою
**Обраний рівень складності:** 2

## Мета роботи

Здобути практичні навички безпечної модифікації даних у реляційних базах даних, опанувати механізми транзакцій для забезпечення цілісності даних, навчитися працювати з обмеженнями цілісності та каскадними операціями при зміні взаємопов'язаних записів.

---

## Рівень 1. Базові операції модифікації

### Крок 1. Створення структури бази даних

База бібліотеки складається з чотирьох таблиць:
- `authors` (автори),
- `books` (книги),
- `readers` (читачі),
- `lendings` (видачі книг).

Первинні ключі (`PRIMARY KEY`) ідентифікують записи, зовнішні ключі (`FOREIGN KEY`) зв'язують книги з авторами, а видачі з книгами та читачами. Обмеження `UNIQUE`, `NOT NULL` і `CHECK` контролюють унікальність, обов'язкові поля та допустимі значення. Для зовнішніх ключів задано `ON DELETE RESTRICT`: не можна видалити автора, книгу чи читача, на яких є посилання.

> **Примітка про середовище.** У Supabase окрему базу створювати не потрібно: усі таблиці створюються в наявній базі `postgres` (схема `public`). Команда `CREATE DATABASE library_lab3;` потрібна лише для локального PostgreSQL (psql/pgAdmin), де після неї слід підключитися до нової бази.

```sql
-- Лише для локального PostgreSQL (у Supabase пропустити):
-- CREATE DATABASE library_lab3;

-- Таблиця авторів
CREATE TABLE authors (
    author_id   SERIAL PRIMARY KEY,
    first_name  VARCHAR(50) NOT NULL,
    last_name   VARCHAR(50) NOT NULL,
    birth_year  INTEGER CHECK (birth_year >= 1000
                           AND birth_year <= EXTRACT(YEAR FROM CURRENT_DATE)),
    country     VARCHAR(50),
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Таблиця книг
CREATE TABLE books (
    book_id          SERIAL PRIMARY KEY,
    isbn             VARCHAR(17) UNIQUE NOT NULL,
    title            VARCHAR(200) NOT NULL,
    author_id        INTEGER NOT NULL,
    publication_year INTEGER CHECK (publication_year >= 1450),
    genre            VARCHAR(50),
    total_copies     INTEGER DEFAULT 1 CHECK (total_copies >= 0),
    available_copies INTEGER DEFAULT 1 CHECK (available_copies >= 0),
    created_at       TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES authors(author_id) ON DELETE RESTRICT,
    CHECK (available_copies <= total_copies)
);

-- Таблиця читачів
CREATE TABLE readers (
    reader_id           SERIAL PRIMARY KEY,
    first_name          VARCHAR(50) NOT NULL,
    last_name           VARCHAR(50) NOT NULL,
    email               VARCHAR(100) UNIQUE NOT NULL,
    phone               VARCHAR(20),
    library_card_number VARCHAR(20) UNIQUE NOT NULL,
    registration_date   DATE DEFAULT CURRENT_DATE,
    status              VARCHAR(20) DEFAULT 'Active'
                        CHECK (status IN ('Active', 'Blocked', 'Inactive'))
);

-- Таблиця видач книг
CREATE TABLE lendings (
    lending_id   SERIAL PRIMARY KEY,
    book_id      INTEGER NOT NULL,
    reader_id    INTEGER NOT NULL,
    lending_date DATE DEFAULT CURRENT_DATE,
    due_date     DATE NOT NULL,
    return_date  DATE,
    FOREIGN KEY (book_id)   REFERENCES books(book_id)     ON DELETE RESTRICT,
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id) ON DELETE RESTRICT,
    CHECK (due_date > lending_date),
    CHECK (return_date IS NULL OR return_date >= lending_date)
);

-- Перевірка створених таблиць
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_name IN ('authors', 'books', 'readers', 'lendings')
ORDER BY table_name;
```

**Очікуваний результат.** Запит перевірки повертає чотири таблиці: `authors`, `books`, `lendings`, `readers`.

---

### Крок 2. Додавання тестових даних

Дані додаються в порядку, який враховує зовнішні ключі: спочатку автори, потім книги та читачі. Запис про видачу додається в кроці 4. Ідентифікатори `author_id` у вставці книг (1–5) відповідають порядку додавання авторів, бо `SERIAL` починає відлік з 1 на порожній таблиці.

```sql
-- Додавання авторів
INSERT INTO authors (first_name, last_name, birth_year, country)
VALUES
    ('Тарас',    'Шевченко',     1814, 'Україна'),
    ('Іван',     'Франко',       1856, 'Україна'),
    ('Леся',     'Українка',     1871, 'Україна'),
    ('Михайло',  'Коцюбинський', 1864, 'Україна'),
    ('Панас',    'Мирний',       1849, 'Україна');

-- Додавання книг
INSERT INTO books (isbn, title, author_id, publication_year, genre,
                   total_copies, available_copies)
VALUES
    ('978-966-03-4561-2', 'Кобзар',                           1, 1840, 'Поезія',          10, 8),
    ('978-966-03-4562-9', 'Захар Беркут',                     2, 1883, 'Історична проза',  5, 4),
    ('978-966-03-4563-6', 'Лісова пісня',                     3, 1911, 'Драма',            7, 7),
    ('978-966-03-4564-3', 'Тіні забутих предків',             4, 1911, 'Повість',          6, 5),
    ('978-966-03-4565-0', 'Хіба ревуть воли, як ясла повні',  5, 1880, 'Повість',          4, 4);

-- Додавання читачів
INSERT INTO readers (first_name, last_name, email, phone, library_card_number)
VALUES
    ('Олена',  'Петренко',  'olena.petrenko@email.com',   '+380501234567', 'LIB-2024-001'),
    ('Андрій', 'Коваленко', 'andrii.kovalenko@email.com', '+380502345678', 'LIB-2024-002'),
    ('Марія',  'Сидоренко', 'maria.sydorenko@email.com',  '+380503456789', 'LIB-2024-003'),
    ('Іван',   'Мельник',   'ivan.melnyk@email.com',      '+380504567890', 'LIB-2024-004');

-- Перевірка вставки
SELECT * FROM authors;
SELECT * FROM books;
SELECT * FROM readers;
```

**Очікуваний результат.** У таблицях 5 авторів, 5 книг і 4 читачі. Усі читачі мають статус `Active` (значення за замовчуванням).

---

### Крок 3. Безпечне оновлення записів

Перший `SELECT` показує залишок книги до зміни. Умова `WHERE` обмежує оновлення лише книгою з `book_id = 1`, а умова `available_copies > 0` не дозволяє зробити залишок від'ємним. Без `WHERE` оновилися б усі рядки таблиці.

```sql
-- Перевірка перед оновленням
SELECT book_id, title, available_copies
FROM books
WHERE book_id = 1;

-- Оновлення кількості доступних примірників
UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0;

-- Перевірка результату
SELECT book_id, title, available_copies
FROM books
WHERE book_id = 1;
```

**Очікуваний результат.** Кількість доступних примірників «Кобзаря» зменшується з 8 до 7 (всього примірників, як і раніше, 10).

---

### Крок 4. Операції з транзакціями

Видача книги складається з двох пов'язаних дій: зменшення залишку в `books` і додавання запису в `lendings`. Їх об'єднано в одну транзакцію, щоб вони виконалися обидві або жодна. Вставка бере `book_id` із результату `UPDATE ... RETURNING`: якщо вільних примірників немає, `UPDATE` нічого не змінить, тож і запис про видачу не створиться. Команда `COMMIT` фіксує обидві зміни.

```sql
BEGIN;

WITH updated_book AS (
    UPDATE books
    SET available_copies = available_copies - 1
    WHERE book_id = 1 AND available_copies > 0
    RETURNING book_id
)
INSERT INTO lendings (book_id, reader_id, due_date)
SELECT book_id, 1, CURRENT_DATE + 14   -- читач №1, повернути через 14 днів
FROM updated_book;

COMMIT;

-- Перевірка
SELECT *
FROM lendings
WHERE book_id = 1 AND reader_id = 1;

SELECT book_id, title, available_copies
FROM books
WHERE book_id = 1;
```

**Очікуваний результат.** З'являється видача №1: книга «Кобзар» (`book_id = 1`), читач Олена Петренко (`reader_id = 1`), строк повернення через 14 днів, `return_date` порожня. Доступних примірників «Кобзаря» стає 6 (було 7 після кроку 3).

---

### Крок 5. Демонстрація ROLLBACK

**5А. Відкат транзакції.** Усередині транзакції змінюємо країну автора. У межах транзакції зміна видна, але після `ROLLBACK` вона зникає. Усі команди виконуються одним запуском, щоб транзакція не розірвалась між запусками (SQL Editor Supabase може завершувати сесію після кожного запуску).

```sql
BEGIN;

UPDATE authors
SET country = 'Тест відкату'
WHERE author_id = 1;

-- Усередині транзакції зміна видна
SELECT author_id, last_name, country
FROM authors
WHERE author_id = 1;

ROLLBACK;

-- Після відкату повернулося початкове значення
SELECT author_id, last_name, country
FROM authors
WHERE author_id = 1;
```

**Очікуваний результат.** Перший `SELECT` показує країну «Тест відкату», другий, після `ROLLBACK`, показує «Україна».

**5Б. Порушення зовнішнього ключа.** Спробуємо видалити автора, у якого є книга.

```sql
DELETE FROM authors
WHERE author_id = 1;
```

**Очікуваний результат.** PostgreSQL повертає помилку порушення зовнішнього ключа (код `23503`): запис автора залишається, бо на нього посилається таблиця `books` (`ON DELETE RESTRICT`). Це підтверджує, що обмеження цілісності захищають дані від втрати зв'язків.

**5В. Перевірка, що нічого не змінилося.**

```sql
SELECT author_id, first_name, last_name, country FROM authors WHERE author_id = 1;
SELECT book_id, title, available_copies FROM books WHERE book_id = 1;
SELECT COUNT(*) AS lendings_count FROM lendings;
```

**Очікуваний результат.** Тарас Шевченко залишився в таблиці з країною «Україна»; у «Кобзаря» 6 доступних примірників; у `lendings` один запис.

---

### Крок 6. Безпечне видалення

Спочатку додаємо тестового неактивного читача. Далі видаляємо його лише за збігом трьох умов: номер картки, статус `Inactive` і відсутність пов'язаних видач (`NOT EXISTS`). `RETURNING` одразу показує, що саме видалено.

```sql
INSERT INTO readers (first_name, last_name, email, library_card_number, status)
VALUES ('Тестовий', 'Читач', 'lab03-delete@example.com', 'LIB-LAB03-DELETE', 'Inactive');

DELETE FROM readers AS r
WHERE r.library_card_number = 'LIB-LAB03-DELETE'
  AND r.status = 'Inactive'
  AND NOT EXISTS (
      SELECT 1 FROM lendings AS l WHERE l.reader_id = r.reader_id
  )
RETURNING r.first_name, r.last_name, r.status;
```

**Очікуваний результат.** Видаляється один запис. `RETURNING` повертає «Тестовий Читач» зі статусом `Inactive`. Читачі з реальними видачами цим запитом видалені бути не можуть.

---

## Висновки

У роботі я створив структуру бібліотечної бази з первинними й зовнішніми ключами та обмеженнями `UNIQUE`, `NOT NULL`, `CHECK`, додав тестові дані з урахуванням порядку залежностей і безпечно змінював записи, завжди обмежуючи `UPDATE` та `DELETE` умовою `WHERE`. Транзакція `BEGIN ... COMMIT` об'єднала зменшення залишку книги та створення видачі в одну неподільну операцію. `ROLLBACK` скасовує незафіксовані зміни, а `ON DELETE RESTRICT` не дає видалити автора з існуючими книгами (помилка `23503`). Видалення з перевіркою `NOT EXISTS` і `RETURNING` дозволило безпечно прибрати лише тестовий запис.
