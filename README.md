# Products Service

Simple Node.js/Express API for products and cart functionality.

## Setup

```bash
npm install
npm start
```

Server runs on http://localhost:3000

## API Endpoints

### GET /products
Returns list of available products.

**Response:**
```json
[
  { "id": 1, "name": "Laptop", "price": 999.99 },
  { "id": 2, "name": "Phone", "price": 599.99 },
  { "id": 3, "name": "Headphones", "price": 199.99 }
]
```

### POST /cart
Calculate total price for product and quantity.

**Request:**
```json
{
  "productId": 1,
  "quantity": 2
}
```

**Response:**
```json
{
  "totalPrice": 1999.98
}
```