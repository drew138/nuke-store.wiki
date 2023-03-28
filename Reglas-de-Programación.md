De manera que el codigo sea consistente entre los diferentes archivos en la aplicaciones, se definen las siguientes reglas de programación:
- Pascal case para el nombramiento de archivos de modelos, vistas y controladores en todo el repositorio.
- Camel case para el nomramiento de variables y metodos.
- Los archivos de modelos, controladores y migraciones deben ser generados a traves del cli de php artisan.
- Los controladores deben utilizar arreglos para asociar claves, con valores que se deseen transmitir a las vistas. e.g. `$data = [];`
- Previo a realizar commits a la rama main se debe realizar un proceso de formateo (linting) sobre el codigo utilizando pint.
