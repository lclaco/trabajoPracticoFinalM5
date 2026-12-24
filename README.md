# Trabajo Practico Final M5
## Java People

El Instituto de Capacitación “Java People” te encarga un sistema de control de calificaciones de sus estudiantes, el cual debe considerar a lo menos los siguientes módulos:

- a)	Registro de estudiante, considerando los siguientes datos: rut, apellidos, nombres, género y fono
- b)	Registro de calificaciones, considerando los siguientes datos: nombre del curso, calificación obtenida y número de evaluación
- c)	El sistema debe permitir, además:
-     	Modificar una calificación 
-     	Entregar un reporte de las calificaciones de un estudiante con su promedio
-     	Entregar un reporte de las calificaciones en una asignatura seleccionada

Se pide:
a)	Crear un proyecto Java EE, con sus módulos war y ejb

b)	En el módulo ejb:
-     	Crear proyecto JEE con módulos war y ejb
-     	Crear session bean stateful, stateless o singleton
-     	Crear la interface en el módulo EJB con los métodos a implementar
-     	Implementar (sobrescribir) los métodos declarados en la interface 
-     	Modelo de datos correspondientes

c)	En el módulo war:
-     	Crear el (o los) JSP que correspondan para un buen funcionamiento de la aplicación
-     	Crear el (o los) Servlet que correspondan para interactuar con los JSP 
-     	Establecer la comunicación hacia el (los) módulos ejb (@EJB)
-     	Crear conexión hacia la BD correspondiente

d)	Debe validar entre otros aspectos los campos vacíos.
e)	Además:
-     	Debes crear un modelo E-R con las tablas: estudiante, calificación y asignatura, con sus correspondientes relaciones
-     	Usar motor de BD MySQL 
-     	En anexo encontrarás sugerencias de páginas a crear

## Desarrollo local (proyecto académico)
 
- Java 11 o superior, Maven 3.8+ y contenedor compatible con Jakarta Servlet 5 (Tomcat 10.1 es compatible con Servlet 6).
- Desde `cft-web` ejecutar `mvn test` y `mvn package`. El WAR resulta en `target/cft-web.war`.
- La aplicación usa JSP, Servlet y JDBC con un recurso JNDI `jdbc/postgres`. Configura el DataSource y el driver PostgreSQL en el contenedor; no coloques contraseñas en el repositorio.
- El esquema existente no fue suministrado; verifica los campos de las consultas DAO contra una base local de prueba antes de conectar datos reales.

No se debe publicar este ejercicio sin incorporar autenticación, autorización, protección CSRF y pruebas de integración. Se conservó el objetivo académico original. Los archivos de compilación no son fuentes.

Para probar el CRUD crea una base **nueva** de PostgreSQL y utiliza `cft-web/schema-local.sql`. Este archivo documenta los nombres de columnas que usa el código; no es una migración de bases existentes.

La evidencia actual contiene un CRUD de alumnos y carreras; el módulo de calificaciones/EJB solicitado en la actividad no está presente en el árbol de fuentes.
