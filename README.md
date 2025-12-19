
# OBLIVION III – DNS Data Exfiltration

## Introducción

- En este desafío se analiza un ejecutable sospechoso que aparenta exfiltrar información sin utilizar protocolos web tradicionales.
- El objetivo es identificar qué datos se envían y mediante qué mecanismo.

---

## Análisis inicial

- El archivo entregado es un binario ELF de 64 bits, stripped, para GNU/Linux.

```
file exfiltrator
strings exfiltrator

```

Debido a la ausencia de símbolos y strings relevantes, se opta por un análisis dinámico.


## Ejecución del binario - Comportamiento observado

- Se otorgan permisos de ejecución y se ejecuta el binario:

``` 
chmod +x exfiltrator
./exfiltrator

```
Al ejecutar el binario, se observa que el programa envía información de manera repetitiva,
indicando explícitamente que se exfiltra un byte por operación.

_Esto sugiere un mecanismo de exfiltración lenta y controlada._


## Análisis dinámico con strace

Para observar el comportamiento real del binario, se utiliza `strace` para interceptar llamadas al sistema,
enfocándose en las llamadas al sistema relacionadas con red, particularmente `sendto()`. 


 ``` 
strace -f -xx -e trace=sendto ./exfiltrator 2> dns.log 

```
El uso de `strace` permite interceptar directamente los datos enviados al kernel,
sin necesidad de inspeccionar el código interno del binario.


## Exfiltración por DNS

El análisis del log revela múltiples llamadas `sendto()` enviadas al servidor DNS 8.8.8.8,
utilizando consultas aparentes a `amazon.com` como dominio legítimo para camuflar la exfiltración.

Cada paquete DNS contiene un único byte útil del mensaje exfiltrado.


## Reconstrucción del mensaje

El byte útil (exfiltrado) se encuentra siempre en la secuencia `\x00\xNN` dentro del payload.
Se extrae dicho byte y se convierte de hexadecimal a ASCII.


``` 
grep sendto dns.log \
| sed -n 's/.*"\\x00\\x\([0-9a-f][0-9a-f]\).*/\1/p' \
| xxd -r -p > mensaje.txt

```

## Resultado

Mensaje reconstruido:

Greetings! The token for this game is KGFDIDQSQT


## Impacto en Application Security


Este desafío demuestra cómo una aplicación puede exfiltrar información utilizando
canales no convencionales como DNS, evadiendo controles centrados en tráfico HTTP.

Desde una perspectiva de Application Security, resalta la importancia del monitoreo
de comportamiento en tiempo de ejecución, análisis de llamadas al sistema y logging
de tráfico DNS para detectar actividades maliciosas.



