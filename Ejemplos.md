# General board control

See `pyb.`
```
import pyb

pyb.repl_uart(pyb.UART(3, 9600, timeout_char=1000))  # Duplicar REPL en UART(3)
pyb.wfi()  # Pausar la CPU, esperando la interrupción
pyb.stop()  # Detener la CPU, esperando una interrupción externa

### Retardo y temporización

Utiliza el módulo `time`:
import utime

utime.sleep(1)  # Detener por 1 segundo
utime.sleep_ms(500)  # Detener por 500 milisegundos
utime.sleep_us(10)  # Detener por 10 microsegundos
start = utime.ticks_ms()  # Obtener el valor del contador de milisegundos
delta = utime.ticks_diff(utime.ticks_ms(), start)  # Calcular la diferencia horaria

### LEDs
Ver `pyb.LED`:
from pyb import LED

led = LED(1)  # LED roja
led.toggle()
led.on()
led.off()

### Distribución de pines para LEDs:
LED(1) -> Segmento LED RGB rojo
LED(2) -> Segmento LED RGB verde
LED(3) -> Segmento LED RGB azul
LED(4) -> LEDs infrarrojos (IR)

### Pines y GPIO
Ver `pyb.Pin`:
from pyb import Pin

p_out = Pin('P7', Pin.OUT_PP)
p_out.high()
p_out.low()

p_in = Pin('P8', Pin.IN, Pin.PULL_UP)
p_in.value()  # Obtener el valor, 0 o 1

### Distribución de pines para GPIO:
Pin(‘P0’) -> P0 (PB15)
Pin(‘P1’) -> P1 (PB14)
Pin(‘P2’) -> P2 (PB13)
Pin(‘P3’) -> P3 (PB12)
Pin(‘P4’) -> P4 (PB10)
Pin(‘P5’) -> P5 (PB11)
Pin(‘P6’) -> P6 (PA5)
Pin(‘P7’) -> P7 (PD12)
Pin(‘P8’) -> P8 (PD13)
Pin(‘P9’) -> P9 (PD14) (Solo para OpenMV Cam M7/H7)

Todos los pines son tolerantes a 5V con una salida de 3.3V (P6 no es tolerante a 5V en modo ADC o DAC).
Todos los pines pueden hundir o fuente de hasta 25 mA (hasta 120 mA en total entre todos los pines).

### Control de servos
Ver `pyb.Servo`:
from pyb import Servo

s1 = Servo(1)  # Servo en la posición 1 (P7)
s1.angle(45)  # Mover a 45 grados
s1.angle(-60, 1500)  # Mover a -60 grados en 1500 ms
s1.speed(50)  # Para servos de rotación continua

### Distribución de pines para servos:
Servo(1) -> P7 (PD12)
Servo(2) -> P8 (PD13)
Servo(3) -> P9 (PD14) (Solo para OpenMV Cam M7/H7 - No OpenMV Cam H7 Plus)

### Interrupciones externas
Ver `pyb.ExtInt`:
from pyb import Pin, ExtInt

callback = lambda e: print("intr")
ext = ExtInt(Pin('P7'), ExtInt.IRQ_RISING, Pin.PULL_NONE, callback)

### Distribución de pines para GPIO:
Pin(‘P0’) -> P0 (PB15)
Pin(‘P1’) -> P1 (PB14)
Pin(‘P2’) -> P2 (PB13)
Pin(‘P3’) -> P3 (PB12)
Pin(‘P4’) -> P4 (PB10)
Pin(‘P5’) -> P5 (PB11)
Pin(‘P6’) -> P6 (PA5)
Pin(‘P7’) -> P7 (PD12)
Pin(‘P8’) -> P8 (PD13)
Pin(‘P9’) -> P9 (PD14) (Solo para OpenMV Cam M7/H7)

### Temporizadores
Ver `pyb.Timer`:
from pyb import Timer

tim = Timer(2, freq=1000)
tim.counter()  # Obtener el valor del contador
tim.freq(0.5)  # 0.5 Hz
tim.callback(lambda t: pyb.LED(1).toggle())

# Para OpenMV Cam M4: TIM2, TIM3 y TIM4
# Para OpenMV Cam F7: TIM2, TIM3, TIM4 y TIM7 a través de TIM14
# Para OpenMV Cam H7: TIM2, TIM3, TIM4, TIM7, TIM8 y TIM12 a través de TIM17

### Distribución de pines para temporizadores:
Timer 1 Canal 3 Negativo -> P0 (PB15)
Timer 1 Canal 2 Negativo -> P1 (PB14)
Timer 1 Canal 1 Negativo -> P2 (PB13)
Timer 2 Canal 3 Positivo -> P4 (PB10)
Timer 2 Canal 4 Positivo -> P5 (PB11)
Timer 2 Canal 1 Positivo -> P6 (PA5)
Timer 4 Canal 1 Negativo -> P7 (PD12)
Timer 4 Canal 2 Negativo -> P8 (PD13)
Timer 4 Canal 3 Positivo -> P9 (PD14) (Solo para OpenMV Cam M7/H7 - No OpenMV Cam H7 Plus)

### PWM
Ver `pyb.Pin` y `pyb.Timer`:
from pyb import Pin, Timer

p = Pin('P4')  # P4 tiene TIM2, CH3
tim = Timer(2, freq=1000)
ch = tim.channel(3, Timer.PWM, pin=p)
ch.pulse_width_percent(50)

# Para OpenMV Cam M4: TIM2, TIM3 y TIM4
# Para OpenMV Cam F7: TIM2, TIM3, TIM4 y TIM7 a través de TIM14
# Para OpenMV Cam H7: TIM2, TIM3, TIM4, TIM7, TIM8 y TIM12 a través de TIM17

### Distribución de pines para temporizadores:
Timer 1 Canal 3 Negativo -> P0 (PB15)
Timer 1 Canal 2 Negativo -> P1 (PB14)
Timer 1 Canal 1 Negativo -> P2 (PB13)
Timer 2 Canal 3 Positivo -> P4 (PB10)
Timer 2 Canal 4 Positivo -> P5 (PB11)
Timer 2 Canal 1 Positivo -> P6 (PA5)
Timer 4 Canal 1 Negativo -> P7 (PD12)
Timer 4 Canal 2 Negativo -> P8 (PD13)
Timer 4 Canal 3 Positivo -> P9 (PD14) (Solo para OpenMV Cam M7/H7 - No OpenMV Cam H7 Plus)

### ADC
Ver `pyb.Pin` y `pyb.ADC`:
from pyb import Pin, ADC

adc = ADC(Pin('P6'))
adc.read()  # Leer el valor, 0-4095

### Distribución de pines para ADC:
ADC(Pin(‘P6’)) -> P6 (PA5)
P6 es tolerante a 3.3V en modo ADC - NO 5V TOLERANTE!

### DAC
Ver `pyb.Pin` y `pyb.DAC`:
from pyb import Pin, DAC

dac = DAC('P6')
dac.write(120)  # Salida entre 0 y 255

### Distribución de pines para DAC:
DAC(Pin(‘P6’)) -> P6 (PA5)
P6 es tolerante a 3.3V en modo DAC - NO 5V TOLERANTE!

### UART (bus serial)
Ver `pyb.UART`:
from pyb import UART

uart = UART(3, 9600, timeout_char=1000)
uart.write('hello')
uart.read(5)  # Leer hasta 5 bytes

### Distribución de pines para UART:
UART 3 RX -> P5 (PB11)
UART 3 TX -> P4 (PB10)
UART 1 RX -> P0 (PB15) (Solo para OpenMV Cam M7/H7)
UART 1 TX -> P1 (PB14) (Solo para OpenMV Cam M7/H7)

### SPI bus
Ver `pyb.SPI`:
from pyb import SPI

spi = SPI(2, SPI.MASTER, baudrate=1000000, polarity=1, phase=0)
spi.send('hello')
spi.recv(5)  # Recibir 5 bytes en el bus
spi.send_recv('hello')  # Enviar y recibir 5 bytes

### Distribución de pines para SPI:
SPI 2 MOSI (Master-Out-Slave-In) -> P0 (PB15)
SPI 2 MISO (Master-In-Slave-Out) -> P1 (PB14)
SPI 2 SCLK (Serial Clock) -> P2 (PB13)
SPI 2 SS (Serial Select) -> P3 (PB12)

### I2C bus
Ver `pyb.I2C`:
from pyb import I2C

i2c = I2C(2, I2C.MASTER, baudrate=100000)
i2c.scan()  # Devuelve una lista de direcciones de esclavos
i2c.send('hello', 0x42)  # Enviar 5 bytes al esclavo con dirección 0x42
i2c.recv(5, 0x42)  # Recibir 5 bytes del esclavo
i2c.mem_read(2, 0x42, 0x10)  # Leer 2 bytes del esclavo 0x42, memoria del esclavo 0x10
i2c.mem_write('xy', 0x42, 0x10)  # Escribir 2 bytes al esclavo 0x42, memoria del esclavo 0x10
### Distribución de pines para I2C:
I2C 2 SCL (Serial Clock) -> P4 (PB10)
I2C 2 SDA (Serial Data) -> P5 (PB11)
I2C 4 SCL (Serial Clock) -> P7 (PD13) (Solo para OpenMV Cam M7/H7)
I2C 4 SDA (Serial Data) -> P8 (PD12) (Solo para OpenMV Cam M7/H7)
