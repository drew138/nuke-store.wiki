## Modelos

- Cada modelo debería tener un comentario donde dice todas las variables del modelo con una descripción corta.
- Cada modelo debe tener getters para todas las variables del modelo para así tener un punto único acceso de esas variables.
- Cada modelo debe tener setters para las variables que se puedan cambiar para tener un punto único de modificación.

## Controladores

- Los controladores deben utilizar arreglos para asociar claves, con valores que se deseen transmitir a las vistas. e.g. `$data = [];`
- El controlador es para hacer cosas especificas de una ruta si hay un parte que puede ser reutilizable se debería poner en un recurso o si tiene varias forma de hacerlo se debería crear un proveedor.

## Vistas

- Todos los textos planos deberían ser puestos en resources/lang y traducido a todos los lenguajes y llamados con la sintaxis de __( file.key ).
- Nunca usar la directiva de blade php.
- Separar el html, css, y javascript en diferentes archivos. 

## Rutas

- Usar middleware para revisar autenticación.
- Poner un comentario para saber cuales son los grupos de rutas.
- Solo conectar rutas a controladores.
- Usar toda la ruta al controlador para no tener que cargar todos los controladores cada vez que se carga las rutas.

## General

- Los archivos de modelos, controladores y migraciones deben ser generados a traves del cli de php artisan.
- Importar todos los recursos que se van a usar en el archivo (no usar \) excepto en las rutas.
- Usar los getter y setter cuando accedes y modificas las variables de modelos. 
- Previo a realizar commits a la rama main se debe realizar un proceso de formateo (linting) sobre el codigo utilizando pint.
- Pascal case para el nombramiento de archivos en todo el repositorio.
- Camel case para el nomramiento de variables y metodos.
- Guardar la migraciones que se hacen a la base de datos en los archivos de migración de Laravel.
