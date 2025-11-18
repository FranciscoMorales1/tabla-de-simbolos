

## 📝 `README.md`

````markdown
# MiniPython EDTS Compiler

## 1. Descripción general

Este proyecto implementa un **pequeño compilador / intérprete para un subconjunto de Python (MiniPython)** usando una **Especificación Dirigida por la Sintaxis (EDTS)**.

El sistema realiza el flujo clásico de un compilador:

1. **Análisis léxico** (lexer manual con expresiones regulares).
2. **Análisis sintáctico** (parser descendente recursivo sobre una gramática tipo LL).
3. **Construcción de AST** (árbol sintáctico abstracto).
4. **Generación de código intermedio** en **tres direcciones (Three Address Code, TAC)**.
5. **Manejo de tabla de símbolos** para las variables declaradas.
6. **Visualización del AST** mediante un *pretty printer* en consola.

El compilador trabaja en modo **interactivo (REPL)**: el usuario escribe una sentencia por línea y el sistema:

- tokeniza,
- parsea,
- construye el AST,
- genera el código de tres direcciones,
- actualiza la tabla de símbolos
- y muestra todo en pantalla.

---

## 2. Alcance del lenguaje (MiniPython)

El lenguaje soportado es un **subconjunto de Python**, con las siguientes construcciones:

### Expresiones aritméticas

- Números enteros: `3`, `10`, `42`, etc.
- Identificadores: `x`, `y`, `variable1`, etc.
- Operadores binarios: `+`, `-`, `*`, `/` (en la implementación del proyecto se usan principalmente `+`, `-`, `*`).
- Operador unario: `-` (negativo) y `+` (unario positivo).
- Paréntesis para agrupar: `(x + y) * 4`, `-(x + 3)`, etc.

### Asignaciones

Forma general:

```text
IDENT = expresión
````

Ejemplos:

```text
x = 3
y = x + 5
z = (x + y) * 4
w = z - x * (y + 1)
```

### Print

Se soporta una instrucción tipo `print` al estilo de Python 2 / sintaxis simplificada:

```text
print x
print (x + 5)
```

### No soporta (intencionadamente)

Para efectos de la EDTS, **NO** se incluyen:

* `if`, `while`, `for`, `def`, `class`, etc.
* Listas, diccionarios, tuplas: `[]`, `{}`, `,`.
* Asignaciones múltiples: `x, y = 1, 2`
* Asignaciones compuestas: `x += 5`
* Operadores de comparación: `>`, `<`, `==`, etc.

Cuando el usuario intenta escribir estas construcciones, el compilador responde con errores léxicos o sintácticos claros.

---

## 3. Arquitectura del compilador (EDTS)

El compilador sigue el flujo:

1. **Lexer** (`lexer/lexer.py`)

   * Usa una lista de expresiones regulares para reconocer:

     * `NUMBER`, `NAME`, `PLUS`, `MINUS`, `TIMES`, `DIV`, `ASSIGN`, `LPAREN`, `RPAREN`, `NEWLINE`, `SKIP`.
   * Identifica la palabra reservada `print`.
   * Genera una lista de tokens terminada en `ENDMARKER`.
   * Ante un carácter no reconocido, lanza un error:
     `Token inválido: <carácter>`

2. **Parser** (`parser/parser.py`)

   * Implementa un **parser descendente recursivo** basado en una gramática tipo LL para MiniPython.
   * Construye un **AST** con nodos como:

     * `AssignNode`, `PrintNode`, `BinOpNode`, `UnaryOpNode`, `IdNode`, `NumNode`, etc.
   * Maneja errores sintácticos con mensajes como:

     * `Átomo inválido`
     * `Se esperaba ASSIGN, se encontró ...`
     * `Se esperaba RPAREN, se encontró NEWLINE`
     * `Sentencia inválida`

3. **Árbol Sintáctico Abstracto (AST)** (`ast/ast_nodes.py`)

   * Define las clases de nodos:

     * `AssignNode(id, expr)`
     * `PrintNode(expr)`
     * `BinOpNode(op, left, right)`
     * `UnaryOpNode(op, expr)`
     * `IdNode(name)`
     * `NumNode(value)`
   * Representa la estructura lógica de la sentencia sin detalles de sintaxis superficial (paréntesis, etc.).

4. **Pretty printer del AST** (`ast/pretty_printer.py`)

   * Recorre el AST y lo muestra en forma jerárquica:
   * Ejemplo:

     ```text
     AST generado:
     └── AssignNode('z')
         ├── str
         └── BinOpNode(op='*')
             ├── BinOpNode(op='+')
             │   ├── IdNode
             │   └── IdNode
             └── NumNode(4)
     ```

5. **Código de tres direcciones (TAC)** (`ir/three_address_code.py`)

   * Función principal: `gen(ast)`
     Retorna una tupla `(code, place)` donde:

     * `code` es una lista de instrucciones en 3 direcciones.
     * `place` es el último resultado temporal o destino.

   * Formato de instrucción TAC:

     ```text
     (operación, arg1, arg2, destino)
     ```

   * Ejemplo: expresión `z = x + y`:

     ```text
     ('+', 'x', 'y', 't1')
     ('=', 't1', '-', 'z')
     ```

   * `uminus` se usa para el operador unario `-`:

     ```text
     ('uminus', 't9', '-', 't10')
     ('=', 't10', '-', 'x')
     ```

6. **Tabla de símbolos** (`parser/parser.py`)

   * Se mantiene una tabla global `symbol_table` donde se registran las variables vistas en asignaciones.
   * En este proyecto, se almacena al menos:

     * El nombre de la variable.
     * Un tipo genérico (por ejemplo, `'UNKNOWN'`), suficiente para ilustrar el concepto de tabla de símbolos.

---

## 4. Estructura del proyecto

```text
EDTS PYTHON/
├── main.py
├── ast/
│   ├── ast_nodes.py
│   └── pretty_printer.py
├── edts/
│   ├── edts_description.md
│   └── symbol_table.md
├── gramatica/
│   └── mini_python_grammar.txt
├── ir/
│   └── three_address_code.py
├── lexer/
│   ├── lexer.py
│   └── __pycache__/ ...
└── parser/
    ├── parser.py
    └── __pycache__/ ...
