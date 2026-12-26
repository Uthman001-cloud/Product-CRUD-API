# Product CRUD API

A simple REST API for managing products in memory with Node.js and Express.

## Setup

1. Install [Node.js](https://nodejs.org/).
2. Install the dependencies:

   ```sh
   npm install
   ```

3. Start the server:

   ```sh
   npm start
   ```

The server runs on port `3000` by default. Set the `PORT` environment variable to use a different port. Products are stored in memory and are cleared when the server restarts.

## Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/products` | Create a product with `name`, `price`, and optional `description` |
| `GET` | `/products` | Get all products |
| `GET` | `/products/:id` | Get one product |
| `PUT` | `/products/:id` | Replace a product's `name`, `price`, and optional `description` |
| `DELETE` | `/products/:id` | Delete a product |

Product names must be non-empty strings. Prices must be numbers greater than or equal to zero. The server assigns each product an ID.
