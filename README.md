# Actividad 2 Canvas
## Parte 1. Strings y estructuras de selecciÃ³n
- Crea un programa Java que solicite al usuario ingresar su nombre.

- Utiliza estructuras de selecciÃ³n (if o switch) para verificar si el nombre ingresado coincide con uno especÃ­fico que definas en tu programa; dependiendo de la coincidencia, muestra un mensaje personalizado.

- Aprovecha las operaciones de manejo de cadenas de texto para, asÃ­, realizar comparaciones con sensibilidad a mayÃºsculas o minÃºsculas y, de esta manera, proporcionar mensajes adecuados.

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

## Parte 2. Estructuras de repeticiÃ³n y arreglos

- Desarrolla un programa que genere una lista de nÃºmeros enteros pares desde dos hasta 100; para lograrlo, puedes utilizar una estructura de repeticiÃ³n (for o while).

- Almacena estos nÃºmeros en un arreglo.

- Luego, utiliza una estructura de repeticiÃ³n para recorrer el arreglo y mostrar en pantalla los nÃºmeros almacenados.

**codigo**

```java

        for (int i = 2; i <= 100; i+= 2) {
            System.out.print(i + ", ");
        }
```

**salida real**
    
![](Actividad2/Imagen/CanvasP2.png)



# Ejercicios BÃ¡sicos
AquÃ­ va a ir la doucmentaciÃ³n de la actividad 2
---
## Ejercicio 1 : Saludo simple
**Enunciado**  
Escribe un programa que guarde tu nombre en una variable `String` y lo muestre en pantalla con el mensaje: `Hola, <nombre>`.

**Entrada**  
Sin entrada por teclado. El nombre va â€œimplÃ­citoâ€ en el cÃ³digo.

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

![](EjerciciosBÃ¡sicos/Imagen/Act1.png)

---
## Ejercicio 2: Suma de dos enteros

**Enunciado**  
Escribe un programa que pida por teclado dos nÃºmeros enteros y muestre la suma de ambos.

**Entrada (ejemplo)**  
- Primer nÃºmero: `5`  
- Segundo nÃºmero: `7`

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

![](EjerciciosBÃ¡sicos/Imagen/Act2.png)
---


## Ejercicio 3: ConversiÃ³n de double a int (casting)

**Enunciado**  
Escribe un programa que pida un nÃºmero decimal (double), lo convierta a entero usando casting y muestre ambos valores.

**Entrada (ejemplo)**  
- NÃºmero decimal: `10.75`

**Salida esperada**  
- `NÃºmero original (double): 10.75`  
- `NÃºmero convertido (int): 10`

**codigo**

```java
public static void main(String[] args) {
       
        Scanner sc = new Scanner(System.in);
        System.out.print("Ingresa un numero decimal: ");
        double num = sc.nextDouble();

        int convertido = (int) num;

        System.out.println("Numero original (double): " + num);
        System.out.println("NÃºmero convertido (int): " + convertido);
    }
```
**salida real**

![](EjerciciosBÃ¡sicos/Imagen/Act3.png)

---

## Ejercicio 4: Calculadora bÃ¡sica con operadores

**Enunciado**  
Escribe un programa que pida dos enteros e imprima: suma, resta, multiplicaciÃ³n, divisiÃ³n entera y el residuo (mÃ³dulo) de la divisiÃ³n.

**Entrada (ejemplo)**  
- Primer nÃºmero: `10`  
- Segundo nÃºmero: `3`

**Salida esperada**  
- `Suma: 13`  
- `Resta: 7`  
- `MultiplicaciÃ³n: 30`  
- `DivisiÃ³n entera: 3`  
- `MÃ³dulo: 1`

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
        System.out.println("MultiplicaciÃ³n: " + multiplicacion4);
        System.out.println("DivisiÃ³n entera: " + division4);
        System.out.println("Modulo: ");
        System.out.println();
    }
