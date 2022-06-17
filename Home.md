# Reto: Reproductor de Música

## Objetivo 
Usar los conocimientos sobre _microcontroladores_, _Freertos_ y _Python_ para desarrollar, diseñar e implementar un reproductor de música que será controlado a través de un _teclado matricial_ (Para saltar o regresar a la canción), tendrá una interfaz grafica que se verá desde la _Raspberry_ y mostrará el álbum, artista y nombre de la canción en la pantalla _OLED_
## Desarrollo
Para poder alcanzar todos estos objetivos que completarían el reto del reproductor, realizamos este proyecto en varias tareas que abarcarán cada uno de los objetivos a continuación la descripción de cada uno
### Pantalla OLED
Para esta parte se utilizaron las librerías _Board_, _Busio_, _PIL_, para poder utilizar los comandos que hicieran funcionar a la OLED, así mismo se creo una clase llamada OLED que su principal método nos imprime en la pantalla la información de la canción (artista, canción y álbum).



![image](https://user-images.githubusercontent.com/88802298/174127436-c4014f96-403e-475d-9a8f-657186850873.png)
### Código para la interfaz del reproductor
Para que nuestro reproductor estuviera completo se creo una interfaz con el lenguaje _PYTHON_ que nos permitió usar _PYGAME, QTDesigner, PyQt5_ con la que pudimos crear la siguiente interfaz

![Qtdesigner](https://user-images.githubusercontent.com/100887194/174207627-294bb967-1eee-4a47-a057-608e7f138caa.jpeg)

 
El siguiente paso fue crear métodos dentro de nuestra interfaz, parar que nos permitiera hacer el salto de canción, retroceso, preproducción aleatoria,  pausa y reanudar, por lo que había que trabajar con archivos MP3 previamente descargados (100 archivos)
para poder manejar mejor estos archivos (Canciones) se utilizó la librería _python-vlc_ lo que facilito bastante el trabajo dándonos el siguiente resultado:

![image](https://user-images.githubusercontent.com/88802298/174127681-7efb3604-08bd-4dfe-8735-3f7a5ab7a312.png)

### Teclado Matricial
Finalmente era necesario un teclado que nos permitiera controlar el funcionamiento de nuestro reproductor, para eso usamos nuestros conocimientos en interrupciones (Microcontroladores), con FreeRTOS, para conectar cada columna a un pin que pudiera causar una interrupción, para luego verificar en que fila estaba cuando ocurrió dicha interrupción y así descifrar el digito presionado, una vez obtenido el digito, este era enviado mediante UART (esto se trabajo en un sketch de Arduino aunque se uso lenguaje c).
![keypad](https://user-images.githubusercontent.com/100887194/174211864-3a35e820-c66a-4fe8-8e67-f46b39e0e506.png)

Finalmente se creo otro método en la  interfaz del reproductor para leer el dato del UART, y así el reproductor ejecutara una acción como, siguiente cancion, cancion anterior, play o pausa_, en caso de recibir una letra, si por el contrario se recibía un numero, se reproducía dicho numero el cancion.
obtuvimos el siguiente resultado:

![image](https://user-images.githubusercontent.com/88802298/174124910-b404cec3-7716-4946-be96-e9c5ae2faa76.png)

## Resultados
Finalmente, una vez que amalgamamos los diferentes procesos del desarrollo tenemos listo nuestro Reproductor mp3 a continuación un video de la ejecución y presentación completa del proyecto 
![image](https://user-images.githubusercontent.com/88802298/174137555-868efa10-0c40-4595-8b01-a2376935f061.png)

[Video:](https://www.youtube.com/watch?v=Sfsy040eBfI)
## Conclusión 
Jeza: Fue un proyecto demandante y una razón de esto es el uso de las librerías, ya que algunas ejecutaban las funciones correctamente en la raspberry o funcionaban bastante diferente que en Windows haciendo indispensable que se programara en la raspberry para poder correctamente los códigos
Angel: Considero que este proyecto fue bastante enriquecedor, y que a pesar de los inconvenientes presentados como errores en algunas librerías, como equipo logramos buscar una alternativa que nos ayudara a cumplir con todos los requisitos que se nos solicitaron y de esta manera demostrar y poner en practica todos los conocimientos adquiridos a lo largo de la materia. 
