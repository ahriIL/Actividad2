# Actividad 2 Canvas
## Parte 1. Strings y estructuras de selección
- Crea un programa Java que solicite al usuario ingresar su nombre.

- Utiliza estructuras de selección (if o switch) para verificar si el nombre ingresado coincide con uno específico que definas en tu programa; dependiendo de la coincidencia, muestra un mensaje personalizado.

- Aprovecha las operaciones de manejo de cadenas de texto para, así, realizar comparaciones con sensibilidad a mayúsculas o minúsculas y, de esta manera, proporcionar mensajes adecuados.

**codigo**

```java

    System.out.println();

        String nombreEj8 = "aRanTzA";

        if (nombreEj8.equalsIgnoreCase("Arantza")) {
            System.out.println("Hola! Usted es, Arantza ");
        } else {
            System.out.println(nombreEj8 + ", tu no eres Arantza");
        }


```

**salida real**
        
![](Actividad2/Imagen/CanvasP1.png)


---

## Parte 2. Estructuras de repetición y arreglos

- Desarrolla un programa que genere una lista de números enteros pares desde dos hasta 100; para lograrlo, puedes utilizar una estructura de repetición (for o while).

- Almacena estos números en un arreglo.

- Luego, utiliza una estructura de repetición para recorrer el arreglo y mostrar en pantalla los números almacenados.

**codigo**

```java

        for (int i = 2; i <= 100; i+= 2) {
            System.out.print(i + ", ");
        }
```

**salida real**
    
![](Actividad2/Imagen/CanvasP2.png)



# Ejercicios Básicos
Aquí va a ir la doucmentación de la actividad 2
---
## Ejercicio 1 : Saludo simple
**Enunciado**  
Escribe un programa que guarde tu nombre en una variable `String` y lo muestre en pantalla con el mensaje: `Hola, <nombre>`.

**Entrada**  
Sin entrada por teclado. El nombre va “implícito” en el código.

**Codigo**
```java

    public static void main(String[] args) throws Exception {

        System.out.println();
        String nombre = "Arantza";
        System.out.println("Hola, " + nombre);
        System.out.println();

    }

```
**salida real**

![](EjerciciosBásicos/Imagen/Act1.png)

---
## Ejercicio 2: Suma de dos enteros

**Enunciado**  
Escribe un programa que pida por teclado dos números enteros y muestre la suma de ambos.

**Entrada (ejemplo)**  
- Primer número: `5`  
- Segundo número: `7`

**Salida esperada**  
`La suma es: 12`

**codigo**

```java

    public static void main(String[] args) throws Exception {
       
        Scanner sc = new Scanner(System.in);
        System.out.print("Numero 1: ");
        int num1 = sc.nextInt();
        sc.nextLine();
        
        System.out.print("Numero 2: ");
        int num2 = sc.nextInt();
        sc.nextLine();

        int resultado = num1 + num2;
        System.out.println("La suma es: " + resultado);
    }

```
**salida real**

![](EjerciciosBásicos/Imagen/Act2.png)
---


## Ejercicio 3: Conversión de double a int (casting)

**Enunciado**  
Escribe un programa que pida un número decimal (double), lo convierta a entero usando casting y muestre ambos valores.

**Entrada (ejemplo)**  
- Número decimal: `10.75`

**Salida esperada**  
- `Número original (double): 10.75`  
- `Número convertido (int): 10`

**codigo**

```java
public static void main(String[] args) {
       
        Scanner sc = new Scanner(System.in);
        System.out.print("Ingresa un numero decimal: ");
        double num = sc.nextDouble();

        int convertido = (int) num;

        System.out.println("Numero original (double): " + num);
        System.out.println("Número convertido (int): " + convertido);
    }
```
**salida real**

![](EjerciciosBásicos/Imagen/Act3.png)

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

**codigo**

