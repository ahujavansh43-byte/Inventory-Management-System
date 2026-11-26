# Inventory and Data Management System

Assignment 3 - Web Dev III (Unit 3)

## Requirements
- Node.js
- MongoDB local installation or MongoDB Atlas
- Postman (for API testing)

## Setup
1. Extract this ZIP.
2. Open the extracted `Inventory-Management-System` folder in VS Code.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Add your MongoDB connection string in `.env`.
6. Run `npm start`.

Server: `http://localhost:5000`

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API health |
| POST | `/api/products` | Create product |
| GET | `/api/products` | List, filter, sort, paginate |
| GET | `/api/products/:id` | Get product by ID |
| PUT | `/api/products/:id` | Update product |
| DELETE | `/api/products/:id` | Delete product |
| PATCH | `/api/products/:id/stock` | Adjust stock |
| GET | `/api/products/low-stock` | Low-stock report |
| GET | `/api/products/summary` | Category summary |

## Sample product body
```json
{
  "name": "Gel Pen Pack of 15",
  "sku": "STNY-PN-713",
  "category": "Stationery",
  "price": 120,
  "quantity": 48,
  "reorderLevel": 20,
  "supplier": "Cello Pens"
}
```

## List query examples
- `/api/products?page=1&limit=10`
- `/api/products?category=Stationery`
- `/api/products?search=pen`
- `/api/products?minPrice=50&maxPrice=500`
- `/api/products?sort=price&order=asc`
- `/api/products?category=Stationery&sort=quantity&order=asc&page=1&limit=5`

Allowed sort fields: `name`, `price`, `quantity`, `category`, `createdAt`.
Sort order: `asc` or `desc`.

## Stock adjustment
PATCH `/api/products/PRODUCT_ID/stock`

```json
{ "change": 10 }
```
Positive number adds stock; negative number deducts stock. The API prevents stock from becoming negative.

## Notes
- `sku` must be unique.
- `quantity` and `reorderLevel` must be non-negative integers.
- `stockValue` is calculated as `price * quantity`.
- `.env` is ignored by Git; do not commit database credentials.
