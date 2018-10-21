# Documentation
## High level description
The emarketnet is online store that has few pages for buyer and seller:

### Buyer pages (do not require permission /role check):
- product search results
- product details

### Seller page (requires permission / role check):
- create new product

## Create product description:
### Has two steps:
 - upload images
 - input of product name, description and price

### API interaction
```
POST 
    'create-product'
    -H 'Content-Type: application/json' 
    -H 'Authorization: Bearer ${token}' 
    -d '{
          "name": "magic pen", 
          "description": "wooden magic pen", 
          "price": "9.99", 
          "image": "4AAQSkZJRgABAQAAAQABAAD/.../2wCEAAkGBxAQEA4OEBAPDw4PDQ8PDg4ODg8NDQ8"
      }'
```