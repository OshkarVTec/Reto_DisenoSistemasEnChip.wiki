# Implementación Interfaz
Para la interfaz se usó el programa _Qt Designer_, al generar el archivo **.py** la interfaz es considerada como una clase, en el que los elementos gráficos utilizados en ella son considerados como atributos. Asimismo al ser una clase tiene sus propios métodos por cada funcionalidad que tiene, de la misma manera, cuando uno de los elementos que tiene es accionado se ejecuta alguna de estas funciones. Se detallará las clases a continuación.

## Atributos
Los atributos utilizados y a funcionalidad de cada uno se muestran a continuación:
* **songs:** Recibe una lista con todas las direcciones de los archivos _.mp3_. Estas direcciones posteriormente nos permiten obtener datos como el nombre de la canción, el artista y el álbum. Para esto se usa la función _getSongs()_.

* **images:** De la misma manera que el atributo anterior, recibe una lista con todas las direcciones de los archivos _.jpg_, las imágenes corresponden a las caratulas de los albumes de las canciones utilizadas en este programa. Este atributo es usado principakmente para actualizar la información de las canciones.

* **songTitle, songAlbum, songArtist:** Estos 3 atributos reciben como su nombre lo indica, el nombre de la canción, el álbum y el artista de la canción respectivamente. Estos valores se obtienen de la función **play()** (el funcionamiento de esta función se encuentra explicado en al pagina: Funciones **Mixer y VLC**).

* **currentSong:** Este atributo define el indice de la canción que se encuentra reproduciendo, este atributo se usa para escoger un elemento del atributo _songs_.

* **offset:**  Este atributo sirve como indicador para determinar el _Playtime_ de la canción actual, principalmente se usa con el _slider_ de la duración de la canción, al modificar el valor al _slider_ este valor lo adquiere este atributo, posteriormente este valor se usa como parámetro de la función **setPlayTime()** (el funcionamiento de esta función se encuentra explicado en al pagina: **Funciones Mixer y VLC**).

* **isPaused:** Este atributo es usado para definir si la canción actual se encuentra pausada (este atributo es usado principalmente en la pagina: **Funciones Mixer y VLC**).

* **timerOLED: ** Este atributo sirve como timer para la pantalla OLED, esta permite volver a kostrar la información de la canción actual despues de ostrar el botón presionado. (el funcionamiento de este parámetro se encuentra explicado en la pagina: **Display OLED**). 