```

**salida real**

![](EjerciciosBÃ¡sicos/Imagen/Act4.png)

---

## Ejercicio 5: Mayor de edad (if-else)

**Enunciado**  
Escribe un programa que pida la edad del usuario y muestre si es mayor o menor de edad usando `if-else`.

**Entrada (ejemplo)**  
- Edad: `20`

**Salida esperada**  
`Eres mayor de edad.`

*(Si la edad fuera 15, la salida serÃ­a: `Eres menor de edad.`)*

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

![](EjerciciosBÃ¡sicos/Imagen/Act5.png)

---

## Ejercicio 6: ClasificaciÃ³n por rango de edad (if-else if)

**Enunciado**  
Escribe un programa que pida la edad y muestre un mensaje segÃºn el rango:  
- Menor de 13: â€œEres un niÃ±o.â€  
- De 13 a 17: â€œEres un adolescente.â€  
- De 18 a 64: â€œEres un adulto.â€  
- 65 o mÃ¡s: â€œEres un adulto mayor.â€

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
            System.out.println("Eres un niÃ±o");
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
        
![](EjerciciosBÃ¡sicos/Imagen/Act6.png)

---
## Ejercicio 7: DÃ­a de la semana (switch)

**Enunciado**  
Escribe un programa que pida un nÃºmero del 1 al 7 y muestre el dÃ­a de la semana correspondiente usando `switch`.  
- 1: Lunes  
- 2: Martes  
- 3: MiÃ©rcoles  
- 4: Jueves  
- 5: Viernes  
- 6: SÃ¡bado  
- 7: Domingo

**Entrada (ejemplo)**  
- NÃºmero: `5`

**Salida esperada**  
`Viernes`

*(Si el nÃºmero no estÃ¡ entre 1 y 7, muestra: `OpciÃ³n no vÃ¡lida`.)*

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
                System.out.println("SÃ¡bado");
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
        
![](EjerciciosBÃ¡sicos/Imagen/Act7.png)

---

## Ejercicio 8: ComparaciÃ³n de nombres con equalsIgnoreCase

**Enunciado**  
Escribe un programa que pida al usuario su nombre y lo compare con un nombre definido en el cÃ³digo (por ejemplo, `"Ricardo"`).  
- Si coincide (ignorando mayÃºsculas/minÃºsculas) muestra: `Hola <nombre>, bienvenido.`  
- Si no coincide, muestra: `Hola <nombre>, tu nombre no coincide.`  
Este ejercicio se parece a la **Parte 1 de la Actividad 2** de tu curso.

**Entrada (ejemplo)**  
- Nombre ingresado: `ricardo`

**Salida esperada**  
`Hola ricardo, bienvenido.`

*(Si el usuario ingresa `Ana`, la salida serÃ­a: `Hola Ana, tu nombre no coincide.`)*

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
        
![](EjerciciosBÃ¡sicos/Imagen/Act8.png)

---

## Ejercicio 9: ClasificaciÃ³n de calificaciÃ³n (if-else y operadores lÃ³gicos)

**Enunciado**  
Escribe un programa que pida una calificaciÃ³n entera de 0 a 100 y muestre:  
- 90 a 100: â€œExcelenteâ€  
- 80 a 89: â€œMuy bienâ€  
- 70 a 79: â€œAprobadoâ€  
- 0 a 69: â€œReprobadoâ€  
Si la calificaciÃ³n estÃ¡ fuera de ese rango, muestra: â€œCalificaciÃ³n invÃ¡lidaâ€.

**Entrada (ejemplo)**  
- CalificaciÃ³n: `85`

**Salida esperada**  
`Muy bien`

**codigo**

```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.println("Ingrese su calificaciÃ³n; ");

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
            System.out.println("CalificaciÃ³n invalida");
        }
        System.out.println();
    }

