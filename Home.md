# Documentation
## High level description
The emarketnet is online store that has few pages for buyer and seller:

### Buyer pages (do not require permission /role check):

| #   | Page name              | If requires login and permission check   |
| --- |:-----------------| :----------------------|
| 1 | Register a new user | NO |
| 2 | Login a user | YES |
| 3 | Get all products (list of products on search results page) | NO |
| 4 | Get a product details (when you select and click on an item from search results page) | NO |
| 5 | Get all products in order | NO |
| 6 | Checkout products in shopping cart | YES |

### Buyer other functionalities
- Obtain orderNumber
- Add item to the order
- Get all payment methods

### Seller page (requires permission / role check):
Login as a seller requires back end verification.
Seller has to be logged-in and has JWT token for verification
#### Seller has one extra page (p.7):

| #   | Page name              | If requires login and permission check   |
| --- |:-----------------| :----------------------|
| 1 | Register a new user | YES |
| 2 | Login a user | YES |
| 3 | Get all products (list of products on search results page) | YES |
| 4 | Get a product details (when you select and click on an item from search results page) | YES |
| 5 | Get all products in order | YES |
| 6 | Checkout products in shopping cart | YES |
| 7 | create new product | YES |

## Create product description:
### Has two steps:
 - input of product name, description and price (required fields) 
 - upload images (not required field )

### API interaction
```
POST request:
    'create-product'
    -H 'Content-Type: application/json' 
    -H 'Authorization: Bearer ${token}' 
    -d '{
          "name": "magic pen", 
          "description": "wooden magic pen", 
          "price": "9.99", 
          "images": ["4AAQSkZJRgABAQAAAQABAAD/.../2wCEAAkGBxAQEA4OEBAPDw4PDQ8PDg4ODg8NDQ8"]
      }'

    Response object: 
       {
          "name": "magic pen", 
          "description": "wooden magic pen", 
          "price": "9.99",
          "id": 1248,
          "imagesUrls": ["https://image1","https://image2","https://image3"] 
       }
```