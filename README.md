# Домашнее задание к занятию «SQL. Часть 2» - `Щербак С.А.`
   
---

### Задание 1

`Решение:`
```
SELECT 
	COUNT(cust.customer_id) AS coll,
	store.city AS city,
	store.fio_staff AS fio_staff 
FROM sakila.customer cust 
JOIN (SELECT 
	store.store_id,
	CONCAT(staff.first_name, ' ' ,staff.last_name) AS fio_staff,
	city.city 
FROM sakila.store store
JOIN sakila.staff staff ON store.manager_staff_id = staff.staff_id 
JOIN sakila.address address ON store.address_id = address.address_id 
LEFT JOIN sakila.city city ON address.city_id = city.city_id) store ON cust.store_id = store.store_id 
GROUP BY store.city, store.fio_staff
HAVING  COUNT(cust.customer_id) > 300;
```
![Screenshot_01_01](https://github.com/Astorat/homework-12_04/blob/main/Screenshots/Screenshot_01_01.png)

---

### Задание 2

`Решение:`
```
SELECT 
	COUNT(f.film_id) AS coll_films 
FROM sakila.film f
JOIN (SELECT 
	AVG(films.length) AS avr_length 
FROM sakila.film films) AS avr_length
WHERE f.length > avr_length.avr_length;
```
![Screenshot_01_01](https://github.com/Astorat/homework-12_04/blob/main/Screenshots/Screenshot_01_02.png)

---

### Задание 3

`Решение:`
```
SELECT 
	DATE_FORMAT(pey.payment_date, '%M.%Y') AS pey_date,
	SUM(pey.amount) AS pey_sum,
	COUNT(pey.rental_id) AS quantity_rental
FROM sakila.payment pey
GROUP BY pey_date
ORDER BY pey_sum DESC
LIMIT 1;
```
![Screenshot_01_01](https://github.com/Astorat/homework-12_04/blob/main/Screenshots/Screenshot_01_03.png)

---

### Задание 4

`Решение:`
```
SELECT
	CONCAT(staff.first_name, ' ', staff.last_name) AS 'Сатрудник',
	rent.quantity_rental AS 'Количество продаж',
	if(rent.quantity_rental > 8000, 'Да', 'Нет') AS 'Премия'
FROM sakila.staff staff
RIGHT JOIN (SELECT 
	rent.staff_id AS staff_id,
	COUNT(rent.rental_id) AS quantity_rental
FROM sakila.rental rent 
GROUP BY staff_id) rent ON staff.staff_id = rent.staff_id;
```
![Screenshot_01_01](https://github.com/Astorat/homework-12_04/blob/main/Screenshots/Screenshot_01_04.png)

### Задание 5

`Решение:`
```
SELECT 
	film.film_title AS films
FROM (SELECT 
	i.inventory_id AS inventory_id,
	f.title AS film_title
FROM sakila.inventory i 
JOIN sakila.film f ON i.film_id = f.film_id) AS film
LEFT JOIN sakila.rental r ON film.inventory_id = r.inventory_id 
WHERE ISNULL(r.rental_id)
GROUP BY films;
```
![Screenshot_01_01](https://github.com/Astorat/homework-12_04/blob/main/Screenshots/Screenshot_01_05.png)