```

**salida real**
        
![](Imagen/Act9.png)


---

## Ejercicio 10: NÃºmeros pares en un rango (for + arreglo pequeÃ±o)

**Enunciado**  
Escribe un programa que:  
1. Pida un nÃºmero entero **positivo** `n` (por ejemplo, mÃ¡ximo 10 para que sea sencillo).  
2. Genere los primeros `n` nÃºmeros pares empezando desde 2.  
3. Guarde esos nÃºmeros en un arreglo.  
4. Recorra el arreglo y muestre los nÃºmeros en una sola lÃ­nea separados por espacio.  
Este ejercicio es una versiÃ³n pequeÃ±a de la **Parte 2 de la Actividad 2** (pares y arreglos).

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
        
![](EjerciciosBÃ¡sicos/Imagen/Act10.png)

---
# Ejercicios Medios


## Ejercicio 1: NÃºmero positivo o negativo

**Enunciado**  
Escribe un programa que pida un nÃºmero entero y muestre si es positivo, negativo o cero usando `if-else if-else`.

**Entrada (ejemplo)**  
`-3`

**Salida esperada**  
`El nÃºmero es negativo.`

**CÃ³digo**
```java

    public static void main(String[] args) {
        
        Scanner sc = new Scanner (System.in);
        System.out.print("Ingrese un nÃºmero entero (positivo o negativo): ");
        int num = sc.nextInt();

        if (num < 0) {
            System.out.println("El nÃºmero es negativo");
            
        } else {
            System.out.println("El nÃºmero es positivo");

        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio1.png)

---

## Ejercicio 2: Par y dentro de rango

**Enunciado**  
Escribe un programa que pida un nÃºmero entero y verifique **dos condiciones**:  
- Que sea par.  
- Que estÃ© entre 1 y 100 (inclusive).  
Si se cumplen ambas, muestra: `El nÃºmero es par y estÃ¡ entre 1 y 100.`  
En otro caso, muestra: `El nÃºmero NO cumple las condiciones.`  
Usa operadores lÃ³gicos (`&&`).

**Entrada (ejemplo)**  
`24`

**Salida esperada**  
`El nÃºmero es par y estÃ¡ entre 1 y 100.`

**CÃ³digo**
```java

    public static void main(String[] args) {


        Scanner sc = new Scanner(System.in);
        System.out.print("Ingrese un numero: ");
        int num = sc.nextInt();



        if (num % 2 == 0 && num < 100){
            System.out.println("El numero es par y estÃ¡ entre 1 y 100");
        }else{
            System.out.println("El nÃºmero NO cumple las condiciones");
        }

    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio2.png)


---

## Ejercicio 3: Edad vÃ¡lida y mayor de edad

**Enunciado**  
Escribe un programa que pida una edad entera y verifique:  
1. Que la edad estÃ© en el rango 0 a 120.  
2. Que sea mayor o igual a 18.  
Si la edad es invÃ¡lida (fuera de 0 a 120) muestra: `Edad invÃ¡lida.`  
Si es vÃ¡lida y mayor o igual a 18, muestra: `Edad vÃ¡lida y eres mayor de edad.`  
Si es vÃ¡lida y menor a 18, muestra: `Edad vÃ¡lida y eres menor de edad.`

**Entrada (ejemplo)**  
`20`

**Salida esperada**  
`Edad vÃ¡lida y eres mayor de edad.`

**CÃ³digo**
```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        System.out.print("Ingrese su edad: ");
        int edad = sc.nextInt();

        if (edad <= 0 || edad > 120) {
            System.out.println("Edad invÃ¡lida");
        } else {
            if (edad < 18) {
                System.out.println("Edad vÃ¡lida y eres menor de edad");
            } else {
                System.out.println("Edad vÃ¡lida y eres mayor de edad");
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

**CÃ³digo**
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

## Ejercicio 5: Usuario y contraseÃ±a correctos

**Enunciado**  
En el cÃ³digo define dos `String` con usuario y contraseÃ±a correctos, por ejemplo:  
- Usuario correcto: `"admin"`  
- ContraseÃ±a correcta: `"1234"`  
Pide al usuario que ingrese usuario y contraseÃ±a.  
Usa operadores lÃ³gicos y comparaciÃ³n de cadenas (`equals`) para mostrar:  
- `Acceso concedido.` si **ambos** coinciden.  
- `Acceso denegado.` en cualquier otro caso.

**Entrada (ejemplo)**  
- Usuario ingresado: `admin`  
- ContraseÃ±a ingresada: `1234`

**Salida esperada**  
`Acceso concedido.`

**CÃ³digo**
```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        String usuario = "admin";
        String contrasena = "123";

        System.out.print("Ingrese su Usuario: ");
        String usuarioIngresado = sc.next();

        System.out.print("Ingrese su contraseÃ±a: ");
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

## Ejercicio 6: MÃºltiplo de 3 o de 5

**Enunciado**  
Escribe un programa que pida un nÃºmero entero y determine:  
- Si es mÃºltiplo de 3 **o** de 5.  
Si se cumple alguna de las dos condiciones, muestra: `Es mÃºltiplo de 3 o de 5.`  
En caso contrario, muestra: `No es mÃºltiplo de 3 ni de 5.`  
Usa el operador `||`.

**Entrada (ejemplo)**  
`9`

**Salida esperada**  
`Es mÃºltiplo de 3 o de 5.`

*(Si la entrada fuera 7, la salida serÃ­a: `No es mÃºltiplo de 3 ni de 5.`)*

**CÃ³digo**
```java

    public static void main(String[] args) {
       Scanner sc = new Scanner(System.in);

       System.out.print("Ingrese un numero entero: ");
        int num = sc.nextInt();

        if (num % 3 == 0 || num % 5 == 0){
            System.out.println("Es mÃºltiplo de 3 o de 5");
        } else {
            System.out.println("NO Es mÃºltiplo de 3 o de 5");
        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio6.png)

---

## Ejercicio 7: Dentro de intervalo cerrado o abierto

**Enunciado**  
Escribe un programa que pida un nÃºmero decimal y determine si:  
- EstÃ¡ en el intervalo **cerrado** [10, 20] (incluye 10 y 20).  
- O estÃ¡ en el intervalo **abierto** (30, 40) (no incluye 30 ni 40).  
Si estÃ¡ en alguno de los dos intervalos, muestra:  
`El nÃºmero estÃ¡ en uno de los intervalos vÃ¡lidos.`  
Si no, muestra:  
`El nÃºmero estÃ¡ fuera de los intervalos.`  
Usa operadores relacionales y `||`.

**Entrada (ejemplo)**  
`35`

**Salida esperada**  
`El nÃºmero estÃ¡ en uno de los intervalos vÃ¡lidos.`

**CÃ³digo**
```java

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Ingresa un nÃºmero decimal: ");
        double num = sc.nextDouble();
        
        if ((num >= 10 && num <= 20) || (num > 30 && num < 40)) {
            System.out.println("El nÃºmero estÃ¡ en uno de los intervalos vÃ¡lidos.");
        } else {
            System.out.println("El nÃºmero estÃ¡ fuera de los intervalos.");
        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio7.png)

---

## Ejercicio 8: ClasificaciÃ³n de carÃ¡cter

**Enunciado**  
Escribe un programa que pida un solo carÃ¡cter (puedes leer un `String` y tomar `charAt(0)`) y determine si es:  
- Una letra mayÃºscula (`'A'` a `'Z'`)  
- Una letra minÃºscula (`'a'` a `'z'`)  
- Un dÃ­gito (`'0'` a `'9'`)  
- Otro sÃ­mbolo cualquiera  
Usa comparaciones de rangos con operadores lÃ³gicos (`&&`, `||`) y muestra solo uno de los siguientes mensajes:  
- `Es una letra mayÃºscula.`  
- `Es una letra minÃºscula.`  
- `Es un dÃ­gito.`  
- `Es otro tipo de carÃ¡cter.`

**Entrada (ejemplo)**  
`F`

**Salida esperada**  
`Es una letra mayÃºscula.`

**CÃ³digo**
```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
  
        System.out.print("Ingresa una frase: ");
        String frase = sc.nextLine();
        char primeraLetra = frase.charAt(0);

        if (primeraLetra >= 'A' && primeraLetra <= 'Z'){
            System.out.println("Es una letra mayÃºscula.");
        } else if (primeraLetra >= 'a' && primeraLetra <= 'z'){
            System.out.println("Es una letra minÃºscula");
        }else if(primeraLetra >= '0' && primeraLetra <= '9'){
            System.out.println("Es un dÃ­gito.");
        } else {
            System.out.println("Es otro tipo de carÃ¡cter.");
        }
    }


```

**salida real**

![](EjerciciosMedios/Imagen/Ejercicio8.png)

---

## Ejercicio 9: Aprobado, extraordinario o reprobado

**Enunciado**  
Escribe un programa que pida una calificaciÃ³n entera de 0 a 100 y muestre:  
- Si es menor a 0 o mayor a 100: `CalificaciÃ³n invÃ¡lida.`  
- Si estÃ¡ entre 70 y 100 (inclusive): `Aprobado.`  
- Si estÃ¡ entre 60 y 69 (inclusive): `Extraordinario.`  
- Si estÃ¡ entre 0 y 59 (inclusive): `Reprobado.`  
Usa `if`, `else if` y operadores lÃ³gicos para los rangos.

**Entrada (ejemplo)**  
`65`

**Salida esperada**  
`Extraordinario.`

**CÃ³digo**
```java

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
  
        System.out.print("Ingresa tu calificaciÃ³n: ");
        int cali = sc.nextInt();

        if (cali > 100 || cali < 0) {
            System.out.println("CalificaciÃ³n invalida");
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
Usa operadores lÃ³gicos `&&` y `!` para mostrar:  
- `Eres elegible para beca.` si se cumplen todas las condiciones.  
- `No eres elegible para beca.` en caso contrario.

**Entrada (ejemplo)**  
- Promedio: `90`  
- Ingreso familiar: `15000`  
- Â¿Tiene materias reprobadas? `no`

**Salida esperada**  
`Eres elegible para beca.`

**CÃ³digo**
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

# Ejercicios Java difÃ­ciles: lÃ³gica sin ciclos

Usa todo lo visto: tipos de datos, casting, operadores aritmÃ©ticos, relacionales y lÃ³gicos, `String`, `if / if-else / if-else if` y `switch`. No uses estructuras repetitivas.[page:1]

---

## Ejercicio 1: Ordenar tres nÃºmeros (solo condiciones)

**Enunciado**  
Escribe un programa que pida tres nÃºmeros enteros distintos y muestre el mayor, el del medio y el menor, usando solo `if-else if-else` y operadores lÃ³gicos. No puedes usar ciclos ni arreglos.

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

![](EjerciciosDifÃ­ciles/Imagen/Ejercicio1.png)

---

## Ejercicio 2: Tipo de triÃ¡ngulo

**Enunciado**  
Escribe un programa que pida tres lados de un triÃ¡ngulo (double) y determine si:  
- Forman un triÃ¡ngulo vÃ¡lido (cada lado menor que la suma de los otros dos)  
- Y, si es vÃ¡lido, si es: equilÃ¡tero, isÃ³sceles o escaleno.  
Usa combinaciones de `&&` y `||` para las comparaciones.

**Entrada (ejemplo)**  
- Lado1: `3`  
- Lado2: `3`  
- Lado3: `3`

**Salida esperada**  
`TriÃ¡ngulo vÃ¡lido: equilÃ¡tero.`

*(Si los lados fueran 1, 2, 10 la salida serÃ­a: `No forman un triÃ¡ngulo vÃ¡lido.`)*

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
                System.out.println("TriÃ¡ngulo vÃ¡lido: EquilÃ¡tero");
            } else if (lado1 == lado2 || lado1 == lado3 || lado2 == lado3) {
                System.out.println("TriÃ¡ngulo vÃ¡lido: IsÃ³sceles");
            } else {
                System.out.println("TriÃ¡ngulo vÃ¡lido: Escaleno");
            }
        }
    }

```
**salida real**

![](EjerciciosDifÃ­ciles/Imagen/Ejercicio2.png)

---

## Ejercicio 3: Validador de fecha simple

**Enunciado**  
Escribe un programa que pida dÃ­a, mes y aÃ±o (enteros) y determine si la fecha es vÃ¡lida considerando:  
- Mes entre 1 y 12.  
- DÃ­a entre 1 y 31.  
- Para meses 4, 6, 9 y 11 el dÃ­a mÃ¡ximo es 30.  
- Para febrero (2) el dÃ­a mÃ¡ximo es 28 (ignora aÃ±os bisiestos para simplificar).  
Usa `if-else if` y operadores lÃ³gicos anidados.

**Entrada (ejemplo)**  
- DÃ­a: `31`  
- Mes: `4`  
- AÃ±o: `2024`

**Salida esperada**  
`Fecha invÃ¡lida.`

*(Porque abril solo tiene 30 dÃ­as.)*

**codigo**

```java

public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Ingresa el dÃ­a: ");
        int dia = sc.nextInt();
        sc.nextLine();
        
        System.out.print("Ingresa el mes: ");
        int mes = sc.nextInt();
        sc.nextLine();
        
        System.out.print("Ingresa el aÃ±o: ");
        int aÃ±o = sc.nextInt();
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
            System.out.println("La fecha es vÃ¡lida");
            System.out.println("dÃ­a: " + dia);
            System.out.println("mes: " + mes);
            System.out.println("aÃ±o: " + aÃ±o);

        } else {
            System.out.println("La fecha NO es vÃ¡lida");
        }

    }


