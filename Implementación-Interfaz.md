# Implementación Interfaz
Para la interfaz se uso el programa _Qt Designer_, al generar el archivo **.py** la interfaz es considerada como una clase, en el que los elementos gráficos utilizados en ella son considerados como atributos. Asimismo al ser una clase tiene sus propios métodos por cada funcionalidad que tiene, de la misma manera, cuando uno de los elementos que tiene es accionado se ejecuta alguna de estas funciones. Se detallará las clases a continuación.

## Atributos
Los atributos utilizados y a funcionalidad de cada uno se muestran a continuación:
* **songs:** Recibe una lista con todas las direcciones de los archivos _.mp3_. Estas direcciones posteriormente nos permiten obtener datos como el nombre de la canción, el artista y el álbum. Para esto se usa la función _getSongs()_.

* **images:** De la misma manera que el atributo anterior, recibe una lista con todas las direcciones de los archivos _.jpg_, las imágenes corresponden a las caratulas de los albumes de las canciones utilizadas en este programa. Este atributo es usado principakmente para actualizar la información de las canciones.

* **songTitle, songAlbum, songArtist:** Estos 3 atributos reciben como su nombre lo indica, el nombre de la canción, el álbum y el artista de la canción respectivamente. Estos valores se obtienen de la función **play()** (el funcionamiento de esta función se encuentra explicado en al pagina: Funciones **Mixer y VLC**).

* **currentSong:** Este atributo define el indice de la canción que se encuentra reproduciendo, este atributo se usa para escoger un elemento del atributo _songs_.

* **offset:**  Este atributo sirve como indicador para determinar el _Playtime_ de la canción actual, principalmente se usa con el _slider_ de la duración de la canción, al modificar el valor al _slider_ este valor lo adquiere este atributo, posteriormente este valor se usa como parámetro de la función **setPlayTime()** (el funcionamiento de esta función se encuentra explicado en al pagina: **Funciones Mixer y VLC**).

* **isPaused:** Este atributo es usado para definir si la canción actual se encuentra pausada (este atributo es usado principalmente en la pagina: **Funciones Mixer y VLC**).

* **timerOled:** Este atributo sirve como timer para la pantalla OLED, esta permite volver a mostrar la información de la canción actual después de mostrar el botón presionado. (el funcionamiento de este parámetro se encuentra explicado en la pagina: **Display OLED**). 

* **timer**: Este timer nos funciona como un loop, este posteriormente se inicializa con 100ms. Posteriormente se utiliza en un evento que identifica cuando pasen estos 100ms se llamará a la función **loop()**. Posteriormente se explicará en que consiste esta función.

```py
    self.songs = createSongs.getSongs()
    self.images = createSongs.getImages()
    self.songTitle = ""
    self.songAlbum = ""
    self.songArtist = ""
    self.currentSong = 0
    self.offset = 0
    self.isPaused = False
    self.timerOled = QtCore.QTimer(self)
    self.timer = QtCore.QTimer(self)
    self.timer.start(100)
```

## Eventos de los componentes
Como se menciono anteriormente, la interfaz cuenta con componentes que permiten interactuar con ella, cuando se interactua con los componentes se ejecuta una función correspondiente a la acción realizada. Los eventos son los siguientes:

* **timerOled.timeout.connect(lambda : self.returnMonitor()):** Este evento se ejecuta cuando el timer de la pantalla OLED se termina, en este caso manda a llamar a la función **returnMonitor()**.

* **timer.timeout.connect(lambda: self.loop()):** Este evento es similar al anterior, consiste en llamar la función **loop()** cuando el timer llegue a 0, este evento es el mencionado en el atributo **timerOled**.

```py
self.timerOled.timeout.connect(lambda : self.returnMonitor())
self.timer.timeout.connect(lambda: self.loop())
```

* **button.clicked.connect():** Este evento es usado en total por 5 botones de la interfaz, _next song, play/pause, previous song, random song y repeat song_ cuando se le hace clic a uno de estos botones se manda a llamar a las siguientes funciones respectivamente:
1. **nextPressed()**
2. **playPressed()**
3. **rewindPressed()**
4. **randomPressed()**
5. **repeatPressed()**
```py
self.button_FF.clicked.connect(lambda : self.nextPressed())
self.button_Play.clicked.connect(lambda :self.playPressed(True))
self.button_Rewind.clicked.connect(lambda : self.rewindPressed())
self.button_Random.clicked.connect(lambda : self.randomPressed(True))
self.button_Repeat.clicked.connect(lambda : self.repeatPressed(True))
```