```

* `main.py`: punto de entrada. Implementa el REPL e integra lexer, parser, AST, TAC y tabla de símbolos.
* `ast/`: definición de nodos y pretty-printer.
* `edts/`: documentación de diseño de la EDTS y tabla de símbolos.
* `gramatica/`: gramática base usada como referencia.
* `ir/`: generación de código intermedio (three-address code).
* `lexer/`: analizador léxico.
* `parser/`: analizador sintáctico + tabla de símbolos.

---

## 5. Requisitos

* **Python 3.x** (se probó con versiones modernas de Python 3).
* No se requieren librerías externas; todo está implementado con la librería estándar (`re`, etc.).

---

## 6. Ejecución

Dentro de la carpeta del proyecto:

```bash
python main.py
```

La consola mostrará:

```text
=== MiniPython EDTS Compiler ===
Escribe una sentencia por línea.
Escribe 'exit' para terminar.
```

A partir de ahí, se puede escribir una sentencia por línea.
Para salir, escribir:

```text
exit
```

---

## 7. Ejemplos de sentencias aceptadas (sin error)

### 7.1. Asignaciones simples

Entrada:

```text
x = 3
```

Salida (resumen):

```text
AST generado:
└── AssignNode('x')
    ├── str
    └── NumNode(3)

Código en tres direcciones:
('=', 3, '-', 't1')
('=', 't1', '-', 'x')

Tabla de Símbolos:
x → {'type': 'UNKNOWN'}
```

### 7.2. Expresión binaria con variables

Entrada:

```text
z = x + y
```

Salida (resumen):

```text
AST generado:
└── AssignNode('z')
    ├── str
    └── BinOpNode(op='+')
        ├── IdNode
        └── IdNode

Código en tres direcciones:
('+', 'x', 'y', 't3')
('=', 't3', '-', 'z')
```

### 7.3. Precedencia y paréntesis

Entrada:

```text
z = (x + y) * 4
```

Salida (resumen):

```text
AST generado:
└── AssignNode('z')
    ├── str
    └── BinOpNode(op='*')
        ├── BinOpNode(op='+')
        │   ├── IdNode
        │   └── IdNode
        └── NumNode(4)

