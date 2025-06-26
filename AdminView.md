## `class AnalysisTool`

### Fields

### Methods


## `class UserManager`

This class is used for viewing and deleting user data. It uses Data.UserStore to retrieve the data from the files.

****IMPORTANT:**** Must call `loadData()` before using any other method of this class. Otherwise it won't work!

NOTEL This class does not have the ability to create new users.

### Fields

- `private static Map<String, User> userList`
   - Holds all the currently registered users. Uses an ASU ID as the key value.

### Methods

- `public static void loadData()`
   - Uses `Data.UserStore` to retrieve data from file and create `userList`.
   - ****IMPORTANT:**** This method must be called before using any other method of this class.
   - Exceptions thrown: `IOException`

- `public static void saveData()`
   - Uses `Data.UserStore` to store the data from `userList` to file.
   - ****NOTE:**** This method should be called before the application closes, or possibly when updating/deleting data.
   - Exceptions thrown: `IOException`

- `public static Map<String, User> getUserList()`
   - Returns the underlying `userList`

- `public static int getNumUsers()`
   - Returns the number of currently registered users.

- `public static User findUser(String ID)`
   - Returns the user corresponding to the ASU ID. If the user doesn't exist, returns null.

- `public static boolean removeUser(String ID)`
   - Returns true if the user is successfully deleted. If the user does not exist, returns false.
   - NOTE: This does not update the data on file. To save the data to file, use `saveData()`

## `class TransactionLog`

### Fields

### Methods


## `class AdminPage`

### Fields

### Methods