Sprint #2 centrado en la historia de usuario 1 "[Automatización de configuración](https://github.com/INF225-2023-2-P201/01-caturros/issues/1)"
## Tareas
### Parte 1: Configuración de la Base de Datos.
* Configurar la base de datos para almacenar palabras y sus respectivas transcripciones.
### Parte 2: Llenado de la Base de Datos con datos iniciales.
* Ingresar datos iniciales de palabras y sus transcripciones en la base de datos.
### Parte 3: Obtención de Datos desde la Base de Datos.
* Crear consultas SQL o métodos de acceso a la base de datos.
* Probar y verificar la obtención de datos.
## Resultados
* La base de datos fue creada y llenada con éxito.
* Agregamos 50 elementos a la base de datos.
* La bbd cuenta con una tabla de 3 columnas: id, intención y cisco.
* ID es la PK y es incrementativa.
* intención es la palabra en cuestión.
* cisco es su conversión a cisco packet tracer, pero en este momento se encuentra NULL.
* Creamos un archivo bdd.py que se encarga de realizar la conexión y revisar los elementos de la tabla.