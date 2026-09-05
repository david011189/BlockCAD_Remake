# Prototipo digital · Riego eficiente para huerto familiar andino

Grupo 8 · Arquitectura del Computador (ITEC1302A) · Chincheros, Apurímac.

Cinco artboards de Claude Design (`.dc.html`) que forman un solo lienzo. Cada
uno cubre una semana del curso sobre el mismo sistema de riego.

| Archivo | Contenido |
| --- | --- |
| `Main.dc.html` | Escena 3D de la parcela con el chasis del controlador abierto: CPU, registros y los tres buses. |
| `Ciclo.dc.html` | Semana 1 · máquina de von Neumann. Ejecuta el programa de riego micro-operación por micro-operación. |
| `Datos.dc.html` | Semana 2 · la lectura en decimal, binario y hexadecimal; signo-magnitud, complemento a 1 y a 2; ASCII. |
| `ALU.dc.html` | Semana 3 · resta con préstamo, la misma resta como suma en C2, sumador completo, desbordamiento y la AND de la alerta. |
| `Memoria.dc.html` | Semana 4 · jerarquía de memorias, tipos de memoria semiconductora, localidad, y sondeo frente a interrupciones. |
| `canvas.json` | Posición de los artboards en el lienzo. |

## Modelo numérico

Los cinco artboards comparten los mismos parámetros y reproducen los cuatro
escenarios documentados en la evidencia de Semana 4:

```
umbral mínimo   40 %      umbral crítico  25 %      umbral temp.  28 °C
caudal          35 décimas de litro/min             tope de turno 12 min

minutos = 4 + (deficit >> 1), topado a 12
litros  = (minutos * 35) / 10        (división entera)
```

| Humedad / temperatura | Estado | Minutos | Litros |
| --- | --- | --- | --- |
| 45 % / 22 °C | NO REGAR | 0 | 0 |
| 38 % / 24 °C | REGAR | 5 | 17 |
| 34 % / 27 °C | REGAR | 7 | 24 |
| 22 % / 30 °C | REGAR URGENTE + IRQ | 12 | 42 |

## Cómo se abre

Los artboards se ensamblan en un lienzo publicado. Para reconstruirlo hace
falta el `support.js` del entorno de Claude Design, que no se versiona aquí.
