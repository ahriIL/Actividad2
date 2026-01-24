# Ejercicios Java: comparación y operadores lógicos

Todos los ejercicios deben resolverse usando **estructuras de selección** (`if`, `if-else`, `if-else if`, `switch`) y **operadores lógicos** (`&&`, `||`, `!`, relacionales). No uses estructuras repetitivas todavía.

---

## Ejercicio 1: Número positivo o negativo

**Enunciado**  
Escribe un programa que pida un número entero y muestre si es positivo, negativo o cero usando `if-else if-else`.

**Entrada (ejemplo)**  
`-3`

**Salida esperada**  
`El número es negativo.`

---

## Ejercicio 2: Par y dentro de rango

**Enunciado**  
Escribe un programa que pida un número entero y verifique **dos condiciones**:  
- Que sea par.  
- Que esté entre 1 y 100 (inclusive).  
Si se cumplen ambas, muestra: `El número es par y está entre 1 y 100.`  
En otro caso, muestra: `El número NO cumple las condiciones.`  
Usa operadores lógicos (`&&`).

**Entrada (ejemplo)**  
`24`

**Salida esperada**  
`El número es par y está entre 1 y 100.`

---

## Ejercicio 3: Edad válida y mayor de edad

**Enunciado**  
Escribe un programa que pida una edad entera y verifique:  
1. Que la edad esté en el rango 0 a 120.  
2. Que sea mayor o igual a 18.  
Si la edad es inválida (fuera de 0 a 120) muestra: `Edad inválida.`  
Si es válida y mayor o igual a 18, muestra: `Edad válida y eres mayor de edad.`  
Si es válida y menor a 18, muestra: `Edad válida y eres menor de edad.`

**Entrada (ejemplo)**  
`20`

**Salida esperada**  
`Edad válida y eres mayor de edad.`

---

## Ejercicio 4: Acceso a sala por edad y credencial

**Enunciado**  
Una sala de cine solo permite acceso si:  
- La edad es mayor o igual a 15 **y**  
- La persona tiene credencial de estudiante (`true` / `false`).  
Pide la edad y luego pide si tiene credencial (puedes leer `"si"` o `"no"` y convertir a un `boolean`).  
Usa `&&` para decidir si puede pasar.

**Entrada (ejemplo)**  
- Edad: `16`  
- Tiene credencial (si/no): `si`

**Salida esperada**  
`Acceso permitido.`

*(Si la entrada es: edad 14, credencial "si", salida: `Acceso denegado.`)*

---

## Ejercicio 5: Usuario y contraseña correctos

**Enunciado**  
En el código define dos `String` con usuario y contraseña correctos, por ejemplo:  
- Usuario correcto: `"admin"`  
- Contraseña correcta: `"1234"`  
Pide al usuario que ingrese usuario y contraseña.  
Usa operadores lógicos y comparación de cadenas (`equals`) para mostrar:  
- `Acceso concedido.` si **ambos** coinciden.  
- `Acceso denegado.` en cualquier otro caso.

**Entrada (ejemplo)**  
- Usuario ingresado: `admin`  
- Contraseña ingresada: `1234`

**Salida esperada**  
`Acceso concedido.`

---

## Ejercicio 6: Múltiplo de 3 o de 5

**Enunciado**  
Escribe un programa que pida un número entero y determine:  
- Si es múltiplo de 3 **o** de 5.  
Si se cumple alguna de las dos condiciones, muestra: `Es múltiplo de 3 o de 5.`  
En caso contrario, muestra: `No es múltiplo de 3 ni de 5.`  
Usa el operador `||`.

**Entrada (ejemplo)**  
`9`

**Salida esperada**  
`Es múltiplo de 3 o de 5.`

*(Si la entrada fuera 7, la salida sería: `No es múltiplo de 3 ni de 5.`)*

---

## Ejercicio 7: Dentro de intervalo cerrado o abierto

**Enunciado**  
Escribe un programa que pida un número decimal y determine si:  
- Está en el intervalo **cerrado** [10, 20] (incluye 10 y 20).  
- O está en el intervalo **abierto** (30, 40) (no incluye 30 ni 40).  
Si está en alguno de los dos intervalos, muestra:  
`El número está en uno de los intervalos válidos.`  
Si no, muestra:  
`El número está fuera de los intervalos.`  
Usa operadores relacionales y `||`.

**Entrada (ejemplo)**  
`35`

**Salida esperada**  
`El número está en uno de los intervalos válidos.`

---

## Ejercicio 8: Clasificación de carácter

**Enunciado**  
Escribe un programa que pida un solo carácter (puedes leer un `String` y tomar `charAt(0)`) y determine si es:  
- Una letra mayúscula (`'A'` a `'Z'`)  
- Una letra minúscula (`'a'` a `'z'`)  
- Un dígito (`'0'` a `'9'`)  
- Otro símbolo cualquiera  
Usa comparaciones de rangos con operadores lógicos (`&&`, `||`) y muestra solo uno de los siguientes mensajes:  
- `Es una letra mayúscula.`  
- `Es una letra minúscula.`  
- `Es un dígito.`  
- `Es otro tipo de carácter.`

**Entrada (ejemplo)**  
`F`

**Salida esperada**  
`Es una letra mayúscula.`

---

## Ejercicio 9: Aprobado, extraordinario o reprobado

**Enunciado**  
Escribe un programa que pida una calificación entera de 0 a 100 y muestre:  
- Si es menor a 0 o mayor a 100: `Calificación inválida.`  
- Si está entre 70 y 100 (inclusive): `Aprobado.`  
- Si está entre 60 y 69 (inclusive): `Extraordinario.`  
- Si está entre 0 y 59 (inclusive): `Reprobado.`  
Usa `if`, `else if` y operadores lógicos para los rangos.

**Entrada (ejemplo)**  
`65`

**Salida esperada**  
`Extraordinario.`

---

## Ejercicio 10: Elegible para beca

**Enunciado**  
Una universidad otorga beca si se cumplen las siguientes condiciones:  
- Promedio mayor o igual a 85.  
- Ingreso familiar mensual menor a 20,000.  
- Y **no** tiene materias reprobadas (`true` / `false`).  
Escribe un programa que pida promedio (double), ingreso (double) y si tiene materias reprobadas (puedes leer `"si"`/`"no"` y convertirlo a `boolean`).  
Usa operadores lógicos `&&` y `!` para mostrar:  
- `Eres elegible para beca.` si se cumplen todas las condiciones.  
- `No eres elegible para beca.` en caso contrario.

**Entrada (ejemplo)**  
- Promedio: `90`  
- Ingreso familiar: `15000`  
- ¿Tiene materias reprobadas? `no`

**Salida esperada**  
`Eres elegible para beca.`
