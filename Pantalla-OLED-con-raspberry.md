## **Descripción:**
En esta práctica se busca explorar y comprobar el funcionamiento del protocolo de comunicación I2C en una Raspberry Pi mediante la conexión de una pantalla OLED de 128x32 píxeles, la cual será utilizada para mostrar información enviada desde el sistema, por un lado se mostrara de manera automática el nombre completo de los integrantes del equipo en la pantalla OLED("Bruno, Ivan y Omar"),después se permitirá que el usuario introduzca manualmente un mensaje desde el teclado de la computadora conectada a la Raspberry Pi, el cual también será desplegado en la pantalla, con una longitud máxima de 50 caracteres, Para lograr esta funcionalidad, se empleará en Python, utilizando las librerías Adafruit CircuitPython SSD1306 para el control de la pantalla, y Pillow (PIL) para la generación de imágenes y texto. 

## **Herramientas utilizadas:**
* Raspberry Pi 

* Pantalla OLED 128x32 píxeles con interfaz I2C

* Cables jumpers (hembra-hembra)

* Fuente de alimentación estable para la Raspberry Pi

## **Metodología:**

**Para llevar a cabo la práctica, se diseñó un sistema básico de salida de datos visuales utilizando la pantalla OLED 128x64 conectada mediante el protocolo I2C a una Raspberry Pi. El procedimiento seguido fue el siguiente:**

1. Conexión de hardware: Se conectaron los pines SDA (GPIO2) y SCL (GPIO3) de la Raspberry Pi a los pines correspondientes de la pantalla OLED, además de alimentar la pantalla con 3.3 V y GND desde la propia Raspberry Pi.

1. Instalación de librerías: Se instalaron las librerías necesarias en el entorno Python de la Raspberry Pi, incluyendo adafruit-circuitpython-ssd1306 para el manejo del display y PIL para el renderizado de texto e imágenes.

1. Despliegue de texto fijo: Se utilizó ImageDraw y ImageFont de PIL para crear una imagen en memoria con los nombres completos de los integrantes del equipo, la cual fue enviada y mostrada en la pantalla OLED.

1. Entrada del usuario: Se habilitó una entrada por teclado desde la terminal (usando input()), permitiendo al usuario ingresar un mensaje de hasta 50 caracteres, que también fue renderizado y enviado a la pantalla OLED.

1. Actualización dinámica de la pantalla: El sistema borra el contenido anterior y muestra el nuevo mensaje ingresado por el usuario en tiempo real, permitiendo una comunicación interactiva con el hardware.

**Por otro lado, nuestras condiciones de operación, fueron:**

* Voltaje de operación del I2C: 3.3 V, compatible entre la Raspberry Pi y la pantalla OLED.

* Límites de entrada del usuario: Longitud máxima de 50 caracteres para asegurar visibilidad en la pantalla sin desbordamiento.

## Análisis del código:

```python
from board import SCL, SDA
import busio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306
import time
```
Se importan las bibliotecas necesarias:

* board proporciona los pines I2C (SCL y SDA) del microcontrolador.

* busio permite inicializar una conexión I2C.

* PIL (Python Imaging Library) se usa para crear y dibujar imágenes (texto) que serán mostradas en la pantalla OLED.

* adafruit_ssd1306 es la biblioteca para controlar pantallas OLED basadas en el chip SSD1306.

* time permite manejar retardos en la ejecución del programa.

***

```python
i2c = busio.I2C(SCL, SDA)
disp = adafruit_ssd1306.SSD1306_I2C(128, 32, i2c)

```
Se crea una conexión I2C usando los pines SCL y SDA, y se inicializa el objeto disp, que representa una pantalla OLED de 128x32 píxeles controlada por el chip SSD1306.

***
```python
disp.fill(0)
disp.show()

```
Se limpia la pantalla y luego se actualiza la pantalla con ese estado vacío.

***

```python
width = disp.width
height = disp.height

```
Se almacenan las dimensiones de la pantalla en variables para su uso posterior al crear imágenes.

***

```python
def imprimeNombres(texto):
    image = Image.new('1', (width, height))
    draw = ImageDraw.Draw(image)
    font = ImageFont.load_default()
    
    time.sleep(2)
    draw.text((15, 20), texto, font=font, fill=255)
    disp.image(image)
    disp.show()

```
Se define una función llamada imprimeNombres que:

1. Crea una imagen en blanco y negro ('1') del mismo tamaño que la pantalla.

1. Permite dibujar sobre la imagen con ImageDraw.

1. Usa una fuente predeterminada.

1. Espera 2 segundos.

1. Dibuja el texto recibido en una posición (15, 20) sobre la imagen.

1. Muestra esa imagen en la pantalla OLED.

***

```python

imprimeNombres("Bruno, Ivan y Omar")
time.sleep(2)

```
Se llama a la función con el texto "Bruno, Ivan y Omar" para mostrarlo en la pantalla. Luego se espera 2 segundos.

***

```python

mensaje = input("Escribe un mensaje (máximo 50 caracteres): ")
mensaje = mensaje[:50]  # Limitar a 50 caracteres
```
Se solicita al usuario que escriba un mensaje desde el teclado, si el mensaje supera los 50 caracteres, se recorta a ese límite para evitar desbordar la pantalla.

***

```python

imprimeNombres(mensaje)
time.sleep(3)

```
Se llama nuevamente a la función imprimeNombres para mostrar el mensaje ingresado por el usuario. Luego se espera 3 segundos antes de finalizar el programa.


***

## Resultados:
Resultado esperado:

Al ejecutar el programa, se espera que la pantalla OLED conectada a la Raspberry Pi muestre inicialmente el mensaje "Bruno, Ivan y Omar" durante unos segundos y uego, el sistema debe solicitar al usuario un mensaje por teclado (con un límite de 50 caracteres), el cual será procesado y mostrado en la misma pantalla OLED, este comportamiento confirmaría que la pantalla OLED se ha inicializado correctamente mediante la interfaz I2C, que las bibliotecas necesarias (como PIL y adafruit_ssd1306) funcionan sin errores.

Resultado obtenido:

Durante la ejecución del programa, la pantalla OLED mostró correctamente el texto inicial “Bruno, Ivan y Omar” tras un breve retardo y posteriormente, al introducir un mensaje por teclado, el texto ingresado se desplegó exitosamente en la pantalla durante unos segundos, respetando el límite de 50 caracteres definido en el código.

Errores detectados y calibración:

Durante el desarrollo de la práctica, surgió un inconveniente relacionado con la pantalla OLED, al ejecutar el código por primera vez, la pantalla no respondía, permanecía en negro y no mostraba el texto programado, pero después de verificar el código y las conexiones, se procedió a desconectar físicamente la pantalla OLED de los pines de la Raspberry Pi y luego volver a conectarla, asegurándose de que los cables I2C (SCL y SDA) estuvieran firmemente conectados, esta acción permitió que la pantalla se inicializara correctamente en los siguientes intentos.

[Link de video prueba:](https://youtube.com/shorts/pW-eR5DAmA4)

## Conclusión:

La implementación de este proyecto permitió poner en práctica el uso de una pantalla OLED controlada mediante la interfaz I2C en una Raspberry Pi, demostrando cómo es posible visualizar texto dinámicamente utilizando bibliotecas como busio, PIL y adafruit_ssd1306, se logró cumplir con los objetivos planteados, los cuales fueron mostrar un mensaje predeterminado y permitir al usuario introducir texto personalizado para desplegarlo en el dispositivo.
