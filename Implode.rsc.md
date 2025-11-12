# Resumen

El archivo _Implode.rsc_ ofrece una función que transforma el árbol de análisis (Tree) devuelto por el parser del DSL TDSL en el tipo de dato estructurado Planning definido en AST.rsc. Además, proporciona una utilidad para cargar directamente un archivo TDSL desde una ubicación (loc) y obtener el árbol tipado en una sola llamada.

# Lógica del archivo

`implode(Tree pt)	Planning`	

Recibe un árbol de parseo genérico (pt) y lo “implode” (colapsa) a la estructura tipada Planning usando la regla de producción #Planning definida en Syntax.rsc.

`load(loc l)	Planning`
	
Lee el archivo ubicado en l, lo parsea con parsePlanning y, a continuación, lo implode a Planning.


`public Planning implode(Tree pt) = implode(#Planning, pt);`
`public Planning load(loc l) = implode(#Planning, parsePlanning(l));`

* implode(#Planning, pt) es la función genérica de Rascal que, a partir de una regla de la gramática (#Planning), convierte un árbol de parseo en el tipo de dato correspondiente (Planning).

* parsePlanning(l) proviene del módulo Parser y devuelve un Tree a partir del contenido del archivo indicado por l.

# Implementaciones soportadas

* Manejo de errores y devolver mensajes claros.

* Pruebas unitarias usando el framework de pruebas de Rascal


# Errores comunes

* Se pasa una ruta que no existe o a una ubicación fuera del proyecto.

* Olvidar importar Parser o Syntax.

* Confusión entre Tree y Planning	Tratar un Planning como si fuera todavía un Tree y pasarlo nuevamente a implode.	
