# Microoptimizaciones
 
## Microoptimizaciones realizadas
Se incluyeron corutinas dentro de la aplicación para favorecer la concurrencia y desempeño de la aplicación, además de evitar "_Application Not Responding_" (ANRs). 

A continuación se presentan los pantallazos de las clases donde se incluyeron corutinas usando _suspend_, una función que permite ejecutar funcionalidades dentro de un _scope_ de _coroutine_, lo que permite realizar tareas asíncronas o largas sin bloquear el hilo principal. Algunas de estas clases incluyen _withContext(Dispatchers.IO)_ el cual está optimizado para operaciones de entrada/salida garantizando que las operaciones dentro de este bloque no interfieran con el hilo principal, ayudando de esta forma a mantener la interfaz de usuario.

![image](https://github.com/user-attachments/assets/f5bf35a8-f0bc-44eb-a6a7-3e7bde8bf245)

***
![image](https://github.com/user-attachments/assets/49d9e5df-bd05-41b1-8557-559e0132472b)

***
![image](https://github.com/user-attachments/assets/fb0ae5e0-cb40-42d3-9e5b-d9fdca5bc1cf)

***

También se incluyeron corutinas con _withContext(Dispatchers.Main)_ para volver al _dispatcher _principal (_Main_) para actualizar la UI con las imágenes descargadas.

![image](https://github.com/user-attachments/assets/5f7bd08a-2ded-48f1-974e-c0c66e4e9d64)

***
![image](https://github.com/user-attachments/assets/edab1bf6-d341-4ea7-bfcc-64cb71929b31)


***



## Microoptimizaciones propuestas 
El código de la aplicación fue analizado mediante la herramienta SonarQube permitiendo identificar algunas microoptimizaciones a realizar que se presentarán a continuación.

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

### issue 4

Remove this commented out code.

**Where is the issue?**

![image](https://github.com/user-attachments/assets/b419410a-69e2-430a-bd6c-5adef99f3475)

**Why is this an  issue?**

Commented-out code distracts the focus from the actual executed code. It creates a noise that increases maintenance code. And because it is never executed, it quickly becomes out of date and invalid.

Commented-out code should be deleted and can be retrieved from source control history if required.

**How can i fix it?**

Commented-out code should be deleted and can be retrieved from source control history if required.
***

### issue 5

Remove this commented out code.

**Where is the issue?**
![image](https://github.com/user-attachments/assets/2033d570-904a-4d9c-9c2c-f6bc9be4f3b9)

**Why is this an  issue?**

Programmers should not comment out code as it bloats programs and reduces readability.

Unused code should be deleted and can be retrieved from source control history if required.

**How can i fix it?**

Unused code should be deleted and can be retrieved from source control history if required.
***

### issue 6

Complete the task associated to this "TODO" comment.

**Where is the issue?**

![image](https://github.com/user-attachments/assets/8de1dcef-1b7e-4d85-b0cc-4a79ecefee88)


**Why is this an  issue?**

TODO tags are commonly used to mark places where some more code is required, but which the developer wants to implement later.

Sometimes the developer will not have the time or will simply forget to get back to that tag.

This rule is meant to track those tags and to ensure that they do not go unnoticed.

![image](https://github.com/user-attachments/assets/043b84f0-8477-45f8-b684-887a3104dbc6)


**How can i fix it?**

This rule is meant to track those tags and to ensure that they do not go unnoticed.

![image](https://github.com/user-attachments/assets/043b84f0-8477-45f8-b684-887a3104dbc6)

***

### issue 7

Remove this commented out code.

**Where is the issue?**

![image](https://github.com/user-attachments/assets/5fc9b2a1-682f-47df-8aab-5cdf79f7185e)


**Why is this an  issue?**

Commented-out code distracts the focus from the actual executed code. It creates a noise that increases maintenance code. And because it is never executed, it quickly becomes out of date and invalid.

Commented-out code should be deleted and can be retrieved from source control history if required.

**How can i fix it?**

Commented-out code should be deleted and can be retrieved from source control history if required.

***

### issue 8

Remove this unused import.

**Where is the issue?**

![image](https://github.com/user-attachments/assets/d328b95e-b463-4160-b098-747135c1bd23)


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

![image](https://github.com/user-attachments/assets/0a2c47d4-6dda-49dd-9d14-700587076cad)

![image](https://github.com/user-attachments/assets/d1fe5187-7d14-40a5-842b-c86a0d44d387)


***

### issue 9

Remove this unused import.

**Where is the issue?**

![image](https://github.com/user-attachments/assets/a8aa32d5-ee56-49e8-9d50-74db6e09a2a8)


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

While it’s not difficult to remove these unneeded lines manually, modern code editors support the removal of every unnecessary import with a single click from every file of the projec

![image](https://github.com/user-attachments/assets/be6246d8-67d6-443c-b7bb-f03674b9038b)

![image](https://github.com/user-attachments/assets/9e4157bf-c250-4d95-a910-43adf04d97b4)


***

### Consistency

### issue 10

Do not hardcode version numbers.

**Where is the issue?**

![image](https://github.com/user-attachments/assets/860d6447-dd89-4a18-9b77-5f6dc86f69bf)


**Why is this an  issue?**

In general hard-coded values is a well known bad practice that affects maintainability. In dependency management, this issue is even more critical because there is the risk of accidentally having different versions for the same dependency in your configuration.

Keeping hard-coded dependency versions increases the cost of maintainability and complicates the update process.

**How can i fix it?**

There are several ways to fix it:

    extract the versions in variables
    use Spring dependency management plugin: io.spring.dependency-management
    use centralized dependencies with [Version Catalogs](https://www.youtube.com/watch?v=WvtcCCCLfOc&list=PL0UJI1nZ56yAHv9H9kZA6vat4N1kSRGis&index=21)

![image](https://github.com/user-attachments/assets/3ad932d4-9d54-4131-a570-f6be71bb4256)

***