* **self.slider_MusicDuration.sliderReleased.connect(lambda : self.playTimeChanged()):** Este evento se acciona al mover la posición del _slider_, al soltarse se activa el evento lo que manda a llamar a la función **playtimeChanged()**.

* **self.slider_Volume.valueChanged.connect(lambda : self.changeVolume()):** Este evento se activa al mover el _slider_ del volumen, el ultimo valor de este será el parámetro que cambiara el volumen de la canción actual. Al activarse el elemento se llama a la función **changeVolume()**.

```py
self.slider_MusicDuration.sliderReleased.connect(lambda : self.playTimeChanged())
self.slider_Volume.valueChanged.connect(lambda : self.changeVolume())
```

* **self.listWidget.itemDoubleClicked.connect(self.songChoose):** Este evento selecciona dependiendo del item de la lista seleccionado pasar el indice de dicho ítem, usando es indice seleccionará la canción que se reproducirá. Al activar este evento se llamará a la función **songChoose()**.

```py
self.listWidget.itemDoubleClicked.connect(self.songChoose)
```
Cada una de las funciones mencionadas anteriormente en los eventos se encuentran detalladas en la siguiente sección.

## Funciones de Eventos
Estas funciones se crean a partir de los eventos anteriores, se irán mencionando de acuerdo a su aparición en el código de implementación.

### loop()
Esta función es la encargada de que en periodos de 100ms la canción ha terminado o sigue su reproducción, en el caso de que se termine la canción se verificará si es que se encuentra activado el botón de reproducción, en caso de que sea así entonce se volverá a repetir la canción, en el caso contrario se pasará a la siguiente canción usando la función **nextPressed**, de la misma manera se verifica si es que el _slider_ de la duración de la canción no se encuentra modificado por el usuario, en caso de que si este modificado, se modificará el valor del _slider_ del _Playtime_ con la función **updateSlider** 

Posteriormente se revisa si es que no se han recibido mensajes a través de UART (datos desde el teclado matricial), si es que se reciben dependiendo del dato recibido es que se mandara a llamar a las funciones **keyPadNumbers()** o **keyPadLetter**

```py
def loop(self):
    if Functions.checkMusicEnd():
        if self.button_Repeat.isChecked():
            self.playPressed(True)
        else:
            self.nextPressed()
    if not self.slider_MusicDuration.isSliderDown():
        self.updateSlider()

    dataUart = retoUART.readUart()
    if not dataUart.isnumeric():
        self.keyPadLetters(dataUart)
    else:
        self.keyPadNumbers(dataUart)
```
* **keyPadLetters:**
Cuando el teclado matricial envía letras se ejecutara la función correspondiente del botón asignado a cada letra, esta función sirve como alternativa al uso de a interfaz por parte del usuario usando en su lugar los botones del teclado, viene a sustituir todos los eventos anteriormente descritos.
```py
def keyPadLetters(self, data):
    if data == 'A':
        self.rewindPressed()
    if data == 'B':
        self.playPressed(False)
    if data == 'C':
        self.nextPressed()
    if data == '*':
        self.repeatPressed(False)
    if data == '#':
        self.randomPressed(False)
```
* **keyPadNumbers:**
En caso de recibir números desde el teclado matricial se espera durante 1 segundo en caso de que se quiera agregar un segundo número par así concatenarlos. Dependiendo del valor ingresado en caso de encontrarse entre los items de las canciones este valor será el indice de la nueva canción a reproducir, se reproduce esta nueva canción mandando a llamar a la función **setSong()** (esta función se encuentra detallada más adelante en esta pagina).
```py
def keyPadNumbers(self, data):
    number = int(data)
    retoOLED.showNumber(number)
    time.sleep(1)
    newData = retoUART.readUart()
    if newData.isnumeric():
        number = int(data + newData)
        retoOLED.showNumber(number)
    if number < len(self.songs):
        self.setSong(number)
    self.timerOled.start(1000)
```
* **updateSlider():**
Esta funcion mueve elñ valor del _slider del Playtime_ de la canción, para esto obtiene el tiempo actual en milisegundos, lo divide entre 1000 para convertirlo en entero y se trunca para así obtener un valor exacto, este valor se manda como valor del _slider_ para así actualizarla, posteriormente el _Playtime_ se divide en minutos y segundos, estos 2 datos se mandan con formato (0:00) para mostrarse en un label al lado del _Slider_ que es la que muestra el tiempo de reproducción de la canción.
```py
def updateSlider(self):
    playTime = Functions.getPlayTime(self.isPaused)//1000 
    minutes, seconds = divmod(playTime, 60)
    self.slider_MusicDuration.setValue(playTime)
    self.label_SoundStart.setText('{:2d}:{:02d}'.format(minutes, seconds))
```

