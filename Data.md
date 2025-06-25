## class Book

Write your description here

### Fields

## class Order

### Fields
* `int orderID`

A unique identifier is automatically assigned to each other
* `User buyer`

The user who made the purchase

* `List<Book> books`

A list of books included in this order

* `double totalPrice`

The total cost of all books in the order

## class User

Contains user information such as ID, name, password, role, and whether they are suspended or not.

### Fields
- **private final int userID** 
    - The user's ASU ID

- **private String name**
    - The user's first name and last name

- **private String password**
- **private Role role**
    - Choose between BUYER, SELLER, or ADMIN

- **private boolean isSuspended**
