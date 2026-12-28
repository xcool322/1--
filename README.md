# Лабораторна робота 1. Робота з СУБД PostgreSQL та основи SQL
Здобувач освіти: [Павлик Олександр Олександрович] Група: [ІПЗ-33] Обраний рівень складності: [1]
Виконання завдань
Список таблиць
-- Лабораторна робота №1
-- Рівень 1
-- База даних "ТехноМарт"


-- =====================================
-- 1. ОСНОВНІ SELECT ЗАПИТИ
-- =====================================

-- 1.1. Отримати всі записи з таблиці customers
SELECT * FROM customers;

-- 1.2. Вивести назви товарів та їхні ціни
SELECT product_name, unit_price
FROM products;

-- 1.3. Показати контактні дані співробітників
SELECT first_name, last_name, phone, email
FROM employees;


-- =====================================
-- 2. ПРОСТІ УМОВИ WHERE
-- =====================================

-- 2.1. Знайти всіх клієнтів з міста Київ
SELECT *
FROM customers
WHERE city = 'Київ';

-- 2.2. Вивести товари дорожчі за 25000 грн
SELECT *
FROM products
WHERE unit_price > 25000;

-- 2.3. Показати доставлені замовлення
SELECT *
FROM orders
WHERE order_status = 'delivered';

-- 2.4. Знайти співробітників відділу продажів
SELECT *
FROM employees
WHERE title ILIKE '%продаж%';


-- =====================================
-- 3. СОРТУВАННЯ ORDER BY
-- =====================================

-- 3.1. Товари за зростанням ціни
SELECT *
FROM products
ORDER BY unit_price ASC;

-- 3.2. Клієнти за алфавітом
SELECT *
FROM customers
ORDER BY contact_name ASC;

-- 3.3. Замовлення від найновіших до найстаріших
SELECT *
FROM orders
ORDER BY order_date DESC;


-- =====================================
-- 4. ОБМЕЖЕННЯ LIMIT
-- =====================================

-- 4.1. Десять найдорожчих товарів
SELECT *
FROM products
ORDER BY unit_price DESC
LIMIT 10;

-- 4.2. П'ять останніх замовлень
SELECT *
FROM orders
ORDER BY order_date DESC
LIMIT 5;

-- 4.3. Перші вісім клієнтів за алфавітом
SELECT *
FROM customers
ORDER BY contact_name ASC
LIMIT 8;
Результат: У базі даних створено 8 основних таблиць: categories, customers, employees, order_items, orders, products, regions, suppliers.
Скріншот
screenshots/IMG_20261228_054134_191.jpg


Отримати всі записи з таблиці customers.
SELECT * FROM customers;
Результат: Отримано 15 записів клієнтів, включаючи як фізичних осіб, так і юридичні особи з різних міст України.
Скріншот
[Продовжити для всіх завдань обраного рівня]
Висновки
Самооцінка: [ваша оцінка роботи, 2]
Обгрунтування: [слабко написаний код і мала самооцінка даного учня]
