El archivo Syntax.rsc contiene la definición completa de la gramática del DSL que modela planes de personas y sus tareas. La gramática está escrita en la sintaxis de Rascal y combina reglas léxicas (lexical), palabras reservadas (keyword) y reglas sintácticas (syntax). Su finalidad es proveer un parser fiable que convierta textos escritos en el DSL en un árbol de sintaxis (Planning) que luego pueden ser procesados por los módulos Plugin.rsc y Generator1.rsc.


layout Layout = WhitespaceAndComment* !>> [\ \t\n\r#];
lexical WhitespaceAndComment = [\ \t\n\r] |
                               @category="Comment" "#" ![\n]* $;
Layout ignora espacios, tabulaciones, saltos de línea y comentarios que empiezan con #.
Los comentarios se tratan como tokens de categoría Comment y se descartan durante el parsing.

start syntax Planning = planning: PersonTasks+ personList ;
El símbolo raíz es Planning.
Un plan consiste en una o más secuencias PersonTasks seguidas de una lista de personas (personList).

syntax PersonTasks = personTasks: 'Person' ID name Task+ tasks ;
syntax Task        = task: 'Task' Action action 'priority' ':' INT prio Duration? duration ;
syntax Duration    = duration: 'duration' ':' INT dl TimeUnit unit ;
Cada bloque PersonTasks declara una persona (ID) y una lista de tareas.
Cada Task tiene una acción (Action), una prioridad (INT) y opcionalmente una duración (Duration).
Duration especifica un número entero y una unidad de tiempo (TimeUnit).

Acciones posibles
syntax Action = lunch:    LunchAction    lunchAction
               | meeting: MeetingAction meetingAction
               | paper:   PaperAction   paperAction
               | payment: PaymentAction paymentAction ;
LunchAction – Lunch ID location (persona y lugar).
MeetingAction – Meeting STRING topic (tema de la reunión).
PaperAction – Report ID report (identificador del informe).
PaymentAction – Pay INT amount euro (cantidad a pagar en euros).

Unidades de tiempo
syntax TimeUnit = minute: Minute minute
                | hour:   Hour hour
                | day:    Day day
                | week:   Week week ;
syntax Minute   = minute: 'min' ;
syntax Hour     = hour:   'hour' ;
syntax Day      = day:    'day' ;
syntax Week     = week:'week' ;
Define las unidades admitidas para la duración de una tarea.

Tokens
lexical INT    = ([-0-9][0-9]* !>> [0-9]);
lexical STRING = """ !["\n]* """;
lexical ID     = ([a-zA-Z/.-][a-zA-Z0-9_/.\]* !>> [a-zA-Z0-9_/.\]) Reserved;
INT – números enteros (positivos o negativos).
STRING – cadenas entre comillas triples.
ID – identificadores alfanuméricos que pueden contener / . - _.
Si un ID coincide con una palabra reservada, se clasifica como Reserved.

Palabras reservadas
keyword Reserved = "Person" | "Task" | "priority" | "duration" |
                   "Lunch" | "Meeting" | "Report" |
                   "Pay" | "euro" |
                   "min" | "hour" | "day" | "week" | ":";
Estas palabras no pueden usarse como identificadores libres.

Posibles extensiones
Soporte de comentarios multilínea	Definir un token /* … */ y agregarlo al Layout.	Mejora la legibilidad de documentos largos.
Validación semántica	Añadir reglas que impidan prioridades fuera de un rango (p. ej. 1‑5) o que verifiquen que los IDs sean únicos.	Detecta errores lógicos antes de la generación de código.
Exportación a otros formatos	Generar una regla que produzca JSON o XML directamente desde el árbol Planning.	Facilita la interoperabilidad con otras herramientas.
Pruebas automáticas	Crear casos de prueba con el framework de pruebas de Rascal que cubran cada regla sintáctica y léxica.	Garantiza que cambios futuros no introduzcan ambigüedades.

Errores comunes

Texto que no sigue la gramática. Utilizar el parser de Plugin.rsc para validar paso a paso.
Identificador usa una palabra reservada. Escoger nombres diferentes o envolverlos en comillas si se necesita.