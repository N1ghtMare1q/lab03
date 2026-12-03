# Звіт з лабораторної роботи 3. Модифікація даних та транзакції

**Виконав:** Мельник Станіслав Павлович

**Група:** ІПЗ-33

**Варіант:** Система управління бібліотекою

## Мета роботи

Здобути практичні навички безпечної модифікації даних у реляційних базах даних, опанувати механізми транзакцій для забезпечення цілісності даних, навчитися працювати з обмеженнями цілісності та каскадними операціями при зміні взаємопов'язаних записів.

## Виконання роботи

### Рівень 1. Базові операції модифікації

#### Крок 1. Створення структури бази даних

У базі бібліотеки є чотири таблиці. Первинні ключі ідентифікують записи, зовнішні ключі зв’язують книги з авторами та видачі з книгами й читачами. Обмеження `UNIQUE`, `NOT NULL` і `CHECK` контролюють унікальність, обов’язкові поля та допустимі значення.

Команда створення бази виконується окремо. Далі потрібно підключитися до цієї бази.

```sql
CREATE DATABASE library_lab3;
```

```sql
-- Таблиця авторів
CREATE TABLE authors (
    author_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    birth_year INTEGER CHECK (birth_year >= 1000 AND birth_year <= EXTRACT(YEAR FROM CURRENT_DATE)),
    country VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Таблиця книг
CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    isbn VARCHAR(17) UNIQUE NOT NULL,
    title VARCHAR(200) NOT NULL,
    author_id INTEGER NOT NULL,
    publication_year INTEGER CHECK (publication_year >= 1450),
    genre VARCHAR(50),
    total_copies INTEGER DEFAULT 1 CHECK (total_copies >= 0),
    available_copies INTEGER DEFAULT 1 CHECK (available_copies >= 0),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES authors(author_id) ON DELETE RESTRICT,
    CHECK (available_copies <= total_copies)
);

-- Таблиця читачів
CREATE TABLE readers (
    reader_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    library_card_number VARCHAR(20) UNIQUE NOT NULL,
    registration_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(20) DEFAULT 'Active' CHECK (status IN ('Active', 'Blocked', 'Inactive'))
);

-- Таблиця видач книг
CREATE TABLE lendings (
    lending_id SERIAL PRIMARY KEY,
    book_id INTEGER NOT NULL,
    reader_id INTEGER NOT NULL,
    lending_date DATE DEFAULT CURRENT_DATE,
    due_date DATE NOT NULL,
    return_date DATE,
    FOREIGN KEY (book_id) REFERENCES books(book_id) ON DELETE RESTRICT,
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

**Очікуваний результат.** Запит перевірки має показати таблиці `authors`, `books`, `lendings` і `readers`.

**Фактичний результат.** Перевірка в Supabase повернула чотири таблиці — authors, books, lendings і readers.

![Створення структури бази даних](screenshots/01-create-tables.png)

#### Крок 2. Додавання тестових даних

Початкові записи додаються в порядку, який враховує зовнішні ключі. Спочатку додаються автори, потім книги та читачі. Запис про видачу додається в кроці 4.

```sql
-- Додавання авторів
INSERT INTO authors (first_name, last_name, birth_year, country)
VALUES
    ('Тарас', 'Шевченко', 1814, 'Україна'),
    ('Іван', 'Франко', 1856, 'Україна'),
    ('Леся', 'Українка', 1871, 'Україна'),
    ('Михайло', 'Коцюбинський', 1864, 'Україна'),
    ('Панас', 'Мирний', 1849, 'Україна');

-- Додавання книг
INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
VALUES
    ('978-966-03-4561-2', 'Кобзар', 1, 1840, 'Поезія', 10, 8),
    ('978-966-03-4562-9', 'Захар Беркут', 2, 1883, 'Історична проза', 5, 4),
    ('978-966-03-4563-6', 'Лісова пісня', 3, 1911, 'Драма', 7, 7),
    ('978-966-03-4564-3', 'Тіні забутих предків', 4, 1911, 'Повість', 6, 5),
    ('978-966-03-4565-0', 'Хіба ревуть воли, як ясла повні', 5, 1880, 'Повість', 4, 4);

-- Додавання читачів
INSERT INTO readers (first_name, last_name, email, phone, library_card_number)
VALUES
    ('Олена', 'Петренко', 'olena.petrenko@email.com', '+380501234567', 'LIB-2024-001'),
    ('Андрій', 'Коваленко', 'andrii.kovalenko@email.com', '+380502345678', 'LIB-2024-002'),
    ('Марія', 'Сидоренко', 'maria.sydorenko@email.com', '+380503456789', 'LIB-2024-003'),
    ('Іван', 'Мельник', 'ivan.melnyk@email.com', '+380504567890', 'LIB-2024-004');

