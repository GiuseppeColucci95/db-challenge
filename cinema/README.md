## CINEMA DB

## Table name: `films`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- name: VARCHAR(75) - NOT NULL
- description: (TEXT) - NOT NULL
- duration: (TINYINT) - NOT NULL

## Table name: `projections`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- film_id: (BIGINT) - NOT NULL
- room_id: (BIGINT) - NOT NULL
- start_date: (DATETIME) - NOT NULL
- end_date: (DATETIME) - NOT NULL

## Table name: `bookings`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- projection_id: (BIGINT) - NOT NULL
- booking_number: (BIGINT) - NOT NULL

## Table name: `rooms`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- number: (TINYINT) - NOT NULL
- capacity: (SMALLINT) - NOT NULL
- is_occupied: (BOOLEAN) - NOT NULL

## Table name: `spectators`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- projection_id: (BIGINT) - NOT NULL
- name: VARCHAR(50) - NOT NULL
- lastname: VARCHAR(50) - NOT NULL
- cf: CHAR(13) - NOT NULL
- phone: VARCHAR(10) - NOT NULL