### changeVolume()
Esta función se encarga de cambiar el volumen de la app por el valor ingresado mediante el _slider_ de volumen. Dependiendo el valor es que se cambiará la apariencia del label que se encuentra debajo del _slider_ de volumen, estos rangos muestran de manera clara si es que hay sonido o en que intensidad se encuentra.

```py
def changeVolume(self):
    Functions.changeVolume(self.slider_Volume.value())
    if (self.slider_Volume.value() == 0):
        self.label_Volume.setStyleSheet("color: rgb(255, 255, 255);\n"
            "border-image: url(:/newPrefix/volume__4.png);")
    else:
        if(self.slider_Volume.value()>0 and self.slider_Volume.value()<=33):
            self.label_Volume.setStyleSheet("color: rgb(255, 255, 255);\n"
            "border-image: url(:/newPrefix/volume__3.png);")
        if(self.slider_Volume.value()>33 and self.slider_Volume.value()<=66):
            self.label_Volume.setStyleSheet("color: rgb(255, 255, 255);\n"
            "border-image: url(:/newPrefix/volume__2.png);")
        if(self.slider_Volume.value()>66 and self.slider_Volume.value()<=100):
            self.label_Volume.setStyleSheet("color: rgb(255, 255, 255);\n"
            "border-image: url(:/newPrefix/volume__1.png);")
```
### returnMonitor()
Muestra el indica de la canción que se encuentra reproduciendo, su titulo, el artista y el álbum. Por ultimo detiene el timer de la pantalla OLED.
```py
def returnMonitor(self):
    retoOLED.showInfo(self.currentSong, self.songTitle, self.songArtist, self.songAlbum)
    self.timerOled.stop()
``` 

### playTimeChanged()
Esta función se encarga de cambiar el _Playtime_ de la canción al valor modificado por el usuario en el _slider_ de la canción, este valor se encuentra en segundos, se manda a llamar a la función **setPlayTime()** con el valor del tiempo y si es que la canción se esta reproduciendo o se encuentra en pausa (esta función se encuentra detallada en la pagina: **Funciones Mixer y VLC**).

```py
def playTimeChanged(self):
    self.offset = self.slider_MusicDuration.value()
    Functions.setPlayTime(self.offset, self.isPaused)
```
### songChoose()
A partir del ítem seleccionado en la lista de canciones es que se manda a llamar a la función **setSong()**.
* **setSong():**
Esta función cambia muchas cosas de la interfaz, primero hace que el ítem de la lista cambie el color del texto a blanco para que se identifique como que ya no se encuentre reproduciendo, cambia el indice de la canción por el nuevo valor (es decir, la siguiente canción), define que la canción no se encuentra pausada para que se ejecute automáticamente desde que se cambia la canción, y manda a llamar a la función **play()** (esta función se encuentra detallada en la pagina: **Funciones Mixer y VLC**). Finalmente se aplicaran todos los cambios usando la función **changeInformation()** (esta función tiene su propio apartado).
```py
def songChoose(self):
    number = self.listWidget.currentRow()
    self.setSong(number)

def setSong(self, number):
    self.changeList(QtGui.QColor(255,255,255))
    self.currentSong = number
    self.button_Play.setChecked(True)
    self.isPaused = False
    self.isPaused, self.songTitle, self.songArtist, self.songAlbum, albumCover, duration = Functions.play(self.songs[self.currentSong], self.isPaused, self.images)
    self.changeInformation(albumCover, duration)
```
### nextPressed()
Esta función modifica el elemento del indice actual de la lista, cambiando su color a blanco para así poder identificar que el ítem que se encuentra actualmente reproduciendo cambiará por lo que la reproducción pasará a otra canción, se cambia el _offset_ a 0 para mostrar que la canción se esta iniciando.