```java
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        System.out.print("Ingrese el primer numero: ");
        int num1 = sc.nextInt();
        System.out.print("Ingrese el segundo numero: ");
        int num2 = sc.nextInt();
        
        int suma4 = num1 + num2;
        int resta4 = num1 - num2;
        int multiplicacion4 = num1 * num2;
        int division4 = num1 / num2;

        System.out.println("Suma: " + suma4);
        System.out.println("Resta: " + resta4);
        System.out.println("Multiplicación: " + multiplicacion4);
        System.out.println("División entera: " + division4);
        System.out.println("Modulo: ");
        System.out.println();
    }
```

**salida real**

![](EjerciciosBásicos/Imagen/Act4.png)

---

## Ejercicio 5: Mayor de edad (if-else)

**Enunciado**  
Escribe un programa que pida la edad del usuario y muestre si es mayor o menor de edad usando `if-else`.

**Entrada (ejemplo)**  
- Edad: `20`

**Salida esperada**  
`Eres mayor de edad.`

*(Si la edad fuera 15, la salida sería: `Eres menor de edad.`)*

```java

        public static void main(String[] args) {
        

        System.out.print("Ingresa tu edad: ");
        Scanner sc = new Scanner(System.in);
        int edad = sc.nextInt();

        if (edad > 18) {
            System.out.println("Eres mayor de edad");
        } else {
            System.out.println("Eres menor de edad");
        }
    }

```
**salida real**

![](EjerciciosBásicos/Imagen/Act5.png)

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

**codigo**

```java

    public static void main(String[] args) {
        
        int edadEj6 = 30;

        System.out.print("Ingresa tu edad: ");
        Scanner sc = new Scanner(System.in);
        int edad = sc.nextInt();

        if (edad < 13) {
            System.out.println("Eres un niño");
        } else if (edad <= 17) {
            System.out.println("Eres un adolecente");
        } else if (edad <= 64) {
            System.out.println("Eres un adulto ");
        } else {
            System.out.println("Eres un adulto mayor");
        }
    }

```

**salida real**
        
![](EjerciciosBásicos/Imagen/Act6.png)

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

**codigo**

```java

    public static void main(String[] args) {

        String diaEj7 = "5";
   Scanner sc = new Scanner(System.in);
        System.out.println("Ingrese dia de la semana: ");
        int dia = sc.nextInt();

        switch (dia) {
            case 1:
                System.out.println("Lunes");
                break;
            case 2:
                System.out.println("Martes");
                break;
            case 3:
                System.out.println("Miercoles");
                break;
            case 4:
                System.out.println("Jueves");
                break;
            case 5:
                System.out.println("Viernes");
                break;
            case 6:
                System.out.println("Sábado");
                break;
            case 7:
                System.out.println("Domingo");
                break;

            default:
                break;
        }
    }

```
**salida real**
        
![](EjerciciosBásicos/Imagen/Act7.png)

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

**codigo**

```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        System.out.print("Ingrese cual es su nombre: ");
        String nombre = sc.nextLine();

        if (nombre.equalsIgnoreCase("Ricardo")) {
            System.out.println("Hola Ricardo, bienvenido");
        } else {
            System.out.println(nombre + ", tu nombre no coincide");
        }

    }

```

**salida real**
        
![](EjerciciosBásicos/Imagen/Act8.png)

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

**codigo**

```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.println("Ingrese su calificación; ");

        int calificacion = sc.nextInt();

        if (calificacion <= 69) {
            System.out.println("Repbrobado");
        } else if (calificacion <= 79) {
            System.out.println("Aprobado");
        } else if (calificacion <= 89) {
            System.out.println("Muy bien");
        } else if (calificacion <= 100) {
            System.out.println("Excelente");
        } else if (calificacion > 100) {
            System.out.println("Calificación invalida");
        }
        System.out.println();
    }

```

**salida real**
        
![](Imagen/Act9.png)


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

**codigo**
```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        System.out.println("Ingresa un entero positivo: ");
        int n = sc.nextInt();
        for (int i = 1; i <= n; i++) {
            System.out.print((i *2) + ", ");
        }
    }

```

**salida real**
        
![](EjerciciosBásicos/Imagen/Act10.png)

---
# Ejercicios Medios


## Ejercicio 1: Número positivo o negativo