Código en tres direcciones:
('+', 'x', 'y', 't23')
('=', 4, '-', 't24')
('*', 't23', 't24', 't25')
('=', 't25', '-', 'z')
```

### 7.4. Operadores unarios y anidación

Entrada:

```text
x = -3
y = +5
z = x * (-y)
```

Salida (resumen para `z = x * (-y)`):

```text
AST generado:
└── AssignNode('z')
    ├── str
    └── BinOpNode(op='*')
        ├── IdNode
        └── UnaryOpNode(op='-')
            ├── IdNode
            └── IdNode

Código en tres direcciones:
('uminus', 'y', '-', 't12')
('*', 'x', 't12', 't13')
('=', 't13', '-', 'z')
```

### 7.5. Print

Entrada:

```text
print x
print (x + 5)
```

Salida (resumen):

```text
AST generado:
└── PrintNode
    └── IdNode

Código en tres direcciones:
('print', 'x', '-', '-')
```

y

```text
AST generado:
└── PrintNode
    └── BinOpNode(op='+')
        ├── IdNode
        └── NumNode(5)

Código en tres direcciones:
('=', 5, '-', 't19')
('+', 'x', 't19', 't20')
('print', 't20', '-', '-')
```

---

## 8. Ejemplos de errores (robustez del compilador)

### 8.1. Expresión incompleta en asignación

Entrada:

```text
x =
```

Salida:

```text
Error: Átomo inválido
```

### 8.2. Operador solo

Entrada:

```text
+
```

Salida:

```text
Error: Sentencia inválida
```

### 8.3. Operación incompleta

Entrada:

```text
x *
```

Salida:

```text
Error: Se esperaba ASSIGN, se encontró TIMES
```

### 8.4. Paréntesis sin cerrar

Entrada:

```text
x = (3 + 4
```

Salida:

```text
Error: Se esperaba RPAREN, se encontró NEWLINE
```

### 8.5. Uso incorrecto de `print`

Entrada:

```text
print
```

Salida:

```text
Error: Átomo inválido
```

### 8.6. Caracteres ilegales

Entrada:

```text
x = 3 ¿ 5
```

Salida:

```text
Error: Token inválido: ¿
```

### 8.7. Sintaxis de Python no soportada

Entrada:

```text
if x > 3:
```

Salida:

```text
Error: Token inválido: >
```

Entrada:

```text
def f(x):
```

Salida:

```text
Error: Token inválido: :
```

### 8.8. Listas y diccionarios no soportados

Entradas:

```text
x = [1, 2, 3]
x = {1:2}
```

Salidas:

```text
Error: Token inválido: [
Error: Token inválido: {
```

---

## 9. Cómo este proyecto implementa una EDTS

En términos de **EDTS (Especificación Dirigida por la Sintaxis)**:

* La **gramática** define las producciones para asignaciones, expresiones y print.
* A cada producción se le asocian acciones semánticas que:

  * construyen nodos del AST,
  * actualizan la tabla de símbolos,
  * y generan código intermedio en tres direcciones.
* El **parser** no solo valida la forma, sino que **dirige el significado**:

  * cuando reconoce `AssignNode`, crea la entrada correspondiente en la tabla de símbolos;
  * cuando reconoce `BinOpNode` o `UnaryOpNode`, genera las instrucciones TAC necesarias.

Es decir, **la semántica del lenguaje está acoplada a la estructura sintáctica**, exactamente como se espera en una EDTS.

---

## 10. Trabajo futuro

Algunas extensiones naturales serían:

* Agregar operadores de comparación (`>`, `<`, `==`, etc.) y condicionales (`if`, `while`).
* Soportar listas, diccionarios y más tipos de datos.
* Agregar verificación de tipos en la tabla de símbolos.
* Emitir código para una máquina virtual sencilla o traducir a otro lenguaje intermedio.

---

## 11. Ejecución en modo demostración

Para reproducir una sesión de prueba similar a la usada para validar el proyecto, se pueden introducir estas sentencias en orden:

```text
x = 3
y = 5
z = x + y
x = (3 + 4) * 5
x = -3
y = +5
z = x * (-y)
a = 2
b = a + 3
c = b * a
x = 10
print x
print (x + 5)
x = 2
y = 3
z = (x + y) * 4
w = z - x * (y + 1)
print w
```

Y luego las de error:

```text
x =
+
x *
x ++ 5
x = (3 + 4
print
x = 3 ¿ 5
if x > 3:
def f(x):
x += 5
x, y = 1, 2
x = [1, 2, 3]
x = {1:2}
```


