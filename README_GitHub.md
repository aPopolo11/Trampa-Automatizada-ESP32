# Trampa automatizada con ESP32, HW-201 y L293D

## Descripción
Prototipo que utiliza un sensor infrarrojo HW-201 para detectar un objeto. El ESP32 procesa la salida digital y controla dos motorreductores de corriente directa mediante un puente H L293D.

## Hardware
- ESP32 WROOM-32 / placa de desarrollo ESP32
- Sensor infrarrojo HW-201
- Circuito integrado L293D
- 2 motorreductores TT
- Portapilas con 4 pilas AA (aprox. 6 V)
- Protoboard y cables jumper

## Asignación de pines
| Función | ESP32 | L293D |
|---|---:|---:|
| Sensor OUT | GPIO 34 | — |
| Habilitación motor 1 | GPIO 14 | Pin 1 (EN1) |
| Dirección motor 1 | GPIO 13 | Pin 2 (IN1) |
| Dirección motor 1 | GPIO 18 | Pin 7 (IN2) |
| Habilitación motor 2 | GPIO 27 | Pin 9 (EN2) |
| Dirección motor 2 | GPIO 26 | Pin 10 (IN3) |
| Dirección motor 2 | GPIO 25 | Pin 15 (IN4) |

## Alimentación
- L293D pin 8 (VCC2): positivo de la batería de 6 V.
- L293D pin 16 (VCC1): alimentación lógica de 5 V.
- L293D pines 4, 5, 12 y 13: GND.
- HW-201: VCC a 3.3 V, GND común y OUT a GPIO 34.
- Unir el negativo de la batería, GND del ESP32, GND del sensor y GND del L293D.
- No conectar los 6 V de las pilas al pin 16 ni a un GPIO.

## Código
El archivo `src/main.cpp` contiene un control básico: los motores giran mientras el HW-201 indique detección. El ejemplo asume que la salida del módulo es LOW al detectar; comprobarlo con el monitor serial y cambiar `ESTADO_DETECTADO` a `HIGH` si el módulo trabaja al contrario.

## Compilación con PlatformIO
1. Crear un proyecto PlatformIO para la placa ESP32 correspondiente.
2. Colocar este archivo en `src/main.cpp`.
3. Seleccionar el entorno ESP32 adecuado en `platformio.ini`.
4. Compilar y cargar el programa.
5. Abrir el monitor serial a 115200 baudios.

## Estado de las pruebas
- Los dos motores giraron con el programa de prueba directa una vez corregida la alimentación y el cableado del L293D.
- El HW-201 detectó un dedo en las pruebas realizadas.
- La detección de un objeto oscuro/forrado con plástico negro no fue consistente; requiere calibración del potenciómetro, distancia y orientación.
- Una versión PWM que utilizaba GPIO 33 para IN2 no hizo girar los motores. La configuración verificada en la prueba de motores utiliza GPIO 18 para IN2; el cableado y el código deben coincidir.

## Limitaciones
La detección depende de la reflexión infrarroja, del material, la distancia y el ángulo del objeto. El prototipo no incorpora todavía una estructura mecánica de seguridad ni confirma una detección fiable de todos los objetos.
