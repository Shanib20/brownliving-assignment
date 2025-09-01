# BrownLiving Assignment

This is a simple Node.js/Express service built for the Brown Living assignment.

## Features
- **GET /products** → Returns a hardcoded list of products (id, name, price).
- **POST /cart** → Accepts a product ID and quantity, and returns the total price.

## Setup Instructions

1. Clone the repository (after you push it to GitHub):
   ```bash
   git clone <your-repo-url>
   cd brownliving-assignment
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the server:
   ```bash
   npm start
   ```

4. API Endpoints:
   - GET: `http://localhost:3000/products`
   - POST: `http://localhost:3000/cart`  
     Example body:
     ```json
     {
       "id": 1,
       "quantity": 2
     }
     ```

## Example Response

### GET /products
```json
[
  { "id": 1, "name": "Bottle", "price": 250 },
  { "id": 2, "name": "Bag", "price": 500 },
  { "id": 3, "name": "Pen", "price": 50 }
]
```

### POST /cart
Input:
```json
{ "id": 1, "quantity": 2 }
```
Output:
```json
{ "id": 1, "quantity": 2, "total": 500 }
```