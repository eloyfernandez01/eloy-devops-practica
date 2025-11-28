## Tienda Online

Autor: Eloy Fernández

## Descripción del Proyecto

Este proyecto implementa una aplicación Python que simula una tienda online básica, con modelos y servicios encargados de gestionar productos y operaciones.
El archivo main.py ejecuta pruebas simples del funcionamiento de la tienda.

## DOCKER
### Construir la imagen
docker build -t eloy/tienda-online:latest .

### Como ejecutar la imagen
docker run --rm eloy/tienda-online:latest
docker run --rm \
  -e ENTORNO=produccion \
  eloy/tienda-online:latest

### variables del entorno sportadas 
Variable	Descripción
ENTORNO	Define el modo de ejecución (dev, produccion, etc.)

### Salida esperada:
Al ejecutar la imagen con Docker, el archivo main.py debería:

Crear o cargar productos

Llamar a los métodos de los servicios

Mostrar operaciones realizadas en la tienda

Imprimir mensajes de funcionamiento correcto

Producto agregado: Camiseta
Producto agregado: Pantalón
Listado de productos:
- Camiseta
- Pantalón
Operación completada correctamente.

### Contenido del repositorio 
Código Python de la tienda

dockerfile

.dockerignore

requirements.txt

README completo con:

Construcción de imagen

Ejecución

Variables de entorno

Pruebas

Pull de imagen

### flujo git utilizado
Rama principal: main

Rama de desarrollo: feature/docker

Pull Request mergeado hacia main


