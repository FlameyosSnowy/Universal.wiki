# Create a new repository

You can create a new repository (table in SQL or collection in MongoDB) 
```java
@Repository(name = "users") 
public class User {
    // fields

    public User() {}

    // getters and setters
}
```

A new constructor is needed for a new class repository and it HAS to be empty (which means all your fields must not be final.

You may choose to have getters or use the fields directly.

If you change a field's data type, the table may not be adjusted accordingly; you must adjust to the new code and migrate your data to your new table.

Here are the basic annotations:

## Id
This is an indication for the database that this may be the primary key of the collection/table.
```java
@Repository(name = "users") 
public class User {
    @Id
    private UUID id;
    // fields

    public User() {}

    // getters and setters
}
```

## AutoIncrement
This is used on a number to tell Universal: "Hey, this field gets auto-incremented, let SQL/MongoDB handle this."

You may use @AutoIncrement just like this:
```java
@Repository(name = "users") 
public class User {
    @Id
    @AutoIncrement
    private long id;
    // fields

    public User() {}

    // getters and setters
}
```

## NonNull
This is an indication that a column (or similar) must NOT be null.

You may use @NonNull just like this:
```java
@Repository(name = "users") 
public class User {
    @Id
    @AutoIncrement
    private long id;

    @NonNull
    private String email;

    private String password;
    // fields

    public User() {}

    // getters and setters
}
```

## Unique
This is an indication that a column (or similar) must be unique, therefore nothing in the database can ever have 2 identical values of that column (or similar).

You may use @Unique just like this:
```java
@Repository(name = "users") 
public class User {
    @Id
    @AutoIncrement
    private long id;

    @NonNull
    @Unique
    private String email;

    private String password;
    // fields

    public User() {}

    // getters and setters
}
```

## Index
This is an indication that a column (or similar) will be indexed.

### Advantages:
- improved performance on `SELECT` queries with `WHERE` using those indexed fields.
- improved performance on `JOIN` operations using those indexed fields.
- improved performance on `ORDER BY` operations using those indexed fields.

### Disadvantages:
- Higher storage usage.
- Slower modification operations using `INSERT`, `UPDATE`, and `DELETE` due to rebuilding indexes
- Maintenance.

Index your fields only if you must select queries with sorting, joining, or filtering (especially if you must do it a lot)

You may use @Index just like this:
```java
@Repository(name = "users")
@Index(name = "users_email", fields = { "email" }, unique = true)
public class User {
    @Id
    @AutoIncrement
    private long id;

    @NonNull
    @Unique
    private String email;

    private String password;
    // fields

    public User() {}

    // getters and setters
}
```

# The generated SQL query

Assuming you used this dataset:
```java
@Repository(name = "users")
@Index(name = "users_email", fields = { "email" }, unique = true)
public class User {
    @Id
    @AutoIncrement
    private long id;

    @NonNull
    @Unique
    private String email;

    private String password;
    // fields

    public User() {}

    // getters and setters
}
```

it would generate something like this:
```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255)
);

CREATE UNIQUE INDEX IF NOT EXISTS users_email ON users (email);
```