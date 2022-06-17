El archivo retoOLED.py contiene las funciones necesarias para imprimir imágenes y datos en la pantalla OLED. 
# Librerías

Las librerías utilizadas son las siguientes:
* **Board**. Es una librería para GPIO. Sirve para identificar los puertos de entrada y salida de datos.
* **busio**. Sirve para utilizar los buses de In/Out de manera sencilla, declarando el protocolo de comunicación.
* **PIL**. Sirve para el procesamiento y edición de imágenes.
* **Adafruit ssd1306**. Sirve para enviar la información a la pantalla OLED.
* **Pathlib**. Sirve para obtener direcciones en las carpetas del sistema operativo.
Además, se importó el archivo demo_opts. Este archivo es proporcionado por la librería Luma, la cual se importa dentro del mismo. Luma sirve para mostrar imágenes en la pantalla OLED.

```py
from board import SCL, SDA
import busio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306
from pathlib import Path
from demo_opts import get_device
```
# Configuración

Las siguientes líneas funcionan como configuración inicial de la pantalla, declarando los puertos y el tipo de comunicación, además de iniciar una imágen sobre la cual se puede escribir el texto.
```py
i2c = busio.I2C(SCL, SDA)
disp = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c)
disp.fill(0)
disp.show()
image = Image.new('1', (128, 64))
draw = ImageDraw.Draw(image)
```
# Funciones
* ## showInfo:

Esta es la función encargada de mostrar la información de una canción. Recibe como parámetros los datos de la canción y los escribe sobre una imagen utilizando las funciones de PIL. Además dibuja un rectángulo vacío para borrar el contenido anterior de la pantalla.
```py
def showInfo(number, name, artist, album):
    disp.fill(0)
    disp.show()
    draw.rectangle(((0, 00), (128, 64)), fill="black")
    fontSize2= 15
    fontSize1= 10
    font1 = ImageFont.truetype("/usr/share/fonts/truetype/liberation2/LiberationSans-Regular.ttf",fontSize1)
    font2 = ImageFont.truetype("/usr/share/fonts/truetype/liberation2/LiberationSans-Regular.ttf",fontSize2)
    if len(name) > 17:
        font2 = font1
    title = str(number) + " " + name
    draw.text((1, 10), title, font = font2, fill = 255)
    draw.text((1, 35), artist, font = font1, fill = 255)
    draw.text((1, 50), album, font = font1, fill = 255)
    disp.image(image)
    disp.show()
```

* ## showNumber:

Esta función muestra un número en el centro de la pantalla. Funciona de la misma manera que la función showInfo, ya que recibe el número como tipo string.

```py
def showNumber(number):
    disp.fill(0)
    disp.show()
    draw.rectangle(((0, 00), (128, 64)), fill="black")
    fontSize1= 40
    font1 = ImageFont.truetype("/usr/share/fonts/truetype/liberation2/LiberationSans-Regular.ttf",fontSize1)
    draw.text((40, 10), str(number), font = font1, fill = 255)
    disp.image(image)
    disp.show()
```
* ## Funciones de impresión de imagen:

El resto de las funciones imprimen las distintas imágenes correspondientes al botón presionado. El funcionamiento de todas es igual, cambiando solo el archivo de imágen a mostrar. Utilizan la librería Luma para mostrar una imágen de 64x64 en el centro de la OLED.

```py
def randomOled():
    device = get_device()
    img_path = str(Path(__file__).resolve().parent.joinpath('images', 'random_oled.jpeg'))
    logo = Image.open(img_path).convert("RGBA")

    background = Image.new("RGBA", device.size, "white")
    posn = ((device.width - logo.width) // 2, 0)
    background.paste(logo, posn)
    device.display(background.convert(device.mode))

def repeatOled():
    device = get_device()
    img_path = str(Path(__file__).resolve().parent.joinpath('images', 'repeat_oled.jpeg'))
    logo = Image.open(img_path).convert("RGBA")

    background = Image.new("RGBA", device.size, "white")
    posn = ((device.width - logo.width) // 2, 0)
    background.paste(logo, posn)
    device.display(background.convert(device.mode))

def playOled():
    device = get_device()
    img_path = str(Path(__file__).resolve().parent.joinpath('images', 'play_oled.png'))
    logo = Image.open(img_path).convert("RGBA")

    background = Image.new("RGBA", device.size, "white")
    posn = ((device.width - logo.width) // 2, 0)
    background.paste(logo, posn)
    device.display(background.convert(device.mode))

def pauseOled():
    device = get_device()
    img_path = str(Path(__file__).resolve().parent.joinpath('images', 'pause_oled.png'))
    logo = Image.open(img_path).convert("RGBA")

    background = Image.new("RGBA", device.size, "white")
    posn = ((device.width - logo.width) // 2, 0)
    background.paste(logo, posn)
    device.display(background.convert(device.mode))

def nextOled():
    device = get_device()
    img_path = str(Path(__file__).resolve().parent.joinpath('images', 'next_oled.png'))
    logo = Image.open(img_path).convert("RGBA")

    background = Image.new("RGBA", device.size, "white")
    posn = ((device.width - logo.width) // 2, 0)
    background.paste(logo, posn)
    device.display(background.convert(device.mode))

def previousOled():
    device = get_device()
    img_path = str(Path(__file__).resolve().parent.joinpath('images', 'previous_oled.png'))
    logo = Image.open(img_path).convert("RGBA")

    background = Image.new("RGBA", device.size, "white")
    posn = ((device.width - logo.width) // 2, 0)
    background.paste(logo, posn)
    device.display(background.convert(device.mode))
```