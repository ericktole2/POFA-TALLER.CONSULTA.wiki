# FUNCIONES ANONIMAS
Una función anónima es una función que no tiene un nombre explícito asociado a ella.
Las funciones anónimas resultan útiles cuando necesitamos definir una función sencilla que solo se utilizará una vez en el programa y no requiere un nombre específico. También son convenientes cuando queremos asignar una función a una variable.

## Definición de Funciones Anónimas

Una función anónima en Scala se define utilizando la sintaxis =>. La parte izquierda del => contiene los parámetros de la función, y la parte derecha contiene el cuerpo de la función.

```
// FUNCION ANONIMA

// Definimos una función anónima que suma dos números
val suma: (Int, Int) => Int = (a: Int, b: Int) => {
  a + b
}

// Llamada a la función anónima a través de la variable sum
val result = suma(2, 3)
println(s"El resultado de la suma es" + result)

```

## Funciones lambda
las funciones lambda, se destacan por su sintaxis concisa y son especialmente útiles cuando buscamos expresar lógica sencilla en menos código.  En Scala, cualquier función definida con la sintaxis (a: Int, b: Int) => ... puede ser considerada como una lambda, lo que permite definir el comportamiento de la función en una sola línea. Aunque las lambdas se utilizan más frecuentemente que las funciones anónimas definidas con fun, ambas opciones tienen sus propios usos en distintos contextos.

Además, una función lambda puede asignarse a una variable, pasarse como parámetro a otras funciones o ser devuelta por una función. Esto permite escribir código de manera más legible y compacta en comparación con las funciones tradicionales, lo que es ideal para la programación funcional y el uso de funciones de orden superior.
```
// FUNCION LAMBDA
// Definimos la función lambda que suma dos números
val sum = (a: Int, b: Int) => a + b

  // Llamada a la función lambda
  val resultado = sum(2, 3)
  println("El resultado de la suma es " + resultado)
```

### COMPARACION FUNCION ANONIMA Y LAMBDA 
Sintaxis:

Función Anónima: La función anónima está explícitamente tipada en su declaración: val suma: (Int, Int) => Int = .... Esto le da un tipo claro a la variable y puede hacer que el propósito sea más evidente en algunos casos.
Función Lambda: La función lambda también se define de manera similar, pero no siempre requiere que se declare su tipo explícitamente. La inferencia de tipos en Scala generalmente se encarga de esto.
Contexto de Uso:

Función Anónima: Puede utilizarse en contextos donde se necesita una función con un tipo explícito, a menudo en situaciones de mayor complejidad.
Función Lambda: Se usa comúnmente en situaciones más simples y directas, donde se desea un código más legible y limpio.

En resumen, tanto las funciones anónimas como las lambdas en Scala son funciones sin nombre que se pueden utilizar como expresiones. La diferencia clave radica más en la forma en que se presentan y en el contexto en que se utilizan, pero funcionalmente son muy similares. En tus ejemplos, la función que se define con val suma: (Int, Int) => Int = ... se considera una función anónima y la que se define simplemente como val sum = (a: Int, b: Int) => ... se considera una lambda, aunque ambas están haciendo lo mismo.

## FUNCION CON NOMBRE Y ANONIMA 

Función con Nombre: Definida con def, tiene un nombre explícito, es fácil de reutilizar y entender.

Función Sin Nombre: Definida como una función anónima o lambda, se asigna a una variable y puede ser menos legible, pero es útil para definir funciones rápidas o temporales sin necesidad de un nombre formal.
Ambos tipos de funciones tienen su lugar en la programación y se utilizan según las necesidades específicas del código.

BIBLIOGRAFIA:
https://campusempresa.com/mod/scala/02-05-anonymous-functions
https://keepcoding.io/blog/funciones-anonimas-en-javascript/
https://manuais.pages.iessanclemente.net/apuntes/2.programacion/kotlin/03_prog_funcional/31.sintaxisfunciones/313.anonimalambda/index.html