This Python project demonstrates the principles of Object-Oriented Programming (OOP) by creating classes to manage book information. It includes a base class `Book` and a subclass `EBook` that inherits from it, showcasing concepts like inheritance and polymorphism.

## Features

- **`Book` Class**: A blueprint for physical books. It stores the title, author, and number of pages.
- **`EBook` Class**: A specialized `Book` class that adds a `file_format` attribute, such as "PDF" or "EPUB."
- **Inheritance**: The `EBook` class inherits attributes and methods from the `Book` class, avoiding code repetition.
- **Polymorphism**: Both classes have a `display_info()` method that provides information specific to each type of book.

## How to Use

To use this code, simply copy and paste it into a Python file (e.g., `books.py`) and run it from your terminal.

```bash
python books.py
