Resumen
El archivo Parser.rsc define las funciones públicas para invocar el parser del lenguaje que expone el símbolo inicial Planning. Su propósito principal es proporcionar interfaces sencillas y reutilizables para parsear texto desde una cadena (str) o desde una ubicación (loc). La implementación actual permite comprobar que el parseador funciona correctamente y expone dos funciones convenientes para su uso desde otros módulos.
 Para esto se importan los módulos Syntax y ParseTree, que contienen la gramática y utilidades necesarias para el parsing.

public start[Planning] parsePlanning(str src, loc origin) = parse(#start[Planning], src, origin);
Parsea una cadena teniendo en cuenta la ubicación origin (por ejemplo un loc que representa el archivo fuente) y devuelve un árbol de parseo cuyo nodo raíz es de tipo Planning.

public start[Planning] parsePlanning(loc origin) = parse(#start[Planning], origin);
Parsea el contenido referenciado por origin (archivo u otra localización) y devuelve el árbol de parseo Planning.


Es posible extender la funcionalidad de este archivo para manejo de excepciones capturando errores de parseo.

Las pruebas unitarias que invoquen parsePlanning con casos válidos e inválidos usando el framework de pruebas de Rascal son compatibles con este archivo

Errores comunes
No comprobar la validez de la entrada antes del parsing. Siempre validar o capturar errores y devolver información clara.
Asumir que la gramática siempre es unívoca: si la gramática puede ser ambigua, contemplar cómo tratar la ambigüedad (elegir una rama o reportar).