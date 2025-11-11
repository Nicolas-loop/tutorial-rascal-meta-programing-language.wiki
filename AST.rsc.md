El archivo AST.rsc define la estructura de datos (AST) que representa el árbol sintáctico producido por la gramática del DSL TDSL (definida en Syntax.rsc). Cada regla de la gramática tiene su correspondiente tipo de dato inmutable de Rascal, lo que permite manipular el modelo de planificación de forma tipada y segura dentro de los módulos Plugin.rsc, Generator1.rsc y cualquier otro componente que necesite analizar o transformar los planes.

Parsing: El parser definido en Plugin.rsc transforma el texto del DSL en un valor de tipo Planning.

Generación: Generator1.rsc recorre la AST para producir salidas (archivos de texto, código, reportes).

data Planning = planning(set[PersonTasks] personList);
Representa el nodo raíz del árbol. Contiene un conjunto de PersonTasks llamado personList.

data PersonTasks = personTasks(str name, list[Task] tasks);
Modela una persona (name) y la lista de tareas que le corresponden.

data Task = task(Action action, int prio, list[Duration] duration);
Una tarea está compuesta por:

action – la acción concreta a realizar (Action).
prio – prioridad numérica.
duration – lista opcional de duraciones (puede estar vacía).
data Duration = duration(int dl, TimeUnit unit);
Define una duración como valor numérico (dl) y una unidad de tiempo (TimeUnit).

data Action =
    lunch(LunchAction lunchAction) |
    meeting(MeetingAction meetingAction) |
    paper(PaperAction paperAction) |
    payment(PaymentAction paymentAction);

Enumeración de las cuatro acciones soportadas por el DSL.

data LunchAction   = lunchAction(str location);
data MeetingAction = meetingAction(str topic);
data PaperAction   = paperAction(str report);
data PaymentAction = paymentAction(int amount);
Tipos auxiliares que guardan la información específica de cada acción.

data TimeUnit = minute(Minute minute) |
                hour(Hour hour) |
                day(Day day) |
                week(Week week);
Unidades de tiempo admitidas.

data Minute = minute();
data Hour   = hour();
data Day    = day();
data Week   = week();

Tipos vacíos sirven únicamente como marcadores de la unidad elegida.

Es posible Implementar conversiones a JSON/XML o a estructuras de datos externas.

También se pueden incluir pruebas automáticas que construyan manualmente instancias de Planning y verifiquen invariantes.

Errores comunes

Inconsistencias de unidades. Asignar duration(5, minute()) pero luego interpretar como horas en código de generación.

No manejar listas vacías. Recorrer tasks sin comprobar si está vacío, provocando errores de índice.

Olvidar actualizar la AST al cambiar la gramática. Modificar Syntax.rsc sin crear el correspondiente tipo en AST.rsc