En caso de que el botón **Random** se encuentre activado se seleccionará un ítem aleatorio de la lista que sera la siguiente canción, en caso que no sea así entonces simplemente se pasará al próximo ítem iterando el índice actual. Se manda a llamar la función **play()** (esta función se encuentra detallada en la pagina: **Funciones Mixer y VLC**) y se cambia la información de la interfaz con la función **changeInformation()** (esta función tiene su propio apartado).
```py
def nextPressed(self):
    self.changeList(QtGui.QColor(255,255,255))
    self.offset = 0
    if self.button_Random.isChecked() == True:
        self.currentSong = random.randint(0, len(self.songs) - 1)
    else: 
        self.currentSong += 1
        if self.currentSong >= len(self.songs):
            self.currentSong = 0
    self.button_Play.setChecked(True)
    retoOLED.nextOled()
    self.isPaused = False
    self.isPaused, self.songTitle, self.songArtist, self.songAlbum, albumCover, duration = Functions.play(self.songs[self.currentSong], self.isPaused, self.images)
    self.changeInformation(albumCover, duration)
    self.timerOled.start(1000)
```
### rewindPressed()
Esta función modifica el elemento del indice actual de la lista, cambiando su color a blanco para así poder identificar que el ítem que se encuentra actualmente reproduciendo cambiará por lo que la reproducción pasará a otra canción, se cambia el _offset_ a 0 para mostrar que la canción se esta iniciando. Esto únicamente pasará si es que el tiempo transcurrido de la canción es menor a los 5 segundos, esto es debido a que al estar en este rango de tiempo la canción cambiara pasando a la canción anterior (o una canción con indice aleatorio en caso de que el botón _random song_ se encuentre activado).

En caso de que el tiempo transcurrido de la canción haya superado los 5 segundos, la canción se reiniciara, manteniendo el mismo indice de la canción para que se "repita", se establece _isPause_ como falso para que así se reproduzca la canción automáticamente. Se manda a llamar la función **play()** (esta función se encuentra detallada en la pagina: **Funciones Mixer y VLC**) y se cambia la información de la interfaz con la función **changeInformation()** (esta función tiene su propio apartado).
```py
def rewindPressed(self):
    self.offset = 0
    songDuration = Functions.getPlayTime(self.isPaused)//1000
    if songDuration <= 5:
        self.changeList(QtGui.QColor(255,255,255))
        if self.button_Random.isChecked() == True == True:
            self.currentSong = random.randint(0, len(self.songs) - 1)
        else: 
            self.currentSong -= 1
            if self.currentSong < 0:
                self.currentSong = len(self.songs) - 1
        self.button_Play.setChecked(True)
        retoOLED.previousOled()
    else:
        self.currentSong = self.currentSong
    self.isPaused = False
    self.isPaused, self.songTitle, self.songArtist, self.songAlbum, albumCover, duration = Functions.play(self.songs[self.currentSong], self.isPaused, self.images)
    self.changeInformation(albumCover, duration)
    self.timerOled.start(1000)
```

