Práctica 5 – WordPress con PostgreSQL–pgAdmin en Docker-Compose
1. Titulo
WordPress con PostgreSQL–pgAdmin en Docker-Compose

2. Tiempo de duración
Tiempo utilizado: 50 minutos

3. Fundamentos:
El uso de contenedores mediante Docker permite desplegar servicios de forma rápida, aislada y reproducible. Un contenedor encapsula dependencias, configuraciones y librerías necesarias para ejecutar una aplicación. Docker Compose facilita la ejecución de múltiples contenedores relacionados mediante un archivo YAML, permitiendo definir servicios como WordPress, MySQL y phpMyAdmin. Esta arquitectura facilita el despliegue de entornos completos sin conflictos entre versiones. En esta práctica se implementó un entorno que levanta WordPress conectado a MySQL dentro de contenedores, administrado mediante phpMyAdmin. Además, se definieron volúmenes persistentes y redes internas para la comunicación entre servicios.


4. Conocimientos previos.

Para realizar esta práctica, debemos tener claro los siguientes temas:
- Comandos básicos de Linux.
- Manejo de Docker Desktop.
- Edición de archivos YAML.
- Manejo básico de navegador.


5. Objetivos a alcanzar
- Implementar contenedores con Docker.
- Ejecutar WordPress y conectarlo con MySQL.
- Manipular archivos docker-compose.
- Administrar bases de datos mediante phpMyAdmin.

6. Equipo necesario:
- Computador Windows/Linux/Mac.
- Docker Desktop instalado.
- Editor de texto.
- Navegador moderno.


7. Material de apoyo.
- Documentación oficial de Docker: https://docs.docker.com/
- Documentación de phpMyAdmin: https://www.phpmyadmin.net/docs/
- WordPress Docs.
- Guía de asignatura.
- Linux cheat sheet.

8. Procedimiento

-Paso 1: Crear carpeta del proyecto.
<img src="img/car.jpeg" width="800px" />

-Paso 2: Crear el archivo docker-compose.yml y verificar el archivo creado.
<img src="img/yml.jpeg" width="800px" />


-Paso 3: Ejecutar Docker Compose.
<img src="img/doc.jpeg" width="800px" />


Paso 4: Acceder a WordPress.

<img src="img/word.png" width="800px" />


-Paso 5: Acceder a phpMyAdmin.
<img src="img/php.png" width="800px" />




9. Resultados esperados:

-WordPress instalado y accesible desde localhost:8080.
-phpMyAdmin funcionando correctamente en localhost:8081.
-El contenedor MySQL almacenando información en el volumen persistente.
-Los tres contenedores comunicándose dentro de la red interna definida por Docker Compose.

<img src="img/php.png" width="800px" />
<img src="img/word.png" width="800px" />

10. Bibliografía
Boettiger, C. (2015). An introduction to Docker for reproducible research. ACM SIGOPS.
Merkel, D. (2014). Docker: Lightweight Linux containers. Linux Journal.
Docker Inc. (2024). Docker Documentation. https://docs.docker.com
WordPress Foundation. (2024). WordPress Documentation. https://wordpress.org
phpMyAdmin Team. (2023). phpMyAdmin Documentation.