**Enunciado**  
Escribe un programa que pida un número entero y muestre si es positivo, negativo o cero usando `if-else if-else`.

**Entrada (ejemplo)**  
`-3`

**Salida esperada**  
`El número es negativo.`

**Código**
```java

    public static void main(String[] args) {
        
        Scanner sc = new Scanner (System.in);
        System.out.print("Ingrese un número entero (positivo o negativo): ");
        int num = sc.nextInt();

        if (num < 0) {
            System.out.println("El número es negativo");
            
        } else {
            System.out.println("El número es positivo");

        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio1.png)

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

**Código**
```java

    public static void main(String[] args) {


        Scanner sc = new Scanner(System.in);
        System.out.print("Ingrese un numero: ");
        int num = sc.nextInt();



        if (num % 2 == 0 && num < 100){
            System.out.println("El numero es par y está entre 1 y 100");
        }else{
            System.out.println("El número NO cumple las condiciones");
        }

    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio2.png)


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

**Código**
```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        System.out.print("Ingrese su edad: ");
        int edad = sc.nextInt();

        if (edad <= 0 || edad > 120) {
            System.out.println("Edad inválida");
        } else {
            if (edad < 18) {
                System.out.println("Edad válida y eres menor de edad");
            } else {
                System.out.println("Edad válida y eres mayor de edad");
            }
        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio3.png)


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

**Código**
```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        System.out.print("Ingrese su edad: ");
        int edad = sc.nextInt();
        sc.nextLine();

        System.out.print("Cuenta con credencial: ");
        String credencial = sc.nextLine();
      

        boolean tieneCredencial = credencial.equalsIgnoreCase("si");

        if (edad >= 15 && tieneCredencial) {
            System.out.println("Acceso permitido.");
        } else {
            System.out.println("Acceso denegado.");
        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio4.png)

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

