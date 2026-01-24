# Ejercicios Java difíciles: lógica sin ciclos

Usa todo lo visto: tipos de datos, casting, operadores aritméticos, relacionales y lógicos, `String`, `if / if-else / if-else if` y `switch`. No uses estructuras repetitivas.[page:1]

---

## Ejercicio 1: Ordenar tres números (solo condiciones)

**Enunciado**  
Escribe un programa que pida tres números enteros distintos y muestre el mayor, el del medio y el menor, usando solo `if-else if-else` y operadores lógicos. No puedes usar ciclos ni arreglos.

**Entrada (ejemplo)**  
- `a = 5`  
- `b = 2`  
- `c = 9`

**Salida esperada**  
`Mayor: 9, Medio: 5, Menor: 2`

---

## Ejercicio 2: Tipo de triángulo

**Enunciado**  
Escribe un programa que pida tres lados de un triángulo (double) y determine si:  
- Forman un triángulo válido (cada lado menor que la suma de los otros dos)  
- Y, si es válido, si es: equilátero, isósceles o escaleno.  
Usa combinaciones de `&&` y `||` para las comparaciones.

**Entrada (ejemplo)**  
- Lado1: `3`  
- Lado2: `3`  
- Lado3: `3`

**Salida esperada**  
`Triángulo válido: equilátero.`

*(Si los lados fueran 1, 2, 10 la salida sería: `No forman un triángulo válido.`)*

---

## Ejercicio 3: Validador de fecha simple

**Enunciado**  
Escribe un programa que pida día, mes y año (enteros) y determine si la fecha es válida considerando:  
- Mes entre 1 y 12.  
- Día entre 1 y 31.  
- Para meses 4, 6, 9 y 11 el día máximo es 30.  
- Para febrero (2) el día máximo es 28 (ignora años bisiestos para simplificar).  
Usa `if-else if` y operadores lógicos anidados.

**Entrada (ejemplo)**  
- Día: `31`  
- Mes: `4`  
- Año: `2024`

**Salida esperada**  
`Fecha inválida.`

*(Porque abril solo tiene 30 días.)*

---

## Ejercicio 4: Calculadora de tarifa de luz

**Enunciado**  
Una compañía de luz cobra según el consumo en kWh con las siguientes reglas:  
- Menos de 100 kWh: tarifa baja.  
- De 100 a 299 kWh: tarifa media.  
- De 300 a 499 kWh: tarifa alta.  
- 500 kWh o más: tarifa muy alta.  
Pide el consumo (entero) y muestra el tipo de tarifa. Luego, según la tarifa, calcula el monto aproximado usando estos costos:  
- Baja: 2.0 por kWh  
- Media: 2.5 por kWh  
- Alta: 3.0 por kWh  
- Muy alta: 3.5 por kWh  
Usa `if-else if` y operadores lógicos, más operadores aritméticos.

**Entrada (ejemplo)**  
- Consumo: `120`

**Salida esperada (ejemplo)**  
- `Tarifa: media`  
- `Monto a pagar: 300.0`

---

## Ejercicio 5: Clasificación de punto en el plano

**Enunciado**  
Escribe un programa que pida las coordenadas `x` y `y` (double) de un punto y determine:  
- Si está en el origen (0,0).  
- Si está sobre el eje X (y = 0, pero x != 0).  
- Si está sobre el eje Y (x = 0, pero y != 0).  
- Si está en el primer, segundo, tercer o cuarto cuadrante.  
Usa operadores relacionales y lógicos para todas las condiciones.

**Entrada (ejemplo)**  
- x: `-3`  
- y: `4`

**Salida esperada**  
`El punto está en el segundo cuadrante.`

---

## Ejercicio 6: Conversor de calificación numérica a letra con validación compleja

**Enunciado**  
Convierte una calificación numérica (0 a 100) a calificación en letra con la siguiente tabla:  
- 90–100: A  
- 80–89: B  
- 70–79: C  
- 60–69: D  
- 0–59: F  
Además:  
- Si la calificación está fuera de 0 a 100, muestra: `Calificación inválida.`  
- Si es menor de 70 pero mayor o igual a 60, agrega un mensaje extra: `Tienes derecho a extraordinario.`  
Usa `if-else if`, operadores lógicos y concatenación de `String`.

