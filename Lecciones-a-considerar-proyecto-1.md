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

## Lecciones a aprender
### Codificación
* Los mapas no ordenados NO requieren recorrerse para buscar un elemento, esa es parte de la idea de tener un mapa

![image](https://user-images.githubusercontent.com/7156715/158272429-720bad09-3188-4c93-a76a-6268b7a607fb.png)


* NO es necesario hacer gets y sets de todos los atributos, esto se puede hacer bajo demanda
* Es mejor hacer cambios en el diseño que cambios en la codificación cuando el diseño ya se ha hecho
* PropietarioPorMascota servía para resolver la relación de muchos a muchos.... Agrupaba ambos conceptos

### Informar al usuario y validaciones
**_Pensar en el flujo básico y en el flujo de excepción_**
* Es importante informar al usuario cuando se elimina y modifica algún elemento en el sistema
* Es importante validar que los datos existan cuando se deben hacer asociaciones entre clases. Por ejemplo entre la mascota y el propietario
* No es buena idea manejar los status como cadenas. Es propenso a errores. Los enteros son mejores pero son difíciles de mantener
* Los constructores con parámetros NO necesitan recibir todos los parámetros, si hay valores que no son importantes para el problema o que no dependen del usuario entonces NO se incluyen en los parámetros el constructor

### Organización del código
* Constructor con parámetros
* Constructor sin parámetros
* Métodos importantes
* Gets/sets