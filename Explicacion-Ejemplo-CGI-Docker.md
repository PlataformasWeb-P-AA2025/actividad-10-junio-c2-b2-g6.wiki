# Explicacion script

## Importacion CGI




### Paso 1

Imprime una linea Content Type para indicar que se trata de contenido HTML, seguido de una línea en blanco, tal como requiere CGI.

![imagen](https://github.com/user-attachments/assets/5d7b30ad-11f0-4a01-9a02-f84ea615e7e9)

### Paso 2

Primero se establece el encabezado para indicar que se trata de contenido HTML

![imagen](https://github.com/user-attachments/assets/e3bdcce7-514c-4223-87d9-575f3623d33b)

### Paso 3

Hace que se pueda recibir datos de un formulario HTML

![imagen](https://github.com/user-attachments/assets/e0d319e7-c1ab-44d4-82b8-d7ff8a01d210)

### Paso 4

Obtiene el valor del parámetro 'name' del formulario si no tiene un valor por defecto como 'Invitado'

![imagen](https://github.com/user-attachments/assets/d52e0368-55b7-491f-8cb1-e9566422f9ab)

### Paso 5

Imprime el contenido HTML

![imagen](https://github.com/user-attachments/assets/30cbe650-3d9e-4cc3-b9ce-62e51ab6b746)



## Evidencias Ejecucion

### Ejecucion `docker build -t apache-cgi .`

![imagen](https://github.com/user-attachments/assets/04e25a95-8d4f-441b-8a54-33ce40d7dcc2)


### Ejecucion `docker run -d -p 8080:80 apache-cgi`

![imagen](https://github.com/user-attachments/assets/e04c6240-25c0-43c9-80b2-e7d7e239ca90)


## Resultado

![imagen](https://github.com/user-attachments/assets/1df5d857-e569-4a23-9b80-f54faca30d46)

