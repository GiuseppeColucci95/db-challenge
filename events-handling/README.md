## EVENTS HANDLING DB

## Table name: `events`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- location_id: (BIGINT) - FOREIGN KEY - NOT NULL
- name: VARCHAR(75) - NOT NULL
- description: (TEXT) - NULL
- number_of_places: (BIGINT) - NOT NULL

## Table name: `partecipants`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- name: VARCHAR(50) - NOT NULL
- lastname: VARCHAR(50) - NOT NULL
- phone: VARCHAR(10) - NOT NULL
- age: (SMALLINT) - NOT NULL

## Table name: `locations `
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- name: VARCHAR(75) - NOT NULL
- address: VARCHAR(150) - NOT NULL
- max_places: (BIGINT) - NOT NULL

## Table name: `tickets`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- event_id: (BIGINT) - FOREIGN KEY - NOT NULL
- number: (BIGINT) - NOT NULL

## Table name: `sponsor`
**Table columns**
- id: (BIGINT) - PRIMARY KEY - AUTO INCREMENTS - NOT NULL
- name: VARCHAR(50) - NOT NULL
- address: VARCHAR(150) - NOT NULL

## Table name: `event_partecipant`
**Table columns**
- event_id: (BIGINT)- NOT NULL
- partecipant_id: (BIGINT) - NOT NULL

## Table name: `event_sponsor`
**Table columns**
- event_id: (BIGINT) - NOT NULL
- sponsor_id: (BIGINT) - NOT NULL