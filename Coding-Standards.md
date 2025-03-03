# Coding Standards
As part of our development team, I am establishing the following coding standards for frontend (HTML, CSS, JavaScript) and backend (PHP) to ensure consistency, readability, and maintainability in our projects. These guidelines will help us write cleaner, more efficient, and more secure code.



# Frontend Coding Standards:
## HTML Coding Standards:
### File Names:
* We use lowercase letters and hyphens (-) to separate words.
* We void spaces, underscores, or camelCase.


### Element Naming:
* We use lowercase for element names .
* We always close all elements properly.
* We use semantic HTML tags where appropriate .




### Class & ID Naming
* We use lowercase with hyphens (-) for multi-word class and ID names.
* We use classes for styling and IDs for unique elements.



### Attribute Formatting
* We use double quotes for attribute values.
* We use boolean attributes without values (e.g., checked, disabled).



### Indentation & Spacing
* We use 2 spaces per indentation level.
* We avoid unnecessary blank lines.




### Comments
* We use comments to explain sections of your code, especially for complex parts.
* We keep comments concise and relevant.




## CSS Coding Standards:
### File Names:
●	We use lowercase letters and hyphens (-).
●	We keep file names short and meaningful.


### Selector Naming:
* We use lowercase with hyphens (-) for class names.
* We use meaningful, semantic names.


### Property Formatting & Order:
* We write one property per line.
* We use a space after colons (:).
* We use hex codes for colors.
* We follow logical property ordering (position, box-model, typography, visual effects).



### Variables:
* We define CSS variables inside :root.



### Keyframes Naming:
* We use lowercase letters and hyphens (-).
* We use a descriptive action-based name.



### Indentation & Formatting:
* We use 2 spaces for indentation.
* We keep CSS properties alphabetically ordered where possible.
* We avoid unnecessary units (e.g., margin: 0; instead of margin: 0px;).






## JavaScript Coding Standards:

* We follow the ECMAScript 6+ (ES6+) standard.
* We use meaningful variable and function names.
* We keep the code DRY (Don’t Repeat Yourself).
* We write modular, reusable, and maintainable code.
* We avoid global variables.
* We ensure code readability and consistency.
### Formatting:
* We use 2 spaces for indentation.
* We limit lines to 80-100 characters.
* We use camelCase for variable and function names.
* We use PascalCase for class names.
* We use kebab-case for filenames .
* We use semicolons (;) consistently.
## Functions:
* We use arrow functions where appropriate.
* We keep functions small and focused.
* We use default parameters when applicable.






# Backend Coding Standards:
##  General PHP Standards:
* Follow PSR-12 coding standards.
* Use strict types where applicable: declare(strict_types=1);
* Use meaningful variable and function names.
* Keep code modular and reusable.
* Use OOP principles when possible.
###  Code Formatting
* Use 4 spaces for indentation.
* Use camelCase for variable and function names.
* Use PascalCase for class names.
* Use snake_case for database field names.
* End PHP files with a single newline character.


###  Security Best Practices
* We always  sanitize user inputs.
* We use prepared statements for SQL queries (PDO or MySQLi with parameterized queries).
* We avoid  using eval().
* Escape output to prevent XSS attacks.
* Use environment variables (.env) for sensitive data like database credentials.


###  Error Handling
* We use try...catch blocks for handling exceptions.
* We log errors instead of displaying them directly.


[Coding Standards.pdf](https://github.com/user-attachments/files/19058481/Coding.Standards.pdf)