SELECT * FROM authors;
SELECT * FROM books;
SELECT * FROM readers;
```

**Очікуваний результат.** Очікується 5 авторів, 5 книг і 4 читачі.

**Фактичний результат.** На скріншотах перевірки видно додані записи про книгу «Кобзар», автора Тараса Шевченка та читачку Олену Петренко. Окремого скріншота початкової вставки немає.



#### Крок 3. Безпечне оновлення записів

Перший `SELECT` показує залишок книги. Умова `WHERE` обмежує оновлення книгою з `book_id = 1` та перевіряє наявність примірників.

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

**Очікуваний результат.** Очікувана зміна кількості доступних примірників «Кобзаря» — з 8 до 7.

**Фактичний результат.** На скріншоті після оновлення й видачі «Кобзар» має 10 примірників загалом і 6 доступних. Проміжний залишок одразу після UPDATE окремо не зафіксовано.

![Безпечне оновлення записів](screenshots/03-safe-update.png)

#### Крок 4. Операції з транзакціями

Видача книги поєднує зменшення залишку та вставку в `lendings`. Вставка використовує ідентифікатор книги, який повернув `UPDATE`. Команда `COMMIT` фіксує обидві зміни.

```sql
BEGIN;

WITH updated_book AS (
    UPDATE books
    SET available_copies = available_copies - 1
    WHERE book_id = 1 AND available_copies > 0
    RETURNING book_id
)
INSERT INTO lendings (book_id, reader_id, due_date)
SELECT book_id, 1, CURRENT_DATE + 14
FROM updated_book;

COMMIT;

SELECT *
FROM lendings
WHERE book_id = 1 AND reader_id = 1;

SELECT book_id, title, available_copies
FROM books
WHERE book_id = 1;
```

**Очікуваний результат.** Очікується запис про видачу першому читачеві на 14 днів і залишок у 6 доступних примірників.

**Фактичний результат.** У Supabase видно видачу №1 книги «Кобзар» Олені Петренко. Після видачі доступно 6 примірників.

![Операції з транзакціями](screenshots/04-transaction-lending.png)

#### Крок 5. Демонстрація ROLLBACK

У блоці 5А спочатку змінюється країна автора, після чого виконується спроба видалити автора з пов’язаною книгою. Після помилки блок 5Б виконується окремо в тому самому з’єднанні.

**5А. Спроба видалення автора**

```sql
BEGIN;

UPDATE authors
SET country = 'Тест відкату'
WHERE author_id = 1;

DELETE FROM authors
WHERE author_id = 1;
```

**5Б. Відкат і перевірка**

```sql
ROLLBACK;

SELECT author_id, first_name, last_name, country
FROM authors
WHERE author_id = 1;
```

**Очікуваний результат.** Очікується помилка зовнішнього ключа. Після `ROLLBACK` запис про автора має залишитися, а поле `country` має знову містити `Україна`.

**Фактичний результат.** Під час спроби видалення отримано помилку зовнішнього ключа 23503. На скріншоті перевірки видно, що Тарас Шевченко залишився в таблиці з країною Україна. Стан книги та видачі зберігся — 6 доступних примірників і 1 видача.



![Перевірка після ROLLBACK](screenshots/05-rollback-check.png)

#### Крок 6. Безпечне видалення

Для перевірки додано неактивного тестового читача. Запит видаляє запис лише за збігом номера картки, статусом Inactive та відсутністю пов’язаних видач.

```sql
INSERT INTO readers (
    first_name, last_name, email, library_card_number, status
)
VALUES (
    'Тестовий', 'Читач', 'lab03-delete@example.com', 'LIB-LAB03-DELETE', 'Inactive'
);

DELETE FROM readers AS r
WHERE r.library_card_number = 'LIB-LAB03-DELETE'
  AND r.status = 'Inactive'
  AND NOT EXISTS (
      SELECT 1 FROM lendings AS l WHERE l.reader_id = r.reader_id
  )
RETURNING r.first_name, r.last_name, r.status;
```

**Фактичний результат.** PostgreSQL видалив один запис. RETURNING повернув «Тестовий Читач» зі статусом Inactive.

![Успішне видалення тестового читача](screenshots/06-safe-delete-success.png)


## Висновки

У роботі розглянуто створення таблиць з обмеженнями цілісності, додавання й оновлення записів, видалення з перевіркою зовнішніх ключів та керування транзакціями через BEGIN, COMMIT і ROLLBACK.

## Посилання на проєкт

[Додати посилання на репозиторій GitHub]

## Додаток А. Скріншоти виконання

Зображення для кожного кроку додаються з папки screenshots.



