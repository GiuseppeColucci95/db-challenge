## LIBRARY DB

## Table name: `books`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- author_id: (BIGINT) - FOREIGN KEY - NOT NULL
- name: VARCHAR(50) - NOT NULL
- description: (TEXT) - NULL
- width: (SMALLINT) - NULL
- height: (SMALLINT) - NULL
- pages: (SMALLINT) - NOT NULL

## Table name: `authors`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- name: VARCHAR(100) - NOT NULL
- age: (SMALLINT) - NULL
- bio: (TEXT) - NULL

## Table name: `borrows`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- book_id: (BIGINT) - FOREIGN KEY - NOT NULL
- user_id: (BIGINT) - FOREIGN KEY - NOT NULL
- start_date: (DATE) - NOT NULL
- end_date: (DATE) - NOT NULL

## Table name: `users`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- name: VARCHAR(50) - NOT NULL
- lastname: VARCHAR(50) - NOT NULL
- cf: CHAR(13) - NOT NULL
- age: (SMALLINT) - NOT NULL

## Table name: `categories`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- name: VARCHAR(50) - NOT NULL
- description: VARCHAR(150) - NOT NULL

## Table name: `book_category`
**Table columns**
- book_id: (BIGINT) - NOT NULL
- category_id: (BIGINT) - NOT NULL