**Código**
```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        String usuario = "admin";
        String contrasena = "123";

        System.out.print("Ingrese su Usuario: ");
        String usuarioIngresado = sc.next();

        System.out.print("Ingrese su contraseña: ");
        String contrasenaIngresada = sc.next();

        if (usuario.equals(usuarioIngresado) && contrasena.equals(contrasenaIngresada)){
            System.out.println("Acceso concedido");
        } else {
            System.out.println("Acceso denegado");
        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio5.png)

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

**Código**
```java

    public static void main(String[] args) {
       Scanner sc = new Scanner(System.in);

       System.out.print("Ingrese un numero entero: ");
        int num = sc.nextInt();

        if (num % 3 == 0 || num % 5 == 0){
            System.out.println("Es múltiplo de 3 o de 5");
        } else {
            System.out.println("NO Es múltiplo de 3 o de 5");
        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio6.png)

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

**Código**
```java

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Ingresa un número decimal: ");
        double num = sc.nextDouble();
        
        if ((num >= 10 && num <= 20) || (num > 30 && num < 40)) {
            System.out.println("El número está en uno de los intervalos válidos.");
        } else {
            System.out.println("El número está fuera de los intervalos.");
        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio7.png)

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

**Código**
```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
  
        System.out.print("Ingresa una frase: ");
        String frase = sc.nextLine();
        char primeraLetra = frase.charAt(0);

        if (primeraLetra >= 'A' && primeraLetra <= 'Z'){
            System.out.println("Es una letra mayúscula.");
        } else if (primeraLetra >= 'a' && primeraLetra <= 'z'){
            System.out.println("Es una letra minúscula");
        }else if(primeraLetra >= '0' && primeraLetra <= '9'){
            System.out.println("Es un dígito.");
        } else {
            System.out.println("Es otro tipo de carácter.");
        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio8.png)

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

**Código**
```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
  
        System.out.print("Ingresa tu calificación: ");
        int cali = sc.nextInt();

        if (cali > 100 || cali < 0) {
            System.out.println("Calificación invalida");
        } else if (cali <= 59) {
            System.out.println("Reprobado");
        } else if (cali <= 69) {
            System.out.println("Extraordinario");
        } else if (cali <= 100) {
            System.out.println("Aprobado");
        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio9.png)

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

**Código**
```java

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Ingrese su promedio: ");
        int promedio = sc.nextInt();
        
        
        System.out.print("Ingrese su ingreso familiar: ");
        int ingreso = sc.nextInt();
        
        System.out.print("Tienes materias reprobadas: ");
        String materias = sc.next();

        if (promedio >= 85 && materias.equalsIgnoreCase("no") && ingreso < 20000){
            System.out.println("Eres elegible");
        } else {
            System.out.println("No eres elegible para la beca");
        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio10.png)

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

**codigo**

```java
public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Primer numero: ");
        int a = sc.nextInt();
        sc.nextLine();

        System.out.print("Segundo numero: ");
        int b = sc.nextInt();
        sc.nextLine();

        System.out.print("Tercer numero: ");
        int c = sc.nextInt();
        sc.nextLine();

        int mayor;
        int medio;
        int menor;

        if (a > b && a > c) {
            mayor = a;
            if (b > c) {
                medio = b;
                menor = c;
            } else {
                medio = c;
                menor = b;
            }
        } else if (b > a && b > c) {
            mayor = b;
            if (a > c) {
                medio = a;
                menor = c;
            }else{
                medio = c;
                menor = a;
            }
        } else {
            mayor = c;
            if(a > b){
                medio = a;
                menor = b;
            }else{
                medio = b;
                menor = a;
            }
        }

        System.out.println("Mayor: " + mayor);
        System.out.println("Medio: " + medio);
        System.out.println("Menor: " + menor);

    }


```
**salida real**

![](EjerciciosDifíciles/Imagen/Ejercicio1.png)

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

**codigo**

```java

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Lado 1 del triangulo: ");
        int lado1 = sc.nextInt();
        sc.nextLine();
        
        System.out.print("Lado 2 del triangulo: ");
        int lado2 = sc.nextInt();
        sc.nextLine();
        System.out.print("Lado 3 del triangulo: ");
        int lado3 = sc.nextInt();
        sc.nextLine();

        if (lado1 < (lado2 + lado3) || lado2 < (lado1 + lado3) || lado3 < (lado1 + lado2)) {
            if (lado1 == lado2 && lado2 == lado3) {
                System.out.println("Triángulo válido: Equilátero");
            } else if (lado1 == lado2 || lado1 == lado3 || lado2 == lado3) {
                System.out.println("Triángulo válido: Isósceles");
            } else {
                System.out.println("Triángulo válido: Escaleno");
            }
        }
    }

```
**salida real**

![](EjerciciosDifíciles/Imagen/Ejercicio2.png)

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

**codigo**

```java

public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Ingresa el día: ");
        int dia = sc.nextInt();
        sc.nextLine();
        
        System.out.print("Ingresa el mes: ");
        int mes = sc.nextInt();
        sc.nextLine();
        
        System.out.print("Ingresa el año: ");
        int año = sc.nextInt();
        sc.nextLine();
        

        boolean fechavalida;

        if (mes > 12) {
            fechavalida = false;
        } else if (dia < 0 && dia > 31) {
            fechavalida = false;
        } else if (mes == 4 || mes == 6 || mes == 9 || mes == 11) {
            if (dia > 30) {
                fechavalida = false;
            } else {
                fechavalida = true;
            }
        } else {
            fechavalida = true;
        }

        if (fechavalida) {
            System.out.println("La fecha es válida");
            System.out.println("día: " + dia);
            System.out.println("mes: " + mes);
            System.out.println("año: " + año);

        } else {
            System.out.println("La fecha NO es válida");
        }

    }


```
**salida real**

![](EjerciciosDifíciles/Imagen/Ejercicio3.png)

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

**codigo**

```java

public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Ingrese su consumo de kWh: ");
        int kWh = sc.nextInt();

        if (kWh < 100) {
            System.out.println("Tarifa baja");
            System.out.println("Monto a pagar: " + (kWh * 2.0));
        } else if (kWh <= 299) {
            System.out.println("Tarifa media");
            System.out.println("Monto a pagar: " + (kWh * 2.5));

        } else if (kWh <= 499) {
            System.out.println("Tarifa alta");
            System.out.println("Monto a pagar: " + (kWh * 3.0));
        } else if (kWh >= 500) {
            System.out.println("Tarifa muy alta");
            System.out.println("Monto a pagar: " + (kWh * 3.5));
        }
}

```
**salida real**

![](EjerciciosDifíciles/Imagen/Ejercicio4.png)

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

**codigo**

```java

public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        System.out.print("x: ");
        double x = sc.nextDouble();
        sc.nextLine();

        System.out.print("y: ");
        double y = sc.nextDouble();

        String estado;

        if( x == 0 && y == 0){
            estado = "origen";
        } else if (y == 0 && x != 0){
            estado = "eje X";
        } else if (x == 0 && y != 0){
            estado = "eje Y";
        } else if (x > 0 && y > 0){
            estado = "primer cuadrante";
        } else if (x < 0 && y > 0){
            estado = "segundo cuadrante";
        } else if (x < 0 && y < 0){
            estado = "tercer cuadrante";
        } else {
            estado = "cuarto cuadrante";
        }

        System.out.println("El punto está en el " + estado);

}


```
**salida real**

![](EjerciciosDifíciles/Imagen/Ejercicio5.png)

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

**codigo**

```java

public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        String letra = null;
        String mensajeExtra = "";

        System.out.print("Ingresa tu calificación: ");
        int cali = sc.nextInt();

        if (cali < 70 && cali > 60) {
            mensajeExtra = ". Tienes derecho a un extraordinario";
        }

        if (cali < 0 || cali > 100) {
            System.out.println("Calificación invalida");
        } else if (cali < 59) {
            letra = "F";
        } else if (cali < 69) {
            letra = "D";
        } else if (cali < 79) {
            letra = "C";
        } else if (cali < 89) {
            letra = "B";
        } else {
            letra = "A";
        }

        System.out.println("Calificación: " + letra + mensajeExtra);

}


```
**salida real**

![](EjerciciosDifíciles/Imagen/Ejercicio6.png)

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

**codigo**

```java

public static void main(String[] args) {

public static void main(String[] args) {
Scanner sc = new Scanner(System.in);
    System.out.print("Ingrese la contraseña: ");
    String pass = sc.nextLine();

    boolean longitud = pass.length() >= 8;

    boolean tieneMayuscula =
            (pass.charAt(0) >= 'A' && pass.charAt(0) <= 'Z') ||
            (pass.charAt(1) >= 'A' && pass.charAt(1) <= 'Z') ||
            (pass.charAt(2) >= 'A' && pass.charAt(2) <= 'Z') ||
            (pass.charAt(3) >= 'A' && pass.charAt(3) <= 'Z') ||
            (pass.charAt(4) >= 'A' && pass.charAt(4) <= 'Z') ||
            (pass.charAt(5) >= 'A' && pass.charAt(5) <= 'Z') ||
            (pass.charAt(6) >= 'A' && pass.charAt(6) <= 'Z') ||
            (pass.charAt(7) >= 'A' && pass.charAt(7) <= 'Z');

    boolean tieneMinuscula =
            (pass.charAt(0) >= 'a' && pass.charAt(0) <= 'z') ||
            (pass.charAt(1) >= 'a' && pass.charAt(1) <= 'z') ||
            (pass.charAt(2) >= 'a' && pass.charAt(2) <= 'z') ||
            (pass.charAt(3) >= 'a' && pass.charAt(3) <= 'z') ||
            (pass.charAt(4) >= 'a' && pass.charAt(4) <= 'z') ||
            (pass.charAt(5) >= 'a' && pass.charAt(5) <= 'z') ||
            (pass.charAt(6) >= 'a' && pass.charAt(6) <= 'z') ||
            (pass.charAt(7) >= 'a' && pass.charAt(7) <= 'z');

    boolean tieneDigito =
            (pass.charAt(0) >= '0' && pass.charAt(0) <= '9') ||
            (pass.charAt(1) >= '0' && pass.charAt(1) <= '9') ||
            (pass.charAt(2) >= '0' && pass.charAt(2) <= '9') ||
            (pass.charAt(3) >= '0' && pass.charAt(3) <= '9') ||
            (pass.charAt(4) >= '0' && pass.charAt(4) <= '9') ||
            (pass.charAt(5) >= '0' && pass.charAt(5) <= '9') ||
            (pass.charAt(6) >= '0' && pass.charAt(6) <= '9') ||
            (pass.charAt(7) >= '0' && pass.charAt(7) <= '9');

    if (longitud && tieneMayuscula && tieneMinuscula && tieneDigito) {
        System.out.println("Contraseña fuerte (según las reglas simplificadas).");
    } else {
        System.out.println("Contraseña débil.");
    }
}

}


```
**salida real**

![](EjerciciosDifíciles/Imagen/Ejercicio7.png)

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

**codigo**

```java

public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        boolean emergencia = false;
        boolean enfermedad = false;
        String prioridad = "";
        
        System.out.print("Edad: ");
        int edad = sc.nextInt();
        sc.nextLine();
        
        System.out.print("Emergencia: ");
        String emergenciaString = sc.next();
        sc.nextLine();
        
        System.out.print("Enfermedad: ");
        String enfermedadString = sc.next();
        sc.nextLine();

        if (enfermedadString.equalsIgnoreCase("si")) {
            enfermedad = true;
        } else if (emergenciaString.equalsIgnoreCase("si")){
            emergencia = true;
        }

        if (emergencia == true){
            prioridad = "máxiima";
        } else if(emergencia == false && edad >= 65 || enfermedad == true){
            prioridad = "alta";
        } else{
            prioridad = "normal";
        }

        System.out.println("Prioridad "+prioridad);

}


```
**salida real**

![](EjerciciosDifíciles/Imagen/Ejercicio8.png)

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

**codigo**

```java

public static void main(String[] args) {

        double descuento = 0;
        boolean membresia = false;

        Scanner sc = new Scanner(System.in);
        System.out.print("Precio base: ");
        int precioBase = sc.nextInt();
        sc.nextLine();

        System.out.print("Membresía: ");
        String memebresiaString = sc.next();
        sc.nextLine();

        System.out.print("Día: ");
        String dia = sc.next();

        if (memebresiaString.equalsIgnoreCase("si")){
            membresia = true;
        }

        if(precioBase >= 1000){
            descuento = descuento + 10;
        } 

        if (membresia == true){
            descuento = descuento + 5;
        } 

        if (dia.equalsIgnoreCase("LUNES") || dia.equalsIgnoreCase("VIERNES")){
            descuento = descuento + 3;
        }

        System.out.println("Descuento total: " + descuento +"%");
        double precioFinal =(precioBase * descuento)/100;
        System.out.println("Precio final: " + (precioBase-precioFinal));

}


```
**salida real**

![](EjerciciosDifíciles/Imagen/Ejercicio9.png)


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

**codigo**

```java

public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        boolean historialBueno = false;
        boolean tieneDeudas = false;

        System.out.print("Edad: ");
        int edad = sc.nextInt();

        System.out.print("Ingreso mensual: ");
        double ingreso = sc.nextDouble();

        System.out.print("Tiene historial crediticio bueno: ");
        String historial = sc.next();

        if (historial.contentEquals("si")) {
            historialBueno = true;
        }

        System.out.print("Tiene otras deudas grandes: ");
        String deudas = sc.next();

        if (deudas.equalsIgnoreCase("si")) {
            tieneDeudas = true;
        }

        boolean edadValida = edad >= 18 && edad <= 65;

        if (edadValida && ingreso >= 15000 && historialBueno && !tieneDeudas) {
            System.out.println("Crédito aprobado");
        } else if (edadValida && ingreso >= 12000 && ingreso < 15000 && historialBueno && !tieneDeudas) {
            System.out.println("Puedes aplicar a revisión manual");
        } else {
            System.out.println("Crédito rechazado");
        }

}


```
**salida real**

![](EjerciciosDifíciles/Imagen/Ejercicio10.png)