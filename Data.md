## `class Book`

Write your description here

### Fields

## `class Order`
The `Order` class handles book purchases by storing transaction details like the buyer, list of books, order ID, and total price. It confirms purchases and keeps a record of each completed order.


### Fields
* `int orderID`

   - A unique identifier is automatically assigned to each other

* `User buyer`

   - The user who made the purchase

* `List<Book> books`

   - A list of books included in this order

* `double totalPrice`

   - The total cost of all books in the order

### Methods
* `Order(User buyer, List<Book> books)`

   - Constructor that creates a new order, assigns it an order ID, and calculates the total price

* `double calculateTotalPrice()`
   - Private method that adds up the prices of all books in the order

* `int getOrderID()`

   - Returns the unique ID for the order

* `User getBuyer()`

   - Returns the user who placed the order

* `List<Book> getBooks()`

   - Return the list of books purchased in the order

* `double getTotalPrice()`

   - Returns the total cost of the order

* `void printOrderDetails()`

   - Displays a breakdown of the order, including buyer info, each book title, and the total cost

## `class User`

Contains user information such as ID, name, password, role, and whether they are suspended or not.

### Fields
- `private final int userID`
    - The user's ASU ID

- `private String name`
    - The user's first name and last name

- `private String password`
- `private Role role`
    - Choose between BUYER, SELLER, or ADMIN

- `private boolean isSuspended`