```
**salida real**

![](EjerciciosDifÃ­ciles/Imagen/Ejercicio3.png)

---

## Ejercicio 4: Calculadora de tarifa de luz

**Enunciado**  
Una compaÃ±Ã­a de luz cobra segÃºn el consumo en kWh con las siguientes reglas:  
- Menos de 100 kWh: tarifa baja.  
- De 100 a 299 kWh: tarifa media.  
- De 300 a 499 kWh: tarifa alta.  
- 500 kWh o mÃ¡s: tarifa muy alta.  
Pide el consumo (entero) y muestra el tipo de tarifa. Luego, segÃºn la tarifa, calcula el monto aproximado usando estos costos:  
- Baja: 2.0 por kWh  
- Media: 2.5 por kWh  
- Alta: 3.0 por kWh  
- Muy alta: 3.5 por kWh  
Usa `if-else if` y operadores lÃ³gicos, mÃ¡s operadores aritmÃ©ticos.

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

![](EjerciciosDifÃ­ciles/Imagen/Ejercicio4.png)

---

## Ejercicio 5: ClasificaciÃ³n de punto en el plano

**Enunciado**  
Escribe un programa que pida las coordenadas `x` y `y` (double) de un punto y determine:  
- Si estÃ¡ en el origen (0,0).  
- Si estÃ¡ sobre el eje X (y = 0, pero x != 0).  
- Si estÃ¡ sobre el eje Y (x = 0, pero y != 0).  
- Si estÃ¡ en el primer, segundo, tercer o cuarto cuadrante.  
Usa operadores relacionales y lÃ³gicos para todas las condiciones.

**Entrada (ejemplo)**  
- x: `-3`  
- y: `4`

**Salida esperada**  
`El punto estÃ¡ en el segundo cuadrante.`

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

        System.out.println("El punto estÃ¡ en el " + estado);

}


```
**salida real**

