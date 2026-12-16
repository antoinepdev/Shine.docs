# Fuente de alimentación ATX

## Cables y voltajes

| Color       | Voltaje | Nombre              | Función                                                                                                                                              |
| ----------- | ------- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🟣 Morado   | 5 V     | Standby (5VSB)      | Alimenta el circuito de control y PS_ON. Tiene voltaje siempre que la fuente está conectada a la corriente.                                          |
| 🟢 Verde    | 5 V     | PS_ON               | Actúa como interruptor de la salida principal (ver nota).                                                                                            |
| ⚪ Gris     | 5 V     | Power Good (PWR_OK) | Señal de estado hacia la placa: 5 V si los raíles son estables y con los valores correctos; 0 V ante fallo → la placa no arranca (ver nota y aviso). |
| 🟠 Naranja  | 3.3 V   | —                   | Alimenta el chipset y algunos módulos de RAM.                                                                                                        |
| 🔴 Rojo     | 5 V     | —                   | Alimenta discos duros y unidades CD/DVD.                                                                                                             |
| 🟡 Amarillo | 12 V    | —                   | Alimenta discos duros de 3.5 (la parte de los motores), ventiladores y procesador.                                                                   |
| ⚫ Negro    | 0 V     | Tierra (GND)        | Cierra el circuito y sirve como referencia de medición.                                                                                              |

### Nota sobre PS_ON

- **Activo en bajo:** la salida principal se activa cuando PS_ON cae (~0 V), no cuando está a 5 V.
- Con PS_ON a 5 V la fuente está apagada (solo hay 5 VSB en el morado).
- Al caer, el circuito de control avisa al transformador y genera los voltajes del resto de cables.
- Para medir/encender la fuente fuera del equipo: unir PS_ON (verde) a tierra (negro).

### Nota sobre Power Good

- **Solo es válida con la fuente encendida:** si mides gris con PS_ON a 5 V (fuente apagada), dará 0 V aunque la fuente esté sana.
- **Tiene retardo:** tras puentear PS_ON, PWR_OK sube pasados ~100–500 ms, cuando los voltajes ya están estables. No esperes 5 V en gris al instante.

> **Aviso:** no basta con comprobar PWR_OK para saber si una fuente está buena. En muchos diseños, PWR_OK se activa simplemente porque el raíl de +5 V ha alcanzado su nivel mínimo. Si el raíl de +12 V o el de +3.3 V están ausentes, caídos o fuera de rango, la fuente podría seguir dando PWR_OK en alto, y la placa base intentaría arrancar con voltajes incorrectos.

## Comprobar si esta defectuosa

1. **Medir el tomacorriente** con el multímetro para confirmar que hay voltaje.
2. **Comprobar el selector de voltaje** (el click rojo en la parte trasera de la fuente): debe coincidir con la red. Si se va a conectar a 110 V, el número **110** tiene que ser visible en el plástico (y si es 220, el 220). Hacerlo con la fuente desconectada.
3. **Medir la continuidad del cable de alimentación** de la fuente (sin corriente) para verificar que ningún hilo esté partido.
4. Conectar la fuente a la corriente y medir el morado (~5 V).
5. Puentear verde (PS_ON) a negro (tierra).
6. Medir naranja (3.3 V), rojo (5 V) y amarillo (12 V).
7. Por último, medir gris (~5 V tras el retardo). PWR_OK en alto **no** sustituye la medición de los raíles del paso 6.
8. Deshacer el puente.
9. Si todos los voltajes dan correctos entonces la fuente está buena.
