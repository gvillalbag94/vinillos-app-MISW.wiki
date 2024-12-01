# Microoptimizaciones Sprint 3


## Microoptimizaciones realizadas

Se incluyeron DAOs (Data Access Objects) y Room dentro de la aplicación para favorecer el desempeño de la aplicación y la gestión de los datos de la aplicación. Una de las mejores opciones para almacenar información localmente en cachés es optar por una base de datos local. Hacer esto permite que la información en memoria sea almacenada con esquemas relacionales complejos y permite, a su vez, que el manejo de esta información esté a cargo de una tecnología sólida para bases de datos como lo es SQLite.

 Los DAOs proporcionan una capa de abstracción que separa la lógica de acceso a datos de la lógica de negocio. Esto facilita la organización del código y permite una mejor mantenibilidad.

![Screenshot 2024-11-30 at 9 55 35 PM](https://github.com/user-attachments/assets/767d7054-265c-4295-a2e2-d51e8d446f95)

![Screenshot 2024-11-30 at 9 56 02 PM](https://github.com/user-attachments/assets/e610e3fb-e0d6-4e1f-8893-1c108c602924)

Adicionalmente, utilizar Room en una aplicación Android es la opción que más se ajusta al resto de la arquitectura de Jetpack, por lo que será considerablemente mucho más sencillo utilizar los mismos esquemas de información para todas las partes de la aplicación que lo requieren.

Room está diseñado para manejar operaciones de base de datos de manera asíncrona. Al ejecutar consultas en hilos de fondo, se evita el bloqueo del hilo principal, lo que proporciona una experiencia de usuario fluida y receptiva. Tambien Room permite definir consultas SQL utilizando anotaciones, lo que facilita la creación de operaciones de lectura y escritura eficientes. También optimiza automáticamente las consultas para proporcionar un rendimiento más rápido.

Gracias a la verificación de tipos en tiempo de compilación, Room reduce la posibilidad de errores en consultas SQL, lo que minimiza la introducción de bugs relacionados con la gestión de datos. Room gestiona automáticamente las migraciones de base de datos cuando se realizan cambios en el esquema. Esto simplifica el proceso de actualización de aplicaciones y asegura que los datos se mantengan consistentes.

![Screenshot 2024-11-30 at 9 55 50 PM](https://github.com/user-attachments/assets/66fd3fac-906b-46a8-bb51-54af03399b85)


Room se integra fácilmente con LiveData y Flow, lo que permite que las aplicaciones respondan a cambios de datos de manera reactiva. Esto mejora la experiencia del usuario, ya que las interfaces se actualizan automáticamente cuando los datos cambian. Room permite definir índices y relaciones entre entidades, lo que mejora la eficiencia de las consultas y el manejo de datos relacionados, facilitando operaciones complejas.  Room ayuda a manejar diferentes versiones de la base de datos, lo que es crucial cuando se implementan nuevas características o cambios en el modelo de datos.


![Screenshot 2024-11-30 at 10 02 43 PM](https://github.com/user-attachments/assets/19d31754-a98e-446a-baaf-a4720f82a061)

