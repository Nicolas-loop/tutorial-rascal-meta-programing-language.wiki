## Resumen

El archivo _Parser.rsc_ define las funciones públicas para invocar el parser del lenguaje, con el símbolo inicial Planning. Su propósito principal es proporcionar interfaces sencillas y reutilizables para parsear texto desde una cadena (str) o desde una ubicación (loc). La implementación actual permite comprobar que el parseador funciona correctamente y define dos funciones convenientes para su uso desde otros módulos. Para el uso de este archivo se importan los módulos Syntax y ParseTree, que contienen la gramática y utilidades necesarias para el parsing.

## Lógica del archivo

`public start[Planning] parsePlanning(str src, loc origin) = parse(#start[Planning], src, origin);`

Parsea una cadena teniendo en cuenta la ubicación origin y devuelve un árbol de parseo cuyo nodo raíz es de tipo Planning.

`public start[Planning] parsePlanning(loc origin) = parse(#start[Planning], origin);`

Parsea el contenido referenciado por origin (archivo u otra localización) y devuelve el árbol de parseo Planning.

## Soporta implementaciones para:

* Manejo de excepciones y captura de errores
* Pruebas unitarias con casos validos e invalidos, usando el framework de pruebas de Rascal.


## Errores comunes
* No comprobar la validez de la entrada antes del parsing.
* No contemplar como tratar los casos en los que la gramática puede ser ambigua.
* Mal manejo de errores.