## SOCIAL DB

## Table name: `users`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- name: VARCHAR(50) - NOT NULL
- lastname: VARCHAR(50) - NOT NULL
- nickname: VARCHAR(50) - NOT NULL
- password: VARCHAR(50) - NOT NULL
- age: (TINYINT) - NOT NULL
- phone: VARCHAR(10) - NOT NULL
- mail: VARCHAR(50) - NOT NULL

## Table name: `posts`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- user_id: (BIGINT) - FOREIGN KEY - NOT NULL
- content: (TEXT) - NOT NULL
- date: (DATETIME) - NOT NULL

## Table name: `comments`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- post_id: (BIGINT) - FOREIGN KEY - NOT NULL
- content: (TEXT) - NOT NULL

## Table name: `likes`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- post_id: (BIGINT) - FOREIGN KEY - NOT NULL
- tipology: VARCHAR(10) - NOT NULL

## Table name: `media`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- type: VARCHAR(20) - NOT NULL
- duration: (TINYINT) - NULL
- path: VARCHAR(100) - NOT NULL

## Table name: `media_post`
**Table columns**
- media_id: (BIGINT) - FOREIGN KEY - NOT NULL
- post_id: (BIGINT) - FOREIGN KEY - NOT NULL
