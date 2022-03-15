## Resultados de aprendizaje a alcanzar en este cohorte

1. * Identificar las clases, atributos y métodos relevantes para modelar la solución de un problema
1. * Modelar las relaciones entre las clases
1. * Elaborar un diagrama UML que contenga clases, atributos, métodos y relaciones 
1. * Comunicar clases entre ellas por medio de métodos. 
1. * Diseñar un proyecto orientado a objetos
1. * Implementar las clases en un lenguaje de programación para crear un programa funcional 
1. * Usar contenedores diferentes al arreglo para almacenar, consultar y eliminar información
1. * Diferenciar las propiedades de las clases contenedoras para determinar cuándo es conveniente usar cada una de ellas
1. * Comunicar información de forma escrita 


## Recap sobre mapas ordenados y no ordenados
* Los mapas no ordenados NO requieren recorrerse para buscar un elemento, esa es parte de la idea de tener un mapa
![image](https://user-images.githubusercontent.com/7156715/158272429-720bad09-3188-4c93-a76a-6268b7a607fb.png)
*  Para insertar elementos en un mapa hay dos opciones: los corchetes y el método insert
   ![image](https://user-images.githubusercontent.com/7156715/158482425-df356144-4de8-4f06-a0a0-24ab14fb8289.png)

## Lecciones a aprender
* No es necesario que el constructor con parámetros reciba todos los parámetros.  Por ejemplo en el siguiente código
quedaría mejor si no recibe la fecha de defunción ni el status. El status por defecto podría asignarse como vivo y la fecha por defecto podría estar vacía
![image](https://user-images.githubusercontent.com/7156715/158479038-50d97635-f050-4227-8042-c35c5f4df1c5.png)

* Es muy importante que el nombre de las variables sea claro. En este caso los nombres de los parámetros de entrada podrían mejorarsen
![image](https://user-images.githubusercontent.com/7156715/158479739-b8bb8bdc-28bf-45c2-8f03-50ce242466fc.png)

* NO es necesario hacer gets y sets de todos los atributos, esto se puede hacer bajo demanda
Por ejemplo, no se necesita un setId porque el Id es algo que no se podría cambiar `void setId(int idP);`

* Es mejor hacer cambios en el diseño que cambios en la codificación cuando el diseño ya se ha hecho

* Las cadenas con espacios en C++ no se pueden leer con `cout `. En su lugar se debe usar la instrucción `getLine`
![image](https://user-images.githubusercontent.com/7156715/158483474-936d695d-99fb-416a-b441-eed25095d590.png)


* PropietarioPorMascota servía para resolver la relación de muchos a muchos.... Agrupaba ambos conceptos

### Informar al usuario y validaciones
**_Pensar en el flujo básico y en el flujo de excepción_**
* Es importante informar al usuario cuando se elimina y modifica algún elemento en el sistema
* Es importante validar que los datos existan cuando se deben hacer asociaciones entre clases. Por ejemplo entre la mascota y el propietario
* No es buena idea manejar los status como cadenas. Es propenso a errores. Los enteros son mejores pero son difíciles de mantener
* Los constructores con parámetros NO necesitan recibir todos los parámetros, si hay valores que no son importantes para el problema o que no dependen del usuario entonces NO se incluyen en los parámetros el constructor
* Siempre se le debe contar al usuario lo que se está haciendo. Por ejemplo si eliminaron un elemento se le debe informar al usuario, si no se pudo eliminar también. 

### Organización del código
* Constructor con parámetros
* Constructor sin parámetros
* Métodos importantes
* Gets/sets