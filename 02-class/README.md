# Завдання 2. Class Diagram: система керування бібліотекою

Зв'язки: Reader — Loan (1..*), Book — Loan (1..*) — association; Librarian → Book — керування каталогом; Catalog ◇— Book — aggregation.

```mermaid
classDiagram
    class Reader {
        -int id
        -String name
        -String email
        +borrowBook(Book b)
    }
    class Book {
        -String isbn
        -String title
        -String author
        +isAvailable() bool
    }
    class Loan {
        -Date loanDate
        -Date dueDate
        -bool returned
        +close()
    }
    class Librarian {
        -int id
        -String name
        +addBook(Book b)
        +removeBook(Book b)
    }
    class Catalog {
        -List~Book~ books
        +search(String title) Book
    }
    Reader "1" -- "1..*" Loan : association
    Book "1" -- "1..*" Loan : association
    Librarian "1" --> "*" Book : керує каталогом
    Catalog "1" o-- "*" Book : aggregation
```
