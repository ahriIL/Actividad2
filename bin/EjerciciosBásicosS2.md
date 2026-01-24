# Ejercicios básicos Java: tipos, Scanner, Strings y selección

Cada ejercicio debe resolverse en un programa Java independiente (puedes usar un solo `main` y modificarlo entre ejercicios). Usa `Scanner` para las entradas por teclado cuando aplique.

---

## Ejercicio 1: Saludo simple

**Enunciado**  
Escribe un programa que guarde tu nombre en una variable `String` y lo muestre en pantalla con el mensaje: `Hola, <nombre>`.

**Entrada**  
Sin entrada por teclado. El nombre va “implícito” en el código.

**Salida esperada (ejemplo)**  
`Hola, Ricardo`

---

## Ejercicio 2: Suma de dos enteros

**Enunciado**  
Escribe un programa que pida por teclado dos números enteros y muestre la suma de ambos.

**Entrada (ejemplo)**  
- Primer número: `5`  
- Segundo número: `7`

**Salida esperada**  
`La suma es: 12`

---

## Ejercicio 3: Conversión de double a int (casting)

**Enunciado**  
Escribe un programa que pida un número decimal (double), lo convierta a entero usando casting y muestre ambos valores.

**Entrada (ejemplo)**  
- Número decimal: `10.75`

**Salida esperada**  
- `Número original (double): 10.75`  
- `Número convertido (int): 10`

---

## Ejercicio 4: Calculadora básica con operadores

**Enunciado**  
Escribe un programa que pida dos enteros e imprima: suma, resta, multiplicación, división entera y el residuo (módulo) de la división.

**Entrada (ejemplo)**  
- Primer número: `10`  
- Segundo número: `3`

**Salida esperada**  
- `Suma: 13`  
- `Resta: 7`  
- `Multiplicación: 30`  
- `División entera: 3`  
- `Módulo: 1`

---

## Ejercicio 5: Mayor de edad (if-else)

**Enunciado**  
Escribe un programa que pida la edad del usuario y muestre si es mayor o menor de edad usando `if-else`.

**Entrada (ejemplo)**  
- Edad: `20`

**Salida esperada**  
`Eres mayor de edad.`

*(Si la edad fuera 15, la salida sería: `Eres menor de edad.`)*

---

## Ejercicio 6: Clasificación por rango de edad (if-else if)

**Enunciado**  
Escribe un programa que pida la edad y muestre un mensaje según el rango:  
- Menor de 13: “Eres un niño.”  
- De 13 a 17: “Eres un adolescente.”  
- De 18 a 64: “Eres un adulto.”  
- 65 o más: “Eres un adulto mayor.”

**Entrada (ejemplo)**  
- Edad: `30`

**Salida esperada**  
`Eres un adulto.`

---

## Ejercicio 7: Día de la semana (switch)

**Enunciado**  
Escribe un programa que pida un número del 1 al 7 y muestre el día de la semana correspondiente usando `switch`.  
- 1: Lunes  
- 2: Martes  
- 3: Miércoles  
- 4: Jueves  
- 5: Viernes  
- 6: Sábado  
- 7: Domingo

**Entrada (ejemplo)**  
- Número: `5`

**Salida esperada**  
`Viernes`

*(Si el número no está entre 1 y 7, muestra: `Opción no válida`.)*

---

## Ejercicio 8: Comparación de nombres con equalsIgnoreCase

**Enunciado**  
Escribe un programa que pida al usuario su nombre y lo compare con un nombre definido en el código (por ejemplo, `"Ricardo"`).  
- Si coincide (ignorando mayúsculas/minúsculas) muestra: `Hola <nombre>, bienvenido.`  
- Si no coincide, muestra: `Hola <nombre>, tu nombre no coincide.`  
Este ejercicio se parece a la **Parte 1 de la Actividad 2** de tu curso.

**Entrada (ejemplo)**  
- Nombre ingresado: `ricardo`

**Salida esperada**  
`Hola ricardo, bienvenido.`

*(Si el usuario ingresa `Ana`, la salida sería: `Hola Ana, tu nombre no coincide.`)*

---

## Ejercicio 9: Clasificación de calificación (if-else y operadores lógicos)

**Enunciado**  
Escribe un programa que pida una calificación entera de 0 a 100 y muestre:  
- 90 a 100: “Excelente”  
- 80 a 89: “Muy bien”  
- 70 a 79: “Aprobado”  
- 0 a 69: “Reprobado”  
Si la calificación está fuera de ese rango, muestra: “Calificación inválida”.

**Entrada (ejemplo)**  
- Calificación: `85`

**Salida esperada**  
`Muy bien`

---

## Ejercicio 10: Números pares en un rango (for + arreglo pequeño)

**Enunciado**  
Escribe un programa que:  
1. Pida un número entero **positivo** `n` (por ejemplo, máximo 10 para que sea sencillo).  
2. Genere los primeros `n` números pares empezando desde 2.  
3. Guarde esos números en un arreglo.  
4. Recorra el arreglo y muestre los números en una sola línea separados por espacio.  
Este ejercicio es una versión pequeña de la **Parte 2 de la Actividad 2** (pares y arreglos).

**Entrada (ejemplo)**  
- `n`: `5`

**Salida esperada**  
`2 4 6 8 10`
