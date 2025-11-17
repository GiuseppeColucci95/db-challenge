## FOOD DELIVERY DB

## Table name: `restaurants`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- name: VARCHAR(75) - NOT NULL
- description: (TEXT) - NULL
- address: VARCHAR(100) - NOT NULL
- typology: VARCHAR(50) - NULL

## Table name: `dishes`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- restaurant_id: (BIGINT) - FOREIGN KEY - NOT NULL
- name: VARCHAR(75) - NOT NULL
- description: (TEXT) - NULL
- is_vegan: (BOOLEAN) - NOT NULL
- price: DECIMAL(6, 2) - NOT NULL

## Table name: `orders`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- restaurant_id: (BIGINT) - FOREIGN KEY - NOT NULL
- client_id: (BIGINT) - FOREIGN KEY - NOT NULL
- delivery_id: (BIGINT) - FOREIGN KEY - NOT NULL
- order_date: (DATETIME) - NOT NULL
- price: DECIMAL(6, 2) - NOT NULL

## Table name: `delivery`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- order_id: (BIGINT) - FOREIGN KEY - NOT NULL
- delivery_date: (DATETIME) - NOT NULL
- address: VARCHAR(100) - NOT NULL

## Table name: `clients`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- name: VARCHAR(50) - NOT NULL
- lastname: VARCHAR(50) - NOT NULL
- cf: CHAR(13) - NOT NULL
- phone: VARCHAR(10) - NOT NULL

## Table name: `dish_order`
**Table columns**
- dish_id: (BIGINT) - NOT NULL
- order_id: (BIGINT) - NOT NULL