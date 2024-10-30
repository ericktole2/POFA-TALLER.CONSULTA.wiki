# FUNCIONES ANONIMAS
Una función anónima es una función que no tiene un nombre explícito asociado a ella.
Las funciones anónimas resultan útiles cuando necesitamos definir una función sencilla que solo se utilizará una vez en el programa y no requiere un nombre específico. También son convenientes cuando queremos asignar una función a una variable.

## Definición de Funciones Anónimas

Una función anónima en Scala se define utilizando la sintaxis =>. La parte izquierda del => contiene los parámetros de la función, y la parte derecha contiene el cuerpo de la función.


// FUNCION ANONIMA

// Definimos una función anónima que suma dos números
val suma: (Int, Int) => Int = (a: Int, b: Int) => {
  a + b
}

// Llamada a la función anónima a través de la variable sum
val result = suma(2, 3)
println(s"El resultado de la suma es" + result)



## Funciones lambda
las funciones lambda, se destacan por su sintaxis concisa y son especialmente útiles cuando buscamos expresar lógica sencilla en menos código. La estructura básica es {argumentos -> cuerpo de la función}, lo que permite definir el comportamiento de la función en una sola línea. Aunque las lambdas se utilizan más frecuentemente que las funciones anónimas definidas con fun, ambas opciones tienen sus propios usos en distintos contextos.

Además, una función lambda puede asignarse a una variable, pasarse como parámetro a otras funciones o ser devuelta por una función. Esto permite escribir código de manera más legible y compacta en comparación con las funciones tradicionales, lo que es ideal para la programación funcional y el uso de funciones de orden superior.

// FUNCION LAMBDA
// Definimos la función lambda que suma dos números
val sum = (a: Int, b: Int) => a + b

  // Llamada a la función lambda
  val resultado = sum(2, 3)
  println("El resultado de la suma es " + resultado)



bibliografia 
https://campusempresa.com/mod/scala/02-05-anonymous-functions
https://keepcoding.io/blog/funciones-anonimas-en-javascript/
https://manuais.pages.iessanclemente.net/apuntes/2.programacion/kotlin/03_prog_funcional/31.sintaxisfunciones/313.anonimalambda/index.html