![](EjerciciosDifÃ­ciles/Imagen/Ejercicio5.png)

---

## Ejercicio 6: Conversor de calificaciÃ³n numÃ©rica a letra con validaciÃ³n compleja

**Enunciado**  
Convierte una calificaciÃ³n numÃ©rica (0 a 100) a calificaciÃ³n en letra con la siguiente tabla:  
- 90â€“100: A  
- 80â€“89: B  
- 70â€“79: C  
- 60â€“69: D  
- 0â€“59: F  
AdemÃ¡s:  
- Si la calificaciÃ³n estÃ¡ fuera de 0 a 100, muestra: `CalificaciÃ³n invÃ¡lida.`  
- Si es menor de 70 pero mayor o igual a 60, agrega un mensaje extra: `Tienes derecho a extraordinario.`  
Usa `if-else if`, operadores lÃ³gicos y concatenaciÃ³n de `String`.

**Entrada (ejemplo)**  
`65`

**Salida esperada**  
`CalificaciÃ³n: D. Tienes derecho a extraordinario.`

**codigo**

```java

public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        String letra = null;
        String mensajeExtra = "";

        System.out.print("Ingresa tu calificaciÃ³n: ");
        int cali = sc.nextInt();

        if (cali < 70 && cali > 60) {
            mensajeExtra = ". Tienes derecho a un extraordinario";
        }

        if (cali < 0 || cali > 100) {
            System.out.println("CalificaciÃ³n invalida");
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

        System.out.println("CalificaciÃ³n: " + letra + mensajeExtra);

}


```
**salida real**

