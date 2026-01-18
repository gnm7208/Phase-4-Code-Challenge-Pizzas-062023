# Pizza Restaurant API Documentation

## Endpoints

### GET /restaurants
Returns all restaurants with id, name, and address.

### GET /restaurants/<id>
Returns a specific restaurant with its associated pizzas.

### DELETE /restaurants/<id>
Deletes a restaurant and its associated restaurant-pizza relationships.

### GET /pizzas
Returns all pizzas with id, name, and ingredients.

### POST /restaurant_pizzas
Creates a new restaurant-pizza relationship with price validation (1-30).