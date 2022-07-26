# Sesion 22 - Migración a Python
* Vincularse a este proyecto: https://classroom.github.com/a/8cU9INBY
* Descargar e instalar Pycharm Version Community
* Clonar el repo en su pc local
> Referencia de python: https://wiki.python.org/moin/BeginnersGuide

# Sesión 21 - Corrección parcial e introducción al manejo de excepciones

# Sesión 20 - Parcial

# Sesion 19 - Ejercicio práctico
[Ejercicio](https://github.com/lufe089/POO/blob/main/Ejercicios/Codificacion/HerenciaPolmorfismoEmpleados/ejercicioPolimorfismoHerenciaEmpleados.pdf)

# Sesión 18 - Presentación sobreescritura - repaso conceptos - ejercicio
* Resumen conceptos: clases abstractas, sobrecarga, sobreescritura
* Quiz
* Ejercicio:
**Entrega el 28 de marzo 11:55 pm**
Mejoras al ejercicio de figuras geométricas para:
>Escoja otro equipo con el que quiera compartir el código. Use el código del otro equipo y sobre ese código haga las siguientes modificaciones:
* Declarar figura geométrica como una clase abstracta. Identifique cuales métodos deberían ser virtuales puros
* Usar sobrecarga: agregue un nuevo método que use permita dibujar la figura para que reciba un color. Use ese color para pintar la figura geométrica. Piense en una estrategia para evitar duplicidad de código 
* Agregar un nuevo tipo de Figura geométrica: ejm paralelogramo, trapecio, triangulo rectangulo, etc. Probar que funcione
* Verifique la calidad del código y corrija los errores. En Clion code->inspect code
* Suba ese código a su repositorio y suba el link a brightspace ( Uno por equipo)

**Nota** Puede hacer mejoras en el código que tomó de referencia del otro equipo como por ejemplo mejorar nombre de variables y de métodos, pero no puede hacer cambios en la lógica del programa que ya existe, debe respetar el diseño e implementación que hicieron sus compañeros



# Sesión 17 - Revisión ejercicio práctico - conceptos: sobreescritura, sobrecarga y clases abstractas

## Requerimientos funcionales 
En grupos de máximo 4 personas consultar y explicar los siguientes conceptos:
* **Grupo 1 , Grupo 2 y Grupo 3:** Sobreescritura
* **Grupo 4, Grupo 5, Grupo 6:** Sobrecarga
* **Grupo 7, Grupo 8, Grupo 9:** Clases abstractas

Para cada concepto debe explicar:
* Qué es
* Cuáles son sus características principales
* Cuándo es útil
* Dar un ejemplo que no sea código
* Mostrar un ejemplo que sí sea código. 

## Requerimientos no funcionales
* Tienen 60 minutos en total de preparación
* Cada grupo tiene 8 minutos para presentar los conceptos
* Deben usar Minecraft para preparar la presentación


# Sesión 16 - Ejercicio práctico de herencia y polimorfismo:
Ruta ejercicio: https://github.com/lufe089/POO/tree/main/Ejercicios/Codificacion/HerenciaPolimorfismoFigGeometricas
Elaboraci'on de diseño y codigo fuente ejercicio de Figuras geométricas: cuadrado, réctangulo  y círculo que usa herencia y polimorfismo. 

# Sesión 15 - Herencia y poliformismo

# Sesión 14 - Sustentaciones proyectos y elaboración taller de debugger

# Sesión 13- Entorno de Clion - Cmake y uso de debugger

# Sesión 12 - Avances de proyecto

# Sesion 11 - Repaso GIT y Github  && Containers - Listas, sets, mapas, vectors
## Objetivos: 
* Resumir los aspectos más importantes de Git y Github
* Identificar los diferentes contenedores que existen implementados en C++
* Reconocer las diferencias, ventajas y desventajas que tienen los contenedores existentes en C++
* Usar contenedores en un caso práctico: recorrer elementos, agregar elementos, eliminar elementos

## Fuente de consulta
- Containers en C++: vectors, sets, lists, maps. https://en.cppreference.com/w/cpp/container - https://www.geeksforgeeks.org/containers-cpp-stl/ 
Objetos que sirven para agrupar otros objetos. Proveen métodos para almacenar y manipular objetos con operaciones de inserción, eliminación y consulta de los elementos.  

- Info sobre iteradores: 
   * https://www.geeksforgeeks.org/iterators-c-stl/
   * https://www.youtube.com/watch?v=SgcHcbQ0RCQ

## Temas
- Git y Github, diferencias: add, commit, push, pull
- Qué son los contenedores
- Tipos de contenedores  
  * Contenedores secuenciales: array, vector, forward list,  deque, list. 
  * Contenedores asociativos: set, map, multiset, multimap
  * Contenedores No ordenados: unnordered_set, unordered_map, unordered_multiset, unordered_mutimap
  * Adaptadores : stack, queue, priority_queue
- Iteradores:
- Agregar | eliminar | buscar elementos en una colección - métodos públicos comunes para esta actividad

### Entregables - avances proyecto clase 3 de marzo del 2022 
**UML y que las clases esten creadas (.h) y .cpp ( esqueletos),  y proyecto subido en github**

#### **Entregable -- NO lo asigné**. 
[  Trabajo en grupos - parejas]
Mapa conceptual que resuma:
* Qué son los contenedores
* Tipos de contenedores
* Características más importantes de cada contenedor:
  * Cuando se recomienda
  * Limitaciones
  * Complejidad.


# Sesión 10 -  Relaciones de muchos a muchos
- Repaso, qué son los constructores, para qué sirven. Ejemplo de constructor con parámetros y sin parámetros.
- Repaso tipos de relaciones: asociación y dependencia
- Repaso relaciones de uno a uno
- Repaso relaciones de uno a muchos
- Caso relaciones de muchos a muchos -> definición de clase intermedia para resolver las relaciones
- Ejemplo: caso estudiantes, profesores. caso propietarios y propiedades. 
- Codificación del ejemplo de propietarios y propiedades. Ajuste de UML-> HOja 4. https://drive.google.com/file/d/1uKyTly6pnvLsX4TSfNTthTUHIbtDNFkw/view?usp=sharing
- Código fuente. Por subir


-- Relaciones de muchos a muchos. ¿Cómo modelarlas?

# Sesión 9 - Tema Constructores
- Revisión implementación método para calcular el cobro de la administración - Ejercicio Niza
- Constructores: qué son, para qué sirven y tipos
   - Reglas básicas de los constructores: Publicos y sin retorno
   - Se pueden tener tantos constructores con parámetros como se necesite
   - El constructor es el método que se llama cuando se crea un objeto
   - Si se crean constructores con paraémtros entonces se debe añadir un constructor por defecto ( al menos en C++)


# Sesión 8 - Tema. Práctica de conceptos. Clases, atributos, métodos y paso de mensajes entre objetos
- Revisión de código fuente de compañeros. TIPS.  Aprovechar las relaciones entre las clases para navegar entre los métodos
- Ejercicio Torres de Niza parte 3 - enuncido disponible aquí: https://github.com/lufe089/POO/blob/main/Ejercicios/Diseño/3.%20EjercicioNiza%20-operaciones%20sobre%20torres%20de%20Niza%20-%20adición%20de%20clases.docx. Subir comprimido a brightspace antes el sábado 19 de febrero 8 am
- Tarea ejercicio Git y Github - Disponible aquí:  https://github.com/lufe089/POO/blob/main/Ejercicios/IngSoft/TareaGit.pdf. Fecha de entrega Jueves 24 de febrero del 2022 - Carga de link en brightspace


# Sesión 7 -Tema. Relaciones de asociación, agregación  - Paso de mensajes entre objetos
- Relaciones de asociación y agregación
- Clase Vector en C++
- LLamado entre métodos de las clases. 

>### *Tarea*
* > Completar los métodos de administración para: `mostrarPropietariosParqueadero` y `contarPropietariosParqueadero` . Subir .zip en link habilitado en BrightSpace 
El código fuente de referencia esta disponible aquí: https://github.com/lufe089/POO/tree/main/Ejercicios/Codificacion/TorresNiza/2.%20Torres_de_NIZA
El diagrama UML de referencia esta disponible en esta misma carpeta 
EN panopto (sesión 7) estan subidos los videos de apoyo:
    * SESION 7a - Relaciones de asociación y agregación - Explica en el UML las relaciones
    * SESION 7b - mostrarPropietario,  mostrarPropiedad, refactor Administracion. Introducción a la clase Vector de C++
    * SESION 7C - MostrarPropietariosConParqueadero --SOLUCIÓN PARTE DE LA TAREA. Mirélo solo si tiene dudas pero intente hacer la tarea por su cuenta primero

# Sesión 6 - Tema. Compilación de múltiples archivos e instanciación de objetos
- Resolución dudas: 
    * importancia y diferencia de archivos .h y .cpp
    * Uso de operador this para diferenciar variables de instancia de variables locales y recomendaciones de uso 
- Revisión código compañeros:
   * Codificación de sets. 
   * Codificación de gets
   * Sugerencias para revisar consitencia en nombres de variables y evitar pedir datos desde las clases diferentes a la "vista"
   * Instanciación de objetos
- Uso de guardas en los .h para evitar redefinición de métodos. 
- Instrucciones de compilación de múltiples archivos .cpp para generar ejecutables. Diferencias entre el flag -c y el flag -o en las instrucciones de compilación. 
- Explicación de qué es un archivo makefile y cómo crear uno

>### *Tarea*
* >Configurar make para ejecutarlo (video en panotpo)
* >Elaborar el makerfile del proyecto (Explicacion sobre los makefiles en panopto sesión 6)
* >Ejecutar el makefile para verificar que no hayan errores de compilación
* >Ejecutar el archivo resultante. Como lo llevamos hasta al momento va a ejecutar la información del main elaborado en la sesión 5
* >CREAR CUENTA EN GITHUB

# Sesión 5 - familiariadad con la codificación en C++
## Diseño orientado a objetos 
* Lectura versión 2 enunciado torres de Niza. [Disponible aquí](https://github.com/lufe089/POO/blob/main/Ejercicios/Diseño/2.%20EjercicioNiza%20-%20instanciar%20objetos%20y%20mostrar%20información.docx)
* Diseño prelimnar e independiente en UML del diagrama de clases que pide el enunciado
* Socialización del diagrama. Ejemplo de uno de los diagramas creados en la página dos [siguiendo este enlace](https://drive.google.com/file/d/1MJtNlZod5iyTt1J83lBrNEWZ-F7lJlFX/view)
* Refuerzo reglas para definir diagramas de clases. 

       * Clases: Inicial en mayúscula, singular.
       * Atributos: nombre, tipo de dato. Nombre en minúscula formato camelCase
       * Métodos. verbo+ sustantivo. 
* Noción de encapsulamiento. Modificadores de acceso: público | privado. Público: por lo general métodos. Privado: atributos de la clase, algunas veces métodos.  En UML `+` representa público y `-` privado 

## Codificación 
### Familiariadad con C++
* Familiariadad con visual studio code 
* Creación de archivo main
* Instrucciones para imprimir y leer de consola
* Uso de librería iostream, uso de la palabra clave `using` para incluir métodos específicos para leer | imprimir | usar cadenas
* Instrucción de compilación UN SOLO ARCHIVO en C++
* Ejecución de código. [Código disponible aquí](https://github.com/lufe089/POO/tree/main/Ejercicios/Codificacion/TorresNiza/0.%20TorresNizaNivel0)

### Codificación de las clases 
* Explicación de sintaxis para definir clases en C++. Declaración en archivo .h: palabras clave, private, public, ubicación de puntos y comas
* Reglas para implementar los métodos definidos en los archivos .cpp correspondientes
* Trabajo independiente: creación de clases, declaración de métodos e implementación de método set para las clases Propietario y Propiedad.
* Creación de función en el main para instanciar objetos: explicación de cómo instanciar objetos, asignarle los valores usando los métodos set. Caso propietario y caso propiedad. 

>### *Tarea*
* >Crear las clases .h y .cpp para las clases `Propietario, Propiedad, Administracion y Main`
* >Implementar en `Propietario y Propiedad` los métodos set
* >Crear en el main cuatro objetos de tipo propietario y cuatro objetos de tipo propiedad. Asignarle los valores definidos en el enunciado. 


# Sesión 4
* Ejercicio diseño - Torres de Niza. Identificación de clases, atributos, métodos [Documento aquí](https://github.com/lufe089/POO/blob/main/Ejercicios/Diseño/1.PracticaIdentificacionClasesObjetos.docx)
* Familiaridad con diagramas de clase UML:  reconocer los elementos de un diagrama de clase 

# Sesión 3
* Elementos de una clase:  atributos y métodos
* Repaso de todos los conceptos fundamentales de POO. Clase, objetos, atributos y métodos -- ejercicio Minecraft 


# Sesión 2 
* Familiaridad con:  programación estructurada vs programación orientada a objetos. 
* Familiaridad conceptos introductorios: clase | objeto  


## Actividades
* ¿Qué es la programación orientada a objetos?, ¿Por qué surgió?, ¿En qué año surgió? , Explicación de al menos dos palabras nuevos. Trabajo en Parejas y luego plenaria grupal 
* Explicación profesora de los temas a ver
* Presentación de tarea "Ensayo" [Descripción](https://github.com/lufe089/POO/blob/main/Ejercicios/Escritura/EnunciadoEnsayo.pdf)

# Sesión 1
Introducción al curso - presentación profesor y compañeros - resolución de dudas
