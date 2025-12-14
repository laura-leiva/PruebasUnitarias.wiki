# Proyecto: Calculadora de Tarifas de Estacionamiento  

## Descripción
Desarrollar un sistema que gestione el **cobro de un estacionamiento** para distintos tipos de vehículos.

El sistema debe:
- Registrar la **entrada** de vehículos al estacionamiento.  
- Registrar la **salida** y calcular el monto a pagar según reglas de negocio.  
- Manejar distintos **tipos de vehículo** con tarifas diferentes.  
- Calcular el cobro por **bloques de tiempo** (tramos de 30 minutos).  
- Entregar algunas consultas básicas (tickets abiertos, tickets cerrados, total recaudado del día).

---

## 2. Requisitos (funcionales)

### Gestión de Tickets de Estacionamiento

| Operación           | Detalles                                                                                  |
|---------------------|-------------------------------------------------------------------------------------------|
| Registrar entrada   | Crea un ticket de estacionamiento con: `idTicket`, `patente`, `tipoVehiculo` (AUTO, MOTO, CAMIONETA), `fechaHoraEntrada`, `estado` (ABIERTO). |
| Registrar salida    | Completa un ticket **abierto** agregando: `fechaHoraSalida`, `montoCobrado`, cambio de `estado` a "Cerrado" |
| Listar tickets abiertos | Muestra todos los tickets cuyo estado es "Abierto"                                 |
| Listar tickets cerrados | Muestra el histórico de tickets con estado "Cerrado".                                  |
| Restricciones       | No se puede registrar salida de un ticket inexistente o ya cerrado.                      |

---

### Cálculo de tarifas
Cuando se registra la "salida" de un vehículo, el sistema debe calcular el valor a pagar según estas reglas:

1. **Duración del estacionamiento**
   - Se calcula la duración en minutos entre `fechaHoraEntrada` y `fechaHoraSalida`.
   - Si la duración es menor o igual a 0 minutos, la operación debe considerarse inválida (no se cobrar).

2. **Bloques de tiempo**
   - El cobro se hace por **bloques de 30 minutos**, redondeando **hacia arriba**.  

3. **Tarifa por tipo de vehículo (por bloque de 30 minutos)**

| Tipo de vehículo | Tarifa por bloque (ejemplo) |
|------------------|-----------------------------|
| AUTO             | $800                        |
| MOTO             | $500                        |
| CAMIONETA        | $1.000                      |

4. **Tope diario**

   - El monto total a pagar por un ticket **no puede exceder** un máximo diario.   
   - Tope diario: $15.000  
   - Si el cálculo por bloques supera este monto, se cobra $15.000.

5. **Descuento fin de semana**

   - Si la **fecha de entrada** del ticket corresponde a **sábado o domingo**, se aplica un "10 % de descuento" al valor final.
   - El descuento debe redondearse hacia abajo al entero más cercano.

### Consultas y reportes simples

| Operación                    | Detalles                                                                                                              |
|------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Mostrar detalle de un ticket | Consultar por `idTicket` y mostrar patente, tipo, tiempo estacionado, monto cobrado (si está cerrado) o indicar que aún está abierto. |
| Mostrar total recaudado del día | Entregar la suma de `montoCobrado` de todos los tickets cerrados cuya fecha (entrada o salida, a definir en tu diseño) corresponde al **día actual**. |
| Validaciones básicas         | Manejar el caso en que no existan tickets para la consulta.                                                          |

---

## Requisitos técnicos

| Ítem        | Detalle                                                                                   |
|-------------|-------------------------------------------------------------------------------------------|
| Tipo de app | Por consola (CLI)                                                                         |
| Lenguaje    | Java 21+                                                                                  |
| Build       | Maven                                                                                     |
| Pruebas     | JUnit 5 + assertions estándar                                                             |
| Persistencia| En memoria                                                                                |
| Cobertura   | JaCoCo                                                                                    |


---

## Menú principal

1. Registrar entrada de vehículo  
2. Registrar salida de vehículo (calcular cobro)  
3. Listar tickets abiertos  
4. Listar tickets cerrados  
5. Mostrar detalle de un ticket  
6. Mostrar total recaudado del día  
7. Salir  

---

## 6. Dudas y preguntas

Cualquier duda o descubrimiento, publícalo en el **foro de la semana**, para que las respuestas queden visibles para todo el curso.
