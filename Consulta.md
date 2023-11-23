Welcome to the Consulta wiki!

![imagen](https://github.com/rubenjz/Consulta/assets/116139598/9b51e144-9e4a-4b62-8748-e387cae62627)

Utilizando los conceptos expuestos anteriormente debe:
1. Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:

def integracion(f: Int => Double, a: Int, b: Int): Double = {

  val x = (a + b) / 2

  (b - a) * (f(a) + 4*f(x) + f(b)) / 6

}

1. El tipo de dato que devolverá la función integración

Double

2. ¿Cuáles son los parámetros que recibe la función?

Una función, un valor a (que es el limite inferir), un valor b (limite superior)

Lo primero que hice fue crear la función de integración, a la cual se le pasa los parámetros de Una función, un valor a (que es el limite inferir), un valor b (limite superior) 

Luego creé funciones que representan las expresiones algebraicas f1, f2, etc. Luego creé la función para encontrar el error entre la salida y el resultado esperado.