![](EjerciciosDifÃ­ciles/Imagen/Ejercicio6.png)

---

## Ejercicio 7: Validador de contraseÃ±a fuerte

**Enunciado**  
Pide una contraseÃ±a (`String`) y evalÃºa si es â€œfuerteâ€ con reglas simplificadas:  
- Longitud mÃ­nima: 8 caracteres.  
- Debe contener al menos una letra mayÃºscula.  
- Debe contener al menos una letra minÃºscula.  
- Debe contener al menos un dÃ­gito.  
No puedes usar ciclos, asÃ­ que asume que el usuario solo usarÃ¡ contraseÃ±as de mÃ¡ximo 4 caracteres distintos repetidos varias veces y haz comprobaciones manuales sobre los primeros caracteres con `charAt` y operadores lÃ³gicos (la idea es forzarte a pensar la lÃ³gica sin for).  
Si cumple las reglas (segÃºn tu lÃ³gica limitada), muestra: `ContraseÃ±a fuerte (segÃºn las reglas simplificadas).`  
Si no, muestra: `ContraseÃ±a dÃ©bil.`

**Entrada (ejemplo)**  
`Abcde123`

**Salida esperada (con tu lÃ³gica simplificada)**  
`ContraseÃ±a fuerte (segÃºn las reglas simplificadas).`

