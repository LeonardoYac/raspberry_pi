# 🌡️ Raspberry Pi IoT Monitor – DHT11 + LCD I2C

Proyecto de **Internet de las Cosas (IoT)** utilizando una **Raspberry Pi**, un **sensor de temperatura y humedad DHT11** y una **pantalla LCD 16x2 con interfaz I2C**.

El sistema lee los datos del sensor y los muestra en tiempo real tanto en la **consola** como en la **pantalla LCD**.

---

# 📦 Hardware utilizado

- Raspberry Pi (Raspberry Pi OS)
- Sensor **DHT11**
- Pantalla **LCD 16x2 con módulo I2C**
- Cables jumper
- Resistencia **10kΩ** (para el pin DATA del DHT11)

---

# 🔌 Conexiones

## Sensor DHT11

| Pin DHT11 | Raspberry Pi |
| --------- | ------------ |
| VCC       | 3.3V         |
| DATA      | GPIO4        |
| GND       | GND          |

Se recomienda colocar una **resistencia de 10kΩ entre DATA y VCC**.

---

## LCD 16x2 con módulo I2C

| LCD | Raspberry Pi |
| --- | ------------ |
| VCC | 5V           |
| GND | GND          |
| SDA | GPIO2 (SDA)  |
| SCL | GPIO3 (SCL)  |

Dirección I2C utilizada:

```
0x27
```

---

# ⚙️ Configuración del sistema

Actualizar el sistema:

```bash
sudo apt update
sudo apt upgrade
```

Instalar dependencias básicas:

```bash
sudo apt install python3-pip
sudo apt install python3-libgpiod
```

---

# 📚 Librerías de Python

Debido a las restricciones de paquetes de Raspberry Pi OS, se instalaron con:

```bash
pip3 install adafruit-blinka --break-system-packages
pip3 install adafruit-circuitpython-dht --break-system-packages
pip3 install RPLCD --break-system-packages
```

---

# 📂 Estructura del proyecto

```
tarea_iot/
│
├── dht_test.py
├── tarea2.py
└── README.md
```

---

# ▶️ Ejecución del programa

Ejecutar el script principal:

```bash
python3 tarea2.py
```

Si existen problemas de permisos:

```bash
sudo python3 tarea2.py
```

---

# 📊 Salida esperada

### Consola

```
Temp: 28.5C  Hum: 55%
```

### LCD

```
Temp: 28C
Hum: 55%
```

Los valores se actualizan aproximadamente **cada 2-3 segundos**.

---

# 🔎 Verificación de dispositivos I2C

Para comprobar la dirección del LCD:

```bash
sudo i2cdetect -y 1
```

Las direcciones más comunes son:

```
0x27
0x3F
```

---

# ⚠️ Notas

- El sensor **DHT11 puede devolver lecturas erróneas ocasionalmente**.
- Es necesario esperar al menos **2 segundos entre lecturas**.
- El manejo de excepciones en el código evita que el programa se detenga por errores del sensor.

---

# 🧠 Tecnologías utilizadas

- Python 3
- Raspberry Pi OS
- GPIO
- I2C
- Adafruit Blinka
- Adafruit CircuitPython DHT
- RPLCD

---

# 👨‍💻 Autor

Proyecto realizado como práctica académica de **Internet de las Cosas (IoT)** utilizando Raspberry Pi. 
usac
