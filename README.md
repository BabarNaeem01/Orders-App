# Orders App

Simple restaurant orders app built with React Native, Expo, Node.js, Express, and MySQL.

This project highlights my ability to create an end-to-end application that moves data cleanly from a database to an API and into a mobile interface.

## Why This Project Matters

- Built a full-stack data flow from MySQL to mobile UI
- Created a REST endpoint for real order records
- Displayed customer, item, and price details in a clean frontend
- Used a simple architecture that is easy to maintain

## Project Structure

- `orders-frontend` - Expo React Native mobile UI
- `orders-backend` - Express and MySQL API layer
- `db/schema.sql` - MySQL schema and seed data

## What It Does

- Reads restaurant order records from MySQL
- Exposes them through `GET /orders`
- Displays food item, customer name, and price in the mobile app

## API

- Port: `4003`
- Endpoint: `GET /orders`

## Tech Stack

- Frontend: React Native, Expo
- Backend: Node.js, Express
- Database: MySQL
- Connection layer: `mysql2`

## Run It

1. Import `db/schema.sql` into MySQL
2. Add database values in `orders-backend/.env`
3. Start backend from `orders-backend`
4. Start frontend from `orders-frontend`

## Recruiter Note

This is the kind of project I enjoy building: practical, user-focused, and connected across the full stack. I care about clean implementation more than unnecessary complexity.
