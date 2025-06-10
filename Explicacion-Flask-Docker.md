## Antes (hello.py)

Generaba una salida HTML usando print directamente

Para pasar datos (como nombre) usaba query strings y manejo manual

No hay estructura clara (todo en un solo script)

## Despues (app.py)

Retorna texto HTML desde una función Python

Flask recibe datos usando request.args de forma sencilla

### en resumen :

Antes: Python funcionaba como un programa que solo respondía a una petición y terminaba (CGI).

Ahora: Python corre continuamente un servidor web (Flask) que atiende muchas peticiones, con rutas claras y lógica separada.

# Evidencias del proceso :

## Con este comando:
### build -t ejemplo-flask
lo usamos para crear una imagen Docker con el nombre ejemplo-flask, usando los archivos y configuraciones que estén en la carpeta actual.
![imagen](https://github.com/user-attachments/assets/48673524-d43f-4650-a453-a1a1ff49dacd)

## docker run -d -p 5000:5000 ejemplo-flask

Con este comando lo usamos para ejecutar la imagen ejemplo-flask en un contenedor usar el puerto 5000 del contenedor 

![imagen](https://github.com/user-attachments/assets/946b1840-3b80-4bb8-b545-c7e041ec0eeb)

Podemos observar como se ejecuto el comando en el puerto establecido y seguidamente aplico el comando docker ps para ver el contenedor que se inicio y en efecto la app en flask esta corriendo de manera local

## Finalmente la app funcionando

![imagen](https://github.com/user-attachments/assets/56b9cad7-a358-4a69-b6a1-4e05bf448a31)
