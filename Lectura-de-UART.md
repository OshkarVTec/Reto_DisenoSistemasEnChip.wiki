El archivo _retoUART_ lee los datos enviados a través de UART. Para esto utiliza la librería serial
Consiste de una sola función que lee los datos que se encuentren en espera en el puerto. Se realiza una comprobación de formato para descartar datos erróneos y se toma solo el caracter de interés,el cuál es devuelto por la función.

```c
import serial
import time
ser=serial.Serial(
port='/dev/ttyACM0',
baudrate= 19200,
parity= serial.PARITY_NONE,
stopbits= serial.STOPBITS_ONE,
bytesize= serial.EIGHTBITS,timeout=1)

def readUart():
    keypadData = ser.readline(ser.in_waiting)
    if len(keypadData) == 2 and keypadData != b'':
        dataString = keypadData.decode()
        return dataString[0]
    return ""
```

