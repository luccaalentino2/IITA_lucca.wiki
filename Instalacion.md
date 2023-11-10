## Instalación del software
Antes de poder comenzar a usar su OpenMV Cam, deberá descargar e instalar [OpenMV IDE](https://openmv.io/pages/download/) .

### 1. Windows
OpenMV IDE viene dentro de un instalador que instalará automáticamente el IDE junto con los controladores para OpenMV Cam y MicroPython pyboard. Simplemente siga las indicaciones del instalador predeterminado.

   Para iniciar OpenMV IDE después, simplemente haga clic en su acceso directo en el menú Inicio.

### 1. Mac
OpenMV IDE viene en un .dmgarchivo. Simplemente abra el .dmgarchivo y luego arrastre OpenMV IDE .appal acceso directo de la carpeta Aplicaciones para instalar OpenMV IDE.

Además de instalar OpenMV IDE, también querrás instalar la compatibilidad con la actualización del firmware del dispositivo (DFU) para que puedas recuperar tu OpenMV Cam si encuentras un problema con nuestro cargador de arranque.

Primero necesitarás instalar un administrador de paquetes. Ya sea [MacPorts](https://www.macports.org/install.php) o [HomeBrew](http://brew.sh/) . Si no tiene una preferencia, elija HomeBrew.

Para MacPorts necesitarás ejecutar los siguientes comandos:

`sudo port install libusb py-pip`
`sudo pip install pyusb`

Para HomeBrew necesitarás ejecutar los siguientes comandos:

`sudo brew install libusb python`

`sudo pip install pyusb`

En general, debes instalar `libusb` `pythony` `pyusb`.

Para iniciar OpenMV IDE simplemente haga clic en su `.app` archivo en su carpeta de Aplicaciones.

### 1. Escritorio Linux
OpenMV IDE viene dentro de un `.run` archivo de instalación. Solo haz:

`chmod +x openmv-ide-linux-*.run`
`./openmv-ide-linux-*.run`
Y luego siga las indicaciones del instalador para instalar OpenMV IDE en Linux. Luego, consulte el `README.txt` archivo y el `setup.sh` archivo en el directorio de salida del instalador para instalar la compatibilidad con la actualización del firmware del dispositivo (DFU) para que pueda recuperar su OpenMV Cam si encuentra un problema con nuestro cargador de arranque.

Finalmente, para iniciar OpenMV IDE simplemente haga clic en el `bin/openmvide` archivo. Si OpenMV IDE no se inicia, es posible que primero deba agregar permisos de ejecución. Hacer:

`chmod +x openmvide`
`./openmvide`
Si esto no funciona, utilice el `openmvide.sh` script en su lugar. Hacer:

`chmod +x openmvide.sh`
`./openmvide.sh`
En general, necesitarás ejecutar OpenMV IDE usando el `openmvide.sh` script si has instalado Qt en Linux. El `openmvide.sh` script soluciona problemas de ruta del vinculador antes de iniciar OpenMV IDE para garantizar que se ejecute en cualquier sistema.

2.4. Linux-RaspberryPi
OpenMV IDE viene dentro de un `.tar.gz` archivo de instalación. Simplemente extrae el contenido donde quieras `(me gusta ~/openmvide)`. Luego, consulte el `README.txt` archivo y el `setup.sh` archivo en el directorio de salida para instalar la compatibilidad con la actualización del firmware del dispositivo (DFU) para que pueda recuperar su OpenMV Cam si encuentra un problema con nuestro cargador de arranque.

Finalmente, para iniciar OpenMV IDE simplemente haga clic en el bi`n/openmvi` dearchivo. Si OpenMV IDE no se inicia, es posible que primero deba agregar permisos de ejecución. Hacer:

`chmod +x openmvide`
`./openmvide`
Si esto no funciona, utilice el openmvide.shscript en su lugar. Hacer:

`chmod +x openmvide.sh`
`./openmvide.sh`
En general, necesitarás ejecutar OpenMV IDE usando el openmvide.shscript si has instalado Qt en Linux. El `openmvide.sh` script soluciona problemas de ruta del vinculador antes de iniciar OpenMV IDE para garantizar que se ejecute en cualquier sistema.

### Instalacion de firmware 

Después de conectar tu OpenMV Cam, verifica si el firmware está actualizado haciendo clic en la etiqueta en la esquina inferior derecha del OpenMV IDE. Si no está actualizado, el IDE lo actualizará automáticamente. Si hay problemas, intenta actualizar usando DFU. Después de la actualización, ejecuta el script `hello_world.py` script haciendo clic en el botón verde de ejecución en OpenMV IDE. Este script convierte tu OpenMV Cam en una cámara web que muestra en tiempo real lo que ve.
