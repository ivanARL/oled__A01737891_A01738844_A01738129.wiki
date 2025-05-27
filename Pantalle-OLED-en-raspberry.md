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

1. Inicialización del bus I2C: Mediante el módulo board y busio de CircuitPython, se configuró el canal I2C y se detectó la dirección de la pantalla OLED (comúnmente 0x3C).

1. Despliegue de texto fijo: Se utilizó ImageDraw y ImageFont de PIL para crear una imagen en memoria con los nombres completos de los integrantes del equipo, la cual fue enviada y mostrada en la pantalla OLED.

1. Entrada del usuario: Se habilitó una entrada por teclado desde la terminal (usando input()), permitiendo al usuario ingresar un mensaje de hasta 50 caracteres, que también fue renderizado y enviado a la pantalla OLED.

1. Actualización dinámica de la pantalla: El sistema borra el contenido anterior y muestra el nuevo mensaje ingresado por el usuario en tiempo real, permitiendo una comunicación interactiva con el hardware.

**Por otro lado, nuestras condiciones de operación, fueron:**

* Voltaje de operación del I2C: 3.3 V, compatible entre la Raspberry Pi y la pantalla OLED.

* Dirección del dispositivo I2C: 0x3C (valor por defecto para pantallas OLED con chip SSD1306).

* Límites de entrada del usuario: Longitud máxima de 50 caracteres para asegurar visibilidad en la pantalla sin desbordamiento.

* Frecuencia de actualización: El contenido de la pantalla se actualiza cada vez que el usuario introduce un nuevo mensaje, sin necesidad de reiniciar el programa.


