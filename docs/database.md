# Документація бази даних Library System

## Опис таблиць

### users
Зберігає інформацію про користувачів системи. Поля: id (PK), email (унікальний), password_hash, first_name, last_name, role (admin/user), created_at.

### books
Зберігає інформацію про книги. Поля: id (PK), title, author, isbn (унікальний), description, available (boolean), created_at.

### borrowings
Фіксує видачу книг користувачам. Поля: id (PK), book_id (FK → books.id), user_id (FK → users.id), borrow_date, due_date, return_date, status (active/returned).

### reviews
Зберігає відгуки користувачів на книги. Поля: id (PK), book_id (FK → books.id), user_id (FK → users.id), rating (1-5), comment, created_at.

## Зв'язки між таблицями

| Таблиця A | Таблиця B | Тип зв'язку | FK-поле / проміжна таблиця |
|-----------|-----------|-------------|----------------------------|
| users     | borrowings| 1:N         | borrowings.user_id → users.id |
| books     | borrowings| 1:N         | borrowings.book_id → books.id |
| books     | reviews   | 1:N         | reviews.book_id → books.id |
| users     | reviews   | 1:N         | reviews.user_id → users.id |

## Нормалізація (1NF, 2NF, 3NF)

### 1NF
Чи є поля, що містять списки або множинні значення?  
**Відповідь:** Ні. Всі поля атомарні.

### 2NF
Чи є атрибути, що залежать не від всього первинного ключа?  
**Відповідь:** Ні. У всіх таблицях первинний ключ – одне поле `id`.

### 3NF
Чи є атрибути, що залежать один від одного, а не від первинного ключа (транзитивні залежності)?  
**Відповідь:** Ні. Всі неключові атрибути залежать безпосередньо від `id`.

## Посилання на ER-діаграму
![ER-діаграма](./er-diagram.png)

## Як застосувати схему
```bash
psql -U your_user -d your_database -f docs/database/schema.sql