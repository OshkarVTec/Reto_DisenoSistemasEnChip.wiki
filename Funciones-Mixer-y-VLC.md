Estas funciones fueron desarrolladas en el archivo _Functions.py_. Estas funciones son llamadas desde el archivo de implementación. Las funciones son _play_, _pause_, _checkMusicEnd_, _setPlayTime_, _getPlayTime_, _changeVolume_. Las acciones de cada función se explican a continuación:
* ## Play:
Esta función se encarga de asignar valores a los atributos _songTitle_, _songArtist_, _songAlbum_ y _duration_. Estos valores son utilizados para actualizar la información de la canción que aparece en la interfaz también modifica el slider usando el valor de la duración de la canción. 

Modifica asimismo el valor _isPaused_ que es el que define el estado del botón de Reproducción/Pausa.

Dependiendo de este valor es que la canción actual se pausará o se reproducirá la canción que se haya especificado mediante la dirección _songPath_.

```py
def play(songPath, isPaused, images):
   audiofile = eyed3.load(songPath)
   for x in range (len(images)):
      if (str(audiofile.tag.album)+".jpg") == images[x]:
         albumCover = images[x]
   songTitle = str(audiofile.tag.title)
   songArtist = str(audiofile.tag.artist)
   songAlbum = str(audiofile.tag.album)
   duration = int(audiofile.info.time_secs)
   if (isPaused):
      player.set_pause(0)
   else:
      media = instance.media_new_path(songPath) #Your audio file here
      player.set_media(media)
      player.play()
   isPaused = False
   return isPaused, songTitle, songArtist, songAlbum, albumCover, duration
```
* ## Pause:
Esta función se encarga de cambiar el valor de _isPaused_, esto permitirá que la función _play_ al examinar esta variable pueda determinar si reproducir o pausar la variable.
```py
def pause(isPaused):
   player.set_pause(1)
   isPaused = True
   return isPaused
```
* ## checkMusicEnd:
Esta función analiza _player.get_state()_ tiene un valor de 6, esto indica si es que la canción ha terminado. este valor permitirá que en la función _loop_ del archivo de Implementación se revise si el botón _Repeat_ o _Random_ pueden realizar su función.
```py
def checkMusicEnd():
    if player.get_state() == 6:
       return True
    return False
```
* ## setPlayTime:
Esta función nos permite definir el tiempo de la canción en la que se quiera reproducir, para esto se utiliza un comando de la librería de *vlc* _player.set_time(), para definir esto, la función necesita como parámetro el tiempo en segundos, se convertirá en mili segundos y reproducirá la canción actual.

En caso de que la canción se encuentre pausada, esta pausa se mantendrá, en caso de que la canción se este reproduciendo, seguirá en este estado aun le modifiquemos el _Playtime_.

```py
def setPlayTime(playTime, isPaused):
    player.play()
    player.set_time(playTime * 1000) 
    if isPaused:
        pause(isPaused)
```

* ## getPlayTime:
Esta función regresa el _Playtime_ actual de la canción independientemente de que la canción se encuentre reproduciendo o este en pausa, esta función regresa el _Playtime_ en mili segundos. Esta función sirve específicamente en un _label_. Este _label_ muestra el _Playtime_ de la canción.

```py
def getPlayTime(isPaused):
   if player.is_playing() or isPaused:
      return player.get_time()
   return 0
```
* ## changeVolume:
Esta función permite modificar el volumen de la canción, recibe como parámetro un valor que se definirá usando un _slider_ de la interfaz.

```py
def changeVolume(volume):
   player.audio_set_volume(volume)
```