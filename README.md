# library_admin_system-Java_demo-

# Library Admin System

A lightweight desktop library management demo built with **Java** and **JavaFX**. It supports adding, editing, deleting, searching, sorting, borrowing, and returning books, with automatic persistence to a local plain-text file (`books.txt`).

## Features

- **CRUD Operations:** Add new books, edit existing records in a dedicated edit mode, and delete books (either by selecting a table row or by entering an exact ISBN).
- **Borrow & Return Tracking:** Toggle book availability (`Available` / `Not Available`) with context-aware **Borrow** and **Return** buttons.
- **Case-Insensitive Search:** Filter records by partial ISBN and/or partial Title without modifying stored data, plus a **Display All** button to restore the full list.
- **Column Header Sorting:** Click the **ISBN** or **Title** column header to toggle ascending (`▲`) and descending (`▼`) order (`Title` sorting is case-insensitive).
- **Load Test Data:** Quickly insert up to 3 preset programming textbooks while skipping any duplicate ISBNs already in the collection.
- **Local File Persistence:** Loads records from `books.txt` on startup and writes changes back after add, edit, delete, borrow, return, and test-data operations.
- **Input Validation & Status Feedback:** Prevents empty fields and duplicate ISBNs, shows JavaFX error alert dialogs on invalid operations, and updates the status bar at the bottom of the window.

## Project Structure

```text
.
├── LibraryAdminSystem.java   # JavaFX GUI, event handlers, and UI state management
├── LibraryManager.java       # Business logic (CRUD, search, sort, borrow/return)
├── BookFileHandler.java      # Plain-text file reading and writing (books.txt)
├── Book.java                 # Data model representing a single book
└── books.txt                 # Created automatically at runtime when saving data
```

## Requirements

- **JDK 11 or later** (required for `String.isBlank()` and modular JavaFX)
- **JavaFX SDK** matching your JDK version (uses the `javafx.controls` module)

## How to Run

### Option 1: Command Line

Replace `/path/to/javafx-sdk/lib` (or the Windows path) with the `lib` folder of your local JavaFX SDK.

**macOS / Linux:**

```bash
javac --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls *.java
java --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls LibraryAdminSystem
```

**Windows (PowerShell / CMD):**

```powershell
javac --module-path "C:\path\to\javafx-sdk\lib" --add-modules javafx.controls *.java
java --module-path "C:\path\to\javafx-sdk\lib" --add-modules javafx.controls LibraryAdminSystem
```

### Option 2: IDE (IntelliJ IDEA / Eclipse / VS Code)

1. Open the folder containing the four `.java` files as a Java project.
2. Add your JavaFX SDK `lib` directory to the project libraries.
3. Add the following VM options to the `LibraryAdminSystem` run configuration:
   ```text
   --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls
   ```
4. Run `LibraryAdminSystem.main()`.

> Note: `books.txt` is read from and written to the current working directory.

## Data Format (`books.txt`)

Records are stored as one book per line in comma-separated format (`ISBN,Title,Available`). Example using the built-in test dataset:

```text
0131450913,HTML How to Program,true
0131857576,C++ How to Program,true
0132222205,Java How to Program,true
```

Because each line is parsed with `line.split(",", 3)`, avoid including commas inside ISBN values or book titles.

## Usage Notes

- **Edit & Delete:** Select a row in the table or enter an exact ISBN in the **ISBN** field before clicking **Edit** or **Delete**.
- **Edit Mode:** Clicking **Edit** disables all buttons except **Save** and **Exit** until the change is saved.
- **Borrow & Return:** Select a row in the table first. **Borrow** is enabled only when the selected book is `Available`, and **Return** only when it is `Not Available`.
- **Sorting:** Clicking the **ISBN** or **Title** header sorts the in-memory list for display only and does not overwrite `books.txt`.
