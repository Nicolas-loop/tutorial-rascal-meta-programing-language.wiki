**Este archivo revisa si el texto dado es acorde a las reglas del lenguaje**

Esencialmente, una vez el parser realiza el análisis del texto devuelve el arbol de parseo en caso de que se cumplan las reglas del lenguaje o un mensaje de error mostrando que parte del texto no cumple con la sintaxis. Cabe recordar que es necesario importar el modulo Syntax, puesto que esta es la fuente de las reglas que el parser revisa. Ahora bien, para la implementación detallada del mismo hacemos uso en esta ocasión del modulo ParseTree.

## Arbol de parseo

Un árbol de parseo es una representación detallada de la estructura de un programa. En este caso, solo considera los elementos importantes para el lenguaje.





## Errores comunes
* No comprobar la validez de la entrada antes del parsing.
* No contemplar como tratar los casos en los que la gramática puede ser ambigua.
* Mal manejo de errores.