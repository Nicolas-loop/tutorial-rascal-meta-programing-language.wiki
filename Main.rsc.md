**Este archivo corresponde a la función main estándar de java** 

Rascal esta basado en java. Por lo cual, hereda varias de sus características. En este caso, la función Main es una de ellas. Ahora bien, para este caso solo se deja el esqueleto en el archivo. En este sentido, este archivo no cumple una funcionalidad relevante por ahora.

## Esqueleto 

```java
import IO;

int main(int testArgument=0) {
    println("argument: <testArgument>");
    return testArgument;
}
```


## Implementaciones soportadas

Como cualquier otra función main, esta pensada para que idealmente se centralice la ejecución general del proyecto. Aún así, algunas adiciones comunes son:

* Añadir otras funciones auxiliares o centralizar la ejecución de todo el proyecto en una única función Main. 

* Extender su funcionalidad para llamar parsing, generación.

* Leer y escribir archivos o entradas y salidas en consola. 

* Manejo de rutas y comprobación de archivos.

* Capturar y reportar errores con mensajes sobre el error. 

* Pruebas unitarias implementadas con el framework de Rascal (No visto en el curso).



# Errores comunes

* No comprobar la presencia de archivos o rutas.

* Valores fuera de rango o tipo incorrecto para testArgument.

* Integración con otros módulos que lancen excepciones.
