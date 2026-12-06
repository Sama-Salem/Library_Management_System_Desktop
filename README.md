# Library Management System (Desktop)

A lightweight library management application written in **Java**. It lets a librarian register books and members, lend and return books, and see which books are currently available, through either a **command-line menu** or a **Swing desktop GUI**. Both interfaces share the same core classes, so the business rules behave identically in each mode.

This project is a good fit for learning object-oriented design in Java (encapsulation, class collaboration, separation of UI from domain logic) and for demonstrating a simple console-plus-GUI application with no external dependencies.

---

## Table of Contents

- [Features](#features)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Installation & Setup](#installation--setup)
- [How to Run](#how-to-run)
- [Usage](#usage)
- [Data Storage](#data-storage)
- [API Documentation](#api-documentation)
- [Screenshots](#screenshots)
- [Known Limitations](#known-limitations)
- [Contributors](#contributors)
- [License](#license)

---

## Features

- **Two interfaces, one codebase**: choose **Console** or **GUI** mode at startup.
- **Add books** with an ID, title, and author.
- **Register members** with an ID and name.
- **Borrow books**: a member can borrow an available book; a book that is already borrowed cannot be lent again.
- **Borrow limit**: each member can hold at most **3 books** at a time.
- **Return books**: a book can only be returned by the member who borrowed it.
- **View available books**: lists every book that is currently not checked out.
- **Lookup by ID**: books and members are located by their numeric ID.
- **Zero dependencies**: built entirely on the Java standard library.

## Technologies Used

| Category | Details |
| --- | --- |
| Language | Java (uses lambda expressions, so **Java 8 or newer**) |
| GUI toolkit | Swing (`javax.swing`) and AWT (`java.awt`) |
| Core library | `java.util` (`ArrayList`, `Scanner`) |
| Build tool | None. Plain `javac` / `java` |
| External libraries | None |
| Database | None (data is kept in memory) |
| Version control | Git / GitHub |

> Verified by compiling and running with OpenJDK 21.

## Project Structure

```
Library_Management_System_Desktop/
├── LibraryMain.java   # Entry point + core domain classes + console interface
├── LibraryGUI.java    # Swing graphical interface
└── README.md
```

| File | Responsibility |
| --- | --- |
| `LibraryMain.java` | Contains the `main` method (the program entry point), the mode-selection prompt, and the full console menu loop. It also defines the domain classes `Book`, `Member`, and `Library` (see below). |
| `LibraryGUI.java` | `LibraryGUI extends JFrame`. Builds the window (text fields, buttons, and an output log) and wires the buttons to the `Library` operations. It has no `main` method and is launched from `LibraryMain`. |

All classes live in the default (unnamed) package, so both files must be compiled together.

### Core classes (defined in `LibraryMain.java`)

| Class | Description |
| --- | --- |
| `Book` | Holds `id`, `title`, `author`, and an availability flag. Provides `borrowBook()`, `returnBook()`, `isAvailable()`, and `displayInfo()`. |
| `Member` | Holds `memberId` and `name`, plus a list of currently borrowed books. Enforces the 3-book limit in `borrowBook(Book)` and validates ownership in `returnBook(Book)`. |
| `Library` | Stores all books and members. Provides `addBook`, `addMember`, `searchBookById`, `searchMemberById`, `displayAvailableBooks`, and `getBooks`. |
| `LibraryMain` | Application entry point and console UI. |
| `LibraryGUI` | Swing UI built on top of `Library`. |

## How It Works

```mermaid
classDiagram
    class LibraryMain {
        +main(String[] args)
    }
    class LibraryGUI {
        -Library library
    }
    class Library {
        -ArrayList~Book~ books
        -ArrayList~Member~ members
        +addBook(Book)
        +addMember(Member)
        +searchBookById(int)
        +searchMemberById(int)
        +displayAvailableBooks()
        +getBooks()
    }
    class Member {
        -int memberId
        -String name
        -ArrayList~Book~ borrowedBooks
        +borrowBook(Book)
        +returnBook(Book)
    }
    class Book {
        -int id
        -String title
        -String author
        -boolean isAvailable
    }
    LibraryMain ..> LibraryGUI : launches (GUI mode)
    LibraryMain ..> Library : creates (Console mode)
    LibraryGUI --> Library : owns
    Library o-- Book
    Library o-- Member
    Member o-- Book : borrowed
```

1. `LibraryMain.main` asks you to choose **1) Console** or **2) GUI**.
2. In **GUI mode** it opens `LibraryGUI` on the Swing event thread and returns from `main`; the app exits when the window is closed.
3. In **Console mode** it creates a `Library` and runs the menu loop until you choose *Exit*.
4. Borrowing succeeds only if the member and the book both exist, the book is available, and the member holds fewer than 3 books. Returning succeeds only if that member actually borrowed that book.

> The console and GUI modes each create their own `Library` instance, so data entered in one mode is not visible in the other.

## Installation & Setup

### Prerequisites

- **Java Development Kit (JDK) 8 or newer** (JDK 17 or 21 recommended). A JRE alone cannot compile the code; you need `javac`.
- A desktop environment with a display for **GUI mode**. Console mode works in any terminal.

Check your installation:

```bash
java -version
javac -version
```

### Clone the repository

```bash
git clone https://github.com/Sama-Salem/Library_Management_System_Desktop.git
cd Library_Management_System_Desktop
```

### Compile

```bash
javac LibraryMain.java LibraryGUI.java
```

This produces `Book.class`, `Member.class`, `Library.class`, `LibraryMain.class`, and `LibraryGUI.class` in the project folder.

There are no environment variables, configuration files, or dependencies to install.

## How to Run

```bash
java LibraryMain
```

You will be prompted:

```
Choose mode:
1) Console
2) GUI
Enter choice:
```

- Enter `2` to open the **GUI**.
- Enter anything else (for example `1`) to use the **Console** menu.

> `LibraryGUI` has no `main` method, so always start the app with `java LibraryMain`.

## Usage

### Console mode

The menu is shown after choosing `1`:

| Option | Action | Prompts |
| --- | --- | --- |
| 1 | Add Book | Book ID, Title, Author |
| 2 | Register Member | Member ID, Name |
| 3 | Borrow Book | Member ID, Book ID |
| 4 | Return Book | Member ID, Book ID |
| 5 | Display Available Books | none |
| 6 | Exit | none |

Example session (abridged):

```
===== Library Menu =====
Choose: 1
Enter Book ID: 101
Enter Title: Clean Code
Enter Author: Robert Martin
Book added successfully.

Choose: 2
Enter Member ID: 1
Enter Name: Alice
Member registered successfully.

Choose: 3
Enter Member ID: 1
Enter Book ID: 101
Book borrowed successfully.

Choose: 5
ID: 102
Title: Dune
Author: Frank Herbert
Available: true
```

### GUI mode

The window ("Library System", 600×600) contains labeled input fields and buttons, with a read-only log area at the bottom that displays the result of each action:

| Button | Fields used | Result |
| --- | --- | --- |
| **Add Book** | Book ID, Title, Author | Adds the book to the library |
| **Register Member** | Member ID, Member Name | Registers the member |
| **Borrow Book** | Borrow Member ID, Borrow Book ID | Lends the book if allowed |
| **Return Book** | Return Member ID, Return Book ID | Returns the book if this member borrowed it |
| **Display Available Books** | none | Clears the log and lists available books (ID and title) |

Book and member IDs must be whole numbers.

## Data Storage

This project does **not** use a database, files, or any persistent storage. All books and members are stored in in-memory `ArrayList`s and are **lost when the application exits**. Consequently there is no schema, migration, or database configuration to set up.

## API Documentation

Not applicable. This is a standalone desktop application; it exposes no HTTP or network API.

## Screenshots

<!-- Add screenshots to a folder such as `docs/screenshots/` and update the paths below. -->

| GUI mode | Console mode |
| --- | --- |
| _Screenshot placeholder: `docs/screenshots/gui.png`_ | _Screenshot placeholder: `docs/screenshots/console.png`_ |

## Known Limitations

These reflect the current implementation and are good candidates for future improvement:

- **No persistence**: all data is lost on exit.
- **No input validation for non-numeric IDs**: in console mode, typing text where a number is expected raises an `InputMismatchException` and ends the program; in the GUI, empty or non-numeric ID fields throw a `NumberFormatException` (printed to the terminal; the window stays open but the action is not performed).
- **No duplicate-ID checks**: the same book or member ID can be added more than once, and lookups return the first match.
- **Separate state per mode**: the console and GUI sessions do not share data.
- **Limited book search**: books and members can only be found by ID, not by title or author.
- **No automated tests**.

## Contributors

Contributors verified from the Git history:

| Name | GitHub |
| --- | --- |
| Sama-Salem | [@Sama-Salem](https://github.com/Sama-Salem) |

## License

No license file is included in this repository. If you plan to share or accept contributions, consider adding one (for example, MIT) at the project root.
