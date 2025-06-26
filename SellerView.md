## `class BookListingManager`

### Fields

*  `List<Book> listings`

   - A list that stores all the current book listings created by the seller

### Methods
*  `createListing(Book book)`

   - Adds a new book to the seller's listing if the input is valid
*  `removeListing(Book book)`

   - Removes a book from the seller's listing if it exists
*  `findListingByTitle(String title)`

   - Searches for a book in the listing by its title and returns it if found
*  `editListing(String oldTitle, Book updatedBook)`

   - Replaces an existing listing (found by title) with an updated book object
*  `getAllListings()`

   - Returns the full list of books currently listed by the seller

## `class SellerPage`

### Fields
*  `BookListingManger bookListingManager`

   - A reference to the seller's listing manager object

### Methods
*  `listBook(Book book)`

   - Adds a new book to the listings by calling `createListing()` in `BookListingManager`