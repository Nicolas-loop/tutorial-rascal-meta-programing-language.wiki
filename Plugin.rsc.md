## Resumen

El archivo _Plugin.rsc_ define y registra los services que amplían el lenguaje TDSL (un DSL de texto) dentro del entorno de Rascal. Genera automáticamente un archivo de salida a partir de un nodo raíz Planning. El módulo importa los componentes necesarios para el parsing (ParseTree), relaciones (Relation) y la lógica de generación (Generator1).


## Lógica del archivo

`set[LanguageService] contribs() = {`
  `parser(start[Planning] (str program, loc src) {`
    `return parse(#start[Planning], program, src);`
  `}),`

  `lenses(rel[loc src, Command lens] (start[Planning] p) {`
    `return { <p.src, gen1(p.top, title="Generate text file")> };`
  `}),`

  `executor(exec)`
`};`

* parser – Convierte una cadena (program) y su ubicación (src) en un árbol de sintaxis Planning.
* lenses – Asocia la posición del código fuente con el comando gen1.
* executor – Declara que la función exec será la encargada de ejecutar los comandos registrados.

`value exec(gen1(Planning p)) {`
  `rVal       = generator1(p);`
  `outputFile = |project://dsl/src/main/rascal/instance/output/generator1.txt|;`
  `writeFile(outputFile, rVal);`
  `edit(outputFile);`
  `return ("result": true);`
`}`

Implementa la lógica del comando: llama a generator1(p) (definido en Generator1.rsc), escribe el resultado en generator1.txt, devuelve un mapa con la clave "result" indicando éxito.

`void main() {`
  `registerLanguage(tdslLang);`
`}`

Registra el lenguaje tdslLang para que se reconozca al iniciar.

## Implementaciones soportadas

* Extender gen1 con atributos opcionales (ruta de salida, formato, flags).

* Añadir validaciones antes de llamar a generator1

* Capturar excepciones y devolver mensajes de error claros.

* Pruebas unitarias del framework de pruebas de Rascal.


## Errores comunes

* La carpeta output/ no existe o la ruta del proyecto está mal configurada. Verificar que la estructura src/main/rascal/instance/output/ exista; crearla si es necesario.

* El texto de entrada no respeta la gramática start[Planning]. Validar el modelo antes de parsear.

* Olvidar el import Generator1; o errores de compilación en Generator1.rsc.

* Cambios en la gramática no se reflejan.	El proyecto no se recompiló después de modificar Syntax.rsc.