## Microoptimizaciones

### Adaptability

### issue 1 

Define a constant instead of duplicating this literal "John Doe" 3 times.

**Where is the issue?**

![image](https://github.com/user-attachments/assets/e6649d44-1b0c-4a63-b5f3-5ac9f229ba79)

**Why is this an  issue?**

Duplicated string literals make the process of refactoring complex and error-prone, as any change would need to be propagated on all occurrences.
Exceptions
To prevent generating some false-positives, literals having 5 or less characters are excluded as well as literals containing only letters, digits and '_'.

**How can i fix it?**

Instead, use constants to replace the duplicated string literals. Constants can be referenced from many places, but only need to be updated in a single place.
Noncompliant code example

With the default threshold of 3:

![image](https://github.com/user-attachments/assets/cc143fe6-962d-41d5-8554-0b0491390524)

***
### issue 2

Define a constant instead of duplicating this literal "123-456-7890" 3 times.

**Where is the issue?**

![image](https://github.com/user-attachments/assets/4a928f08-856d-4385-b908-0bda96d4d9ea)


**Why is this an  issue?

Duplicated string literals make the process of refactoring complex and error-prone, as any change would need to be propagated on all occurrences.
Exceptions

To prevent generating some false-positives, literals having 5 or less characters are excluded as well as literals containing only letters, digits and '_'.

**How can i fix it?

Instead, use constants to replace the duplicated string literals. Constants can be referenced from many places, but only need to be updated in a single place.
Noncompliant code example

With the default threshold of 3:

![image](https://github.com/user-attachments/assets/31072dc5-ec95-4906-81b9-3eb4721d6dce)


***

### Intentionality

### issue 3

Remove this unused import.

**Where is the issue?**
![image](https://github.com/user-attachments/assets/d17ba5e1-7711-4fcd-89fe-dcbd0474d8b6)


**Why is this an  issue?**

Unnecessary imports refer to importing types that are not used or referenced anywhere in the code.

Although they don’t affect the runtime behavior of the application after compilation, removing them will:

    Improve the readability and maintainability of the code.
    Help avoid potential naming conflicts.
    Improve the build time, as the compiler has fewer lines to read and fewer types to resolve.
    Reduce the number of items the code editor will show for auto-completion, thereby showing fewer irrelevant suggestions.

Exceptions

Imports for types mentioned in KDoc are ignored.

**How can i fix it?**

While it’s not difficult to remove these unneeded lines manually, modern code editors support the removal of every unnecessary import with a single click from every file of the project.

![image](https://github.com/user-attachments/assets/9b20a10a-9a75-48af-8f1b-acfb29eabaa7)


![image](https://github.com/user-attachments/assets/8c4d710d-1627-4f57-9c5c-3f4f1427fcf1)


***