### playPressed()
Esta funcióm define si es que se selecciono el botón mediante la Interfaz o con el teclado matricial. Cuando el botón es accionado, se muestra en el monitor Oled el signo de reproducción y usando la función **play()** (el funcionamiento de esta función se encuentra explicado en al pagina: Funciones **Mixer y VLC**).y se actualiza la información con la función **changeInformation()** (esta función tiene su propio apartado). En caso de que el botón se encuentre desactivado, en el monitor OLED se mostrará el botón de pausa y se determinará el nuevo valor del atributo _isPaused_.
```py
def playPressed(self, inputGui):
    if  not inputGui:
        self.button_Play.setChecked(not self.button_Play.isChecked())

    if self.button_Play.isChecked() == True:
        retoOLED.playOled()
        self.isPaused, self.songTitle, self.songArtist, self.songAlbum, albumCover, duration = Functions.play(self.songs[self.currentSong], self.isPaused, self.images)
        self.changeInformation(albumCover, duration)
    else:
        retoOLED.pauseOled()
        self.isPaused = Functions.pause(self.isPaused)
    self.timerOled.start(1000)
```
### randomPressed
Esta función detecta si es que se ha accionado este botón mediante la interfaz o con el teclado matricial. En caso de que haya sido con el teclado matricial cambia el valor del botón para que así se modifique su imagen sin la necesidad de interactuar directamente con la interfaz. 
Esto permitirá que las funciones que se encargan de los botones _previous song_ y _next song_ modifiquen su comportamiento, en este caso, que se avance o se retroceda a una canción aleatoria. 
En la pantalla OLED se muestra el botón.
```py
def randomPressed(self, inputGui):
    if not inputGui:
        self.button_Random.setChecked(not self.button_Random.isChecked())
    retoOLED.randomOled()
    self.timerOled.start(1000)
```
### repeatPressed
Esta función detecta si es que se ha accionado este botón mediante la interfaz o con el teclado matricial. En caso de que haya sido con el teclado matricial cambia el valor del botón para que así se modifique su imagen sin la necesidad de interactuar directamente con la interfaz. 
Esto permitirá que la función que se encarga del botón  _next song_ modifique su comportamiento, en este caso, que al terminar la canción si es que se encuentra activado se repita. 
En la pantalla OLED se muestra el botón.
```py
def repeatPressed(self, inputGui):
    if not inputGui:
        self.button_Repeat.setChecked(not self.button_Repeat.isChecked())

    retoOLED.repeatOled()
    self.timerOled.start(1000)
```
## Funciones changeInformation() y changeList()
Estas 2 funciones se encuentran en este apartado debido a que estas 2 funciones son la base de la interfaz, ya que son ambas las que modifican todo el aspecto de ella, además estas funciones son importantes ya que el uso de todos los botones generan un cambio en la interfaz.

* **changeInformation():**
Lo primero que realiza la función es cambiar la _StyleSheet_ del _label_ por la imagen del álbum de la canción que se encuentra reproduciendo.
Se modifican unos _labels_ que contienen el titulo de la canción y y el artista, se modifica el valor del _slider_ que contiene el _Playtime_ de la canción actual para que así coincida con su valor máximo y usando esta misma duración asignamos los minutos y segundos con el formato (0:00)a la _label_ que contiene la duración total de la canción. Finalmente se llama a la función **changeList()** para modificar el ítem en la lista cambiándolo de color.
```py
def changeInformation(self, albumCover, duration):
    self.label.setStyleSheet("border-image: url(:/newPrefix/"+albumCover+");\n")
    self.label_2.setText(self.songTitle)
    self.label_3.setText(self.songArtist)
    self.slider_MusicDuration.setMaximum(duration)
    minutes, seconds = divmod(duration, 60)
    self.label_SoundEnd.setText('{:2d}:{:02d}'.format(minutes, seconds))
    self.changeList(QtGui.QColor(119,221,119))
```
* **changeList():**
Esta función modifica la _List WIdget_. Para modificar la lista hace uso de un ítem.  Este ítem se crea como un string, el primer dato es el indice de la canción con formato (00), se agrega el titulo de la canción y el artista.
Se hace un reemplazo, el ítem que se encuentra originalmente en la lista es retirado de esta. El nuevo ítem creado en esta función se le asigna un color verde para así poder mostrar gráficamente que este ítem el que se esta reproduciendo, el nuevo ítem se ingresa en el mismo lugar en el que fue retirado el ítem anterior.
```py
def changeList(self, color):
    audiofile = eyed3.load(self.songs[self.currentSong])
    item = "{:02d}".format(self.currentSong) + " " + str(audiofile.tag.title) + " - " + str(audiofile.tag.artist)
    i = QtWidgets.QListWidgetItem(item)
    self.listWidget.takeItem(self.currentSong)
    i.setForeground(color)
    self.listWidget.insertItem(self.currentSong, i)
    self.timerOled.start(1000)
```