**Entrada (ejemplo)**  
`65`

**Salida esperada**  
`Calificación: D. Tienes derecho a extraordinario.`

---

## Ejercicio 7: Validador de contraseña fuerte

**Enunciado**  
Pide una contraseña (`String`) y evalúa si es “fuerte” con reglas simplificadas:  
- Longitud mínima: 8 caracteres.  
- Debe contener al menos una letra mayúscula.  
- Debe contener al menos una letra minúscula.  
- Debe contener al menos un dígito.  
No puedes usar ciclos, así que asume que el usuario solo usará contraseñas de máximo 4 caracteres distintos repetidos varias veces y haz comprobaciones manuales sobre los primeros caracteres con `charAt` y operadores lógicos (la idea es forzarte a pensar la lógica sin for).  
Si cumple las reglas (según tu lógica limitada), muestra: `Contraseña fuerte (según las reglas simplificadas).`  
Si no, muestra: `Contraseña débil.`

**Entrada (ejemplo)**  
`Abcde123`

**Salida esperada (con tu lógica simplificada)**  
`Contraseña fuerte (según las reglas simplificadas).`

---

## Ejercicio 8: Simulador de atención médica

**Enunciado**  
En una clínica se decide la prioridad de atención de un paciente según estos datos:  
- Edad (entero).  
- ¿Es emergencia? (`true` o `false`, puedes leer `"si"`/`"no"`).  
- ¿Tiene enfermedad crónica? (`true` o `false`).  

Reglas:  
- Si es emergencia, siempre es “Prioridad máxima”.  
- Si no es emergencia pero la edad es mayor o igual a 65 **o** tiene enfermedad crónica, es “Prioridad alta”.  
- En otro caso, “Prioridad normal”.  

Usa `if-else` y operadores lógicos `||` y `&&`.

**Entrada (ejemplo)**  
- Edad: `70`  
- Emergencia: `no`  
- Enfermedad crónica: `si`

**Salida esperada**  
`Prioridad alta.`

---

## Ejercicio 9: Cálculo de pago con múltiples descuentos

**Enunciado**  
Una tienda ofrece los siguientes descuentos en la compra de un producto:  
- Si el precio base es mayor o igual a 1000, aplica 10% de descuento.  
- Si el cliente tiene membresía (`true`/`false`), aplica 5% adicional.  
- Si es día especial (por ejemplo `"LUNES"` o `"VIERNES"`), aplica 3% adicional.  

Las condiciones se pueden combinar (el descuento total es la suma de los porcentajes).  
Pide: precio base (double), si tiene membresía (`"si"`/`"no"`), y el día de la semana (`String` en mayúsculas).  
Calcula y muestra el **porcentaje total de descuento** y el **precio final a pagar**.

**Entrada (ejemplo)**  
- Precio base: `1500`  
- Membresía: `si`  
- Día: `LUNES`

**Salida esperada**  
- `Descuento total: 18%`  
- `Precio final: 1230.0`

---

## Ejercicio 10: Elegible para crédito bancario

**Enunciado**  
Un banco decide si una persona es elegible para un crédito según estas reglas complejas:  
Pide:  
- Edad (entero)  
- Ingreso mensual (double)  
- Historial crediticio bueno (`true`/`false`)  
- ¿Tiene otras deudas grandes? (`true`/`false`)  

Es elegible si:  
1. La edad está entre 18 y 65 inclusive.  
2. El ingreso mensual es mayor o igual a 15,000.  
3. Tiene historial crediticio bueno.  
4. Y **no** tiene otras deudas grandes.  

Extra: si no cumple pero se queda **cerca** (por ejemplo ingreso entre 12,000 y 14,999 y sin deudas grandes, con historial bueno y edad válida), muestra: `Puedes aplicar a revisión manual.`  
En cualquier otro caso, muestra: `Crédito rechazado.`  

Usa combinaciones de `&&`, `||` y `!` en una o varias estructuras `if-else`.

**Entrada (ejemplo)**  
- Edad: `30`  
- Ingreso: `14000`  
- Historial bueno: `si`  
- Otras deudas grandes: `no`

**Salida esperada**  
`Puedes aplicar a revisión manual.`
