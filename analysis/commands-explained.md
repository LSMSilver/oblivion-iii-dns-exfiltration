`file exfiltrator`

### Qué hace?:

- Usa firmas binarias (magic numbers) para identificar qué tipo de archivo es.

### Qué dice normalmente?:

* Si es un ELF
* Si es 32 o 64 bits
* Si está stripped (sin símbolos)
* Si es estático o dinámico
* Para qué SO/arquitectura fue compilado

### Por qué importa?:

- Antes de ejecutar algo, querés saber qué tenés en las manos.
- En AppSec y malware analysis, esto es reconocimiento básico.

- Saber que es “ELF 64-bit, dynamically linked, stripped” ya te dice:

1. No vas a leer código fácilmente
2. `strings` va a servir poco
3. Probablemente necesites análisis dinámico

***

`strings exfiltrator`


### Qué hace?:

- Extrae cadenas ASCII/UTF-8 imprimibles del binario.

### Qué intenta encontrar?:

* URLs
* Mensajes
* Tokens
* Nombres de funciones
* Dominios
* Mensajes de error

#### Por qué se usa?:

- Es una forma rápida de ver si el binario “habla de más”.
- Muchas veces malware mal hecho deja strings evidentes.

### Qué sucedió?:

- No aparecieron strings útiles.

- Eso refuerza la idea de:

- Binario ofuscado,o lógica simple pero sin texto embebido

### Conclusión:

- El análisis estático no alcanza → pasás a dinámico.

***

`chmod +x exfiltrator`

### Qué hace?:

- Le da permiso de ejecución al archivo.

### Por qué es necesario?:

- Si descargaste el archivo o lo copiaste, puede venir sin permisos.
- Sin esto, ./exfiltrator falla con “Permission denied”.

***

`./exfiltrator`

### Qué hace?:

- Ejecuta el binario en el directorio actual.

### Qué observamos?:

* No imprime nada
* No devuelve errores
* Aparentemente “no hace nada”

### Por qué esto es sospechoso?:

- Un programa que:

* No muestra output
* No pide input
* Pero sigue corriendo o termina silenciosamente

→ probablemente haga algo en segundo plano (red, archivos, procesos).

### Esto es típico de:

* Backdoors
* Exfiltradores
* Malware “silencioso”

***

`strace -f -xx -e trace=sendto ./exfiltrator 2> dns.log`

## Este es el comando clave del desafío.


`strace`

### Qué hace?:

- Intercepta llamadas al sistema
- Te muestra lo que el programa le pide al kernel

`-f`

- Sigue procesos hijos (fork/clone)
- Importante si el binario spawnea otros procesos

`-xx`

- Muestra los buffers en hexadecimal
- Fundamental para ver datos crudos (bytes)

`-e trace=sendto`

- Filtra solo llamadas sendto()
- sendto() se usa para enviar datos por red (UDP, DNS)

`./exfiltrator`

- El programa a analizar

`2> dns.log`

- Redirige STDERR (donde strace escribe) a un archivo

### Qué se obtiene con esto?:

- Ves exactamente qué bytes el programa envía al kernel

- Sin necesidad de:

* Código fuente
* Desensamblar
* Depurar

** Esto es análisis dinámico puro. **

***

`grep sendto dns.log`

### Qué hace?:

- Filtra solo las líneas donde aparece sendto

### Por qué?:

- dns.log tiene ruido (syscalls varias)

_Queremos  solo los envíos de red_

### Qué revela?:

* Muchas llamadas `sendto()`
* Destino: `8.8.8.8` (DNS de Google)
* Payloads con secuencias `\xNN`

### Conclusión clave?:

- El programa exfiltra datos usando DNS
- Envía un byte por paquete
- Usa tráfico legítimo como camuflaje

***

`grep sendto dns.log | sed -n 's/.*"\\x00\\x\([0-9a-f][0-9a-f]\).*/\1/p' | xxd -r -p > mensaje.txt`

### Qué hace?:

Este comando reconstruye el mensaje.


`grep sendto dns.log`

- Solo líneas con envíos de red


`sed -n 's/.*"\\x00\\x\([0-9a-f][0-9a-f]\).*/\1/p'`

- Busca dentro del payload algo como:

* `\x00\xNN`
* Captura solo NN
* Ignora todo lo demás
* -n + p imprime solo si hay match

- Resultado intermedio (una lista de bytes hex):

47

72

65

65

74

…

`xxd -r -p`

* Convierte hexadecimal → ASCII
* -r = reverse
* -p = plain hex

` > mensaje.txt`

- Guarda todo lo que obtiene el comando en el archivo mensaje.txt


### Resultado final:

- Texto legible
- El mensaje exfiltrado completo


## Conclusión general

Este conjunto de comandos permite analizar el comportamiento real de un binario
sin acceso al código fuente, demostrando cómo herramientas básicas de Linux
permiten detectar exfiltración de datos a bajo nivel.
