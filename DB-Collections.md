# MongoDB Collections

# Orders
The orders are saved in `ifood.orders` collection.

```json
{
  "_id": {
    "$oid": "<mongodb_id>"
  },
  "owner_id": "<string>",
  "restaurant_id": "<string>",
  "location": "<string>",
  "date": "<timestamp>",
  "text": "<string>",
  "quantity": "<int>",
  "size": "<string>",
  "notes": "<string>"
}
```

# Restaurants
Restaurants are saved in the `ifood.restaurants` collection.

```json
{
  "_id": {
    "$oid": "<mongodb_id>"
  },
  "name": "<string>",
  "address": {
    "street": "<string>",
    "zip": "<string>",
    "city": "<string>"
  },
  "contact": {
    "telephone": "<string>",
    "telefax": "<string>",
    "email": "<string>"
  },
  "delivery": {
    "company": "<boolean>",
    "restaurant": "<boolean>"
  },
  "menu": "<string>"
}
```

# User profiles
todo