**codigo**

```java

public static void main(String[] args) {

public static void main(String[] args) {
Scanner sc = new Scanner(System.in);
    System.out.print("Ingrese la contraseÃ±a: ");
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
        System.out.println("ContraseÃ±a fuerte (segÃºn las reglas simplificadas).");
    } else {
        System.out.println("ContraseÃ±a dÃ©bil.");
    }
}

}


```
**salida real**

![](EjerciciosDifÃ­ciles/Imagen/Ejercicio7.png)

---

## Ejercicio 8: Simulador de atenciÃ³n mÃ©dica

**Enunciado**  
En una clÃ­nica se decide la prioridad de atenciÃ³n de un paciente segÃºn estos datos:  
- Edad (entero).  
- Â¿Es emergencia? (`true` o `false`, puedes leer `"si"`/`"no"`).  
- Â¿Tiene enfermedad crÃ³nica? (`true` o `false`).  

Reglas:  
- Si es emergencia, siempre es â€œPrioridad mÃ¡ximaâ€.  
- Si no es emergencia pero la edad es mayor o igual a 65 **o** tiene enfermedad crÃ³nica, es â€œPrioridad altaâ€.  
- En otro caso, â€œPrioridad normalâ€.  

Usa `if-else` y operadores lÃ³gicos `||` y `&&`.

