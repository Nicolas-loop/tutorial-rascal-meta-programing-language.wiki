# Resumen

El archivo _Generator1.rsc_ convierte el árbol de sintaxis (Planning) obtenido del parser del DSL TDSL en una representación textual legible. Define un tipo auxiliar GenTask para almacenar temporalmente la información de cada tarea. La función pública generator1 recorre el AST, llena esas colecciones y devuelve una cadena que resume todo el plan. Además, incluye el main que lee un archivo de ejemplo (spec1.tdsl), genera la salida y la escribe en generator1.txt. Parsea el archivo TDSL con parsePlanning. Llama a generator1 pasando el árbol resultante.

# Lógica del archivo

`data GenTask = genTask(str action = "", int prio = 0, str duration = "");`
`list[str] allPersons = [];   // lista de nombres de personas`
`list[GenTask] allPlans = []; // lista de tareas generadas`

* GenTask sirve como contenedor mutable.

* allPersons y allPlans se reinician al comienzo de cada llamada a generator1 para permitir generar varios archivos consecutivamente.

`void main() {`
  `cast = parsePlanning(|project://dsl/src/main/rascal/instance/spec1.tdsl|);`
  `rVal = generator1(cast);`
  `println(rVal);`
  `writeFile(|project://dsl/src/main/rascal/instance/output/generator1.txt|, rVal);`
`}`

* Lee el archivo de especificación TDSL.

* Invoca generator1 para obtener la representación textual.

* Imprime el resultado y lo guarda en generator1.txt.

`str generator1(cast) {`
  `ast = implode(cast);`
  `allPersons = [];`
  `allPlans   = [];`
  `generate(ast);`
  `rVal = "Info of the planning DepartmentABC 'All Persons: ' "`
         `+ (for (person <- allPersons) { "       " })`
         `+ "'All actions of tasks: '====== "`
         `+ (intercalate(" \n", [ "<plan.action> <plan.prio> <plan.duration>" | plan <- allPlans ]))`
         `+ "===== "`
         `+ "Other way of listing all tasks: "`
         `+ (intercalate(" ,\n", [ "<plan.action> <plan.prio>" | plan <- allPlans ]));`
  `return rVal;`
`}`

* implode transforma el valor parseado en el tipo Planning.

* generate recorre recursivamente el árbol y rellena allPersons y allPlans.

* Finalmente se construye una cadena que lista:

* * Todos los nombres de personas.

* * Todas las acciones con prioridad y duración (dos formatos diferentes).

`void generate(Planning planning) {`
  `for (personTask <- planning.personList) {`
    `generate(personTask);`
  `}`
`}`

`void generate(PersonTasks personTasks) {`
  `allPersons += "<personTasks.name>";`
  `for (task <- personTasks.tasks) {`
    `generate(task);`
  `}`
`}`

`void generate(Task task) {`
  `rVal = genTask(action = generateAction(task.action));`
  `rVal.prio = toInt("<task.prio>");`
  `for (dur <- task.duration) {`
    `rVal.duration = generateDuration(dur);`
  `}`
  `allPlans += rVal;`
`}`

* Cada nivel del árbol tiene su propia función generate.

* En Task se crea un GenTask, se asignan prioridad y duración y se añade a allPlans.

`str generateAction(Action action) { … }`
`str generateAction(LunchAction lunchAction)   { return "Lunch at location <lunchAction.location>"; }`
`str generateAction(MeetingAction meetingAction) { return "Meeting with topic <replaceAll(meetingAction.topic, "\"", "")>"; }`
`str generateAction(PaperAction paperAction)   { return "Paper for journal <paperAction.report>"; }`
`str generateAction(PaymentAction paymentAction){ return "Pay <paymentAction.amount> Euro"; }`

`str generateDuration(Duration dur) { return "with duration: <dur.dl> <generateDuration(dur.unit)>"; }`
`str generateDuration(TimeUnit timeUnit) {`
  `if (timeUnit.minute?) return "m";`
  `if (timeUnit.hour?)   return "h";`
  `if (timeUnit.day?)    return "d";`
  `if (timeUnit.week?)   return "w";`
  `return "Unknow time unit";`
`}`

* Cada variante de Action tiene su propia representación textual.

* Las unidades de tiempo se abreviaban a m, h, d o w.

# Implementaciones soportadas

* Modificar el formato de salida del archivo (Ej: JSON, CSV o Markdown)

* Soporte para múltiples archivos de salida.

* Validación de datos.

* Manejo de errores que devuelvan mensajes claros.

* Tests unitarios del framework de Rascal. 


# Errores comunes

* Ruta del proyecto incorrecta o archivo ausente.	

* El archivo TDSL contiene sintaxis no cubierta por Syntax.rsc.

* Falta import Implode; o import Parser.
