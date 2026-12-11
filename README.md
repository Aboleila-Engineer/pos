# POS Backend

REST API for a point-of-sale system. It manages a product catalog (with barcode lookup and pagination), saves orders as line items, and returns each order with its items and total.

Built with **Java 17** and **Spring Boot**, backed by **MySQL**.

## Tech stack

- Java 17, Spring Boot 4.2.0
- Spring Web (REST controllers), Spring Data JPA (Hibernate)
- MySQL 8 (`mysql-connector-j`)
- Lombok
- Maven

## Features

- Add, update, delete and page through products
- Barcode stored per product, used by the frontend scanner to find a product instantly
- Save an order as a list of line items in one request; the server computes the order total
- Fetch all orders, or a single order with its items and total
- Product image URL stored per product so the UI can render it directly

## Data model

| Table | Purpose |
| --- | --- |
| `products` | `product_id`, `product_name`, `product_price`, `barcode`, `imgurl` |
| `orders` | `order_id`, `total` |
| `salse` | one row per unit sold: `salse_id`, `product_id`, `order_id`, `created_date` |

An order's total is the sum of the unit prices of its `salse` rows.

## API

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/products/allproducts` | All products |
| `GET` | `/products/getbypage?pagenumber=&pagesize=` | Products, paged |
| `POST` | `/products/adduser` | Create a product |
| `PUT` | `/products/updateproduct` | Update a product |
| `DELETE` | `/products/deleteproduct/{product_id}` | Delete a product |
| `POST` | `/orders/saveorder` | Save an order from a list of line items |
| `GET` | `/orders/getallorders` | All orders with totals |
| `GET` | `/orders/getordersbyid?order_id=` | One order with its items and total |
| `GET` | `/salse/getallsales` | All sales rows |

## Run locally

1. Create the database in MySQL:

   ```sql
   CREATE DATABASE saad_pos;
   ```

2. Set your credentials in `src/main/resources/application.properties`:

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3307/saad_pos?useSSL=false&serverTimezone=UTC
   spring.datasource.username=root
   spring.datasource.password=YOUR_PASSWORD
   ```

3. Run it:

   ```bash
   ./mvnw spring-boot:run
   ```

   The API starts on `http://localhost:8080`. Tables are created automatically on first run (`ddl-auto=update`).

## Frontend

The Angular client lives here: https://github.com/Aboleila-Engineer/posfrontend

## Author

Saad Fakry Saad Ahmed — [GitHub](https://github.com/Aboleila-Engineer)