**Entrada (ejemplo)**  
- Edad: `70`  
- Emergencia: `no`  
- Enfermedad crÃ³nica: `si`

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
            prioridad = "mÃ¡xiima";
        } else if(emergencia == false && edad >= 65 || enfermedad == true){
            prioridad = "alta";
        } else{
            prioridad = "normal";
        }

        System.out.println("Prioridad "+prioridad);

}


```
**salida real**

![](EjerciciosDifÃ­ciles/Imagen/Ejercicio8.png)

---

## Ejercicio 9: CÃ¡lculo de pago con mÃºltiples descuentos

**Enunciado**  
Una tienda ofrece los siguientes descuentos en la compra de un producto:  
- Si el precio base es mayor o igual a 1000, aplica 10% de descuento.  
- Si el cliente tiene membresÃ­a (`true`/`false`), aplica 5% adicional.  
- Si es dÃ­a especial (por ejemplo `"LUNES"` o `"VIERNES"`), aplica 3% adicional.  

Las condiciones se pueden combinar (el descuento total es la suma de los porcentajes).  
Pide: precio base (double), si tiene membresÃ­a (`"si"`/`"no"`), y el dÃ­a de la semana (`String` en mayÃºsculas).  
Calcula y muestra el **porcentaje total de descuento** y el **precio final a pagar**.

**Entrada (ejemplo)**  
- Precio base: `1500`  
- MembresÃ­a: `si`  
- DÃ­a: `LUNES`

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

        System.out.print("MembresÃ­a: ");
        String memebresiaString = sc.next();
        sc.nextLine();

        System.out.print("DÃ­a: ");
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

![](EjerciciosDifÃ­ciles/Imagen/Ejercicio9.png)


---

## Ejercicio 10: Elegible para crÃ©dito bancario

**Enunciado**  
Un banco decide si una persona es elegible para un crÃ©dito segÃºn estas reglas complejas:  
Pide:  
- Edad (entero)  
- Ingreso mensual (double)  
- Historial crediticio bueno (`true`/`false`)  
- Â¿Tiene otras deudas grandes? (`true`/`false`)  

Es elegible si:  
1. La edad estÃ¡ entre 18 y 65 inclusive.  
2. El ingreso mensual es mayor o igual a 15,000.  
3. Tiene historial crediticio bueno.  
4. Y **no** tiene otras deudas grandes.  

Extra: si no cumple pero se queda **cerca** (por ejemplo ingreso entre 12,000 y 14,999 y sin deudas grandes, con historial bueno y edad vÃ¡lida), muestra: `Puedes aplicar a revisiÃ³n manual.`  
En cualquier otro caso, muestra: `CrÃ©dito rechazado.`  

Usa combinaciones de `&&`, `||` y `!` en una o varias estructuras `if-else`.

**Entrada (ejemplo)**  
- Edad: `30`  
- Ingreso: `14000`  
- Historial bueno: `si`  
- Otras deudas grandes: `no`

**Salida esperada**  
`Puedes aplicar a revisiÃ³n manual.`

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
            System.out.println("CrÃ©dito aprobado");
        } else if (edadValida && ingreso >= 12000 && ingreso < 15000 && historialBueno && !tieneDeudas) {
            System.out.println("Puedes aplicar a revisiÃ³n manual");
        } else {
            System.out.println("CrÃ©dito rechazado");
        }

}


```
**salida real**

![](EjerciciosDifÃ­ciles/Imagen/Ejercicio10.png)
