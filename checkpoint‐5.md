## ¿Qué es un condicional en Python?

Te encuentras en una encrucijada y te preguntas ¿debería ir a la izquierda o a la derecha? La toma de decisiones es una parte esencial en nuestro día a día y probablemente la decisión la tomarás en base a unos criterios, valorando lo que hay a cada lado y lo que tu quieres en ese momento. Si lo llevamos al terreno de la programación nos encontramos muchas veces con situaciones muy similares en las que hay que tomar la decisión de seguir un camino u otro. Para poder hacer que nuestro programa tome una decisión correcta primero deberemos definir unas guías para que sepa qué camino tiene que seguir. Se trata de las estructuras condicionales, unas instrucciones que se le dan al programa para que este pueda adaptarse a diferentes situaciones o incluso responder ante usos o consultas inusuales.

### If, else y elif

Estas tres palabras son la clave para poder decirle a nuestro código qué debería hacer para tomar la decisión correcta. En primer lugar, nos podemos encontrar con un supuesto en el que tenga dos opciones como conocer si una persona es mayor de edad o no. Para reflejar esta condicional de Python deberíamos seguir la siguiente estructura: 


	edad = int(input('Introduce tu edad: '))

	if edad = >= 18:
		print('Eres mayor de edad.')
	else:
		print('Todavía no tienes la mayoría de edad.') 

En este código vemos que en primer lugar se pide al usuario que introduzca su edad. Después vemos la estructura condicional en la que se plantean dos supuestos, un primer caso en el que la persona tenga 18 años o más y otro en el que la persona no cumpla con dicho criterio, es decir, tenga menos de 18 años. En ambos casos la respuesta es un mensaje al usuario diciéndole si cumple o no con la mayoría de edad. 

Otro supuesto podría ser cuando para optar a una beca hay que estar en un determinado rango de edad. Ya no solo es ser mayor de 18, también hay que ser menor de 30. Para definir esta condicional lo haremos de la siguiente manera: 

	edad = int(input('Introduce tu edad: '))
	
	if edad < 18:
		print('Lo siento, eres demasiado joven para optar a esta beca.')

	elif edad <= 30:
		print('Enhorabuena! Puedes optar a esta beca.')

	else:
		print('Lo siento, eres demasiado mayor para optar a esta beca.')

En este ejemplo utilizamos la palabra elif para definir la segunda condición, ser menor o igual a 30 años, ya que previamente hemos definido lo que debería imprimir en caso de ser menor de 18 con if. Por ultimo, la declaración else, nos serviría en caso de que ninguna de las condiciones anteriores se cumpliese. 


***



##  ¿Cuáles son los diferentes tipos de bucles en Python? ¿Por qué son útiles?

En el mundo de la programación a menudo nos encontramos con la necesidad de realizar tareas repetitivas o de ejecutar un mismo bloque de código varias veces. Python, con sus bucles ‘for’ y ‘while’ ofrece una solución a este problema. Se trata de una herramienta muy interesante que nos permite automatizar tareas repetitivas y procesar grandes cantidades de datos de manera eficiente. 

### Bucle ‘for’

El bucle ‘for’ es la opción de bucle más utilizada por los desarrolladores. La principal característica de este tipo de bucle es que el numero de iteraciones o veces que se recorre la secuencia está definido de antemano. Es decir, este bucle lo utilizamos cuando sabemos cuántas veces queremos ejecutar un bloque de código o cuando necesitamos iterar sobre una secuencia de elementos. Por ello es muy útil para recorrer una lista, tupla o cualquier otra secuencia de elementos, procesar una cantidad conocida de datos o para realizar operaciones en cada uno de los elementos de una colección. 

Ejemplo 1. Si queremos imprimir los números del 1 al 5 utilizando un bucle for lo haremos de la siguiente forma:

	for i in range(1, 6):
		print(i)

Un ejemplo más práctico en el que también haríamos uso de un condicional sería cuando tenemos una lista de estudiantes y queremos pasar lista. Para ello tendríamos que escribir el siguiente código: 
 
	estudiantes = [‘Jessica’, ‘Paul’, ‘George’, ‘Henry’, ‘Adán’]

	print(‘Lista de asistencia: ‘)
	for estudiante in estudiantes:
		respuesta = input(f’¿Está presente el alumno {estudiante}? (Si/No): ’)
		if respuesta.lower( ) == ‘si’:
			print(f’{estudiante}: Presente’)
		else:
			print(f’{estudiante}: Ausente’)

De este modo el bucle for ha recorrido cada nombre presente en la lista de estudiantes y por cada uno de ellos ha solicitado al usuario que especifique si está o no presente. 


### Bucle ‘while’

El bucle ‘while’ se utiliza cuando no sabemos cuántas veces queremos ejecutar el bloque de código, ya que necesitamos que se ejecute mientras se cumpla una condición especifica. Sin embargo, debemos tener cuidado, ya que puede resultar en un bucle infinito si no especificamos correctamente cuándo debe detenerse. 

Ejemplo 2. Si quisiésemos imprimir los números del 1 al 5 como en el ejemplo anterior pero utilizando el bucle while deberíamos escribir el siguiente código:

	numero = 1
	while numero <= 5:
		print(numero)
		numero +=1

De esta forma, mientras el número sea menor o igual a 5 el bucle se va a repetir y por tanto imprimirá los números desde el 1 que es el primer número que le hemos indicado hasta el 5. En este caso concreto vemos que es mucho más eficaz y breve utilizar el bucle for. Entonces, ¿en qué casos sí sería interesante utilizar el bucle while? En casos en los que queramos ejecutar un bloque de código hasta que se cumpla una condición especifica o cuando queramos realizar iteraciones basadas en condiciones dinámica. 

Un ejemplo más real en el que sí nos interesaría utilizar el bucle while sería cuando tenemos un juego en el que el usuario tiene que adivinar un número. En este caso queremos que el bucle termine cuando el jugador ha acertado el número sin necesidad de que pase por todos los números que hayamos especificado en el rango. 


***

## ¿Qué es una lista por compresión en Python?

Una lista por compresión en Python es una forma de crear listas de forma más concisa. Nos permite construir listas de manera más eficiente y legible en una sola línea de código en lugar de utilizar los bucles for convencionales. 

La sintaxis de una lista por compresión sería la siguiente:

nueva_lista = [expresion for elemento in iterable]

Por ejemplo, si queremos crear una lista de los cuadrados de los números del 1 al 5 con el bucle for tendríamos que hacerlo de la siguiente manera:

	cuadrados = [ ]
	for x in range (1, 6):
		cuadrados.append(x ** 2)

En cambio, con una lista por compresión podríamos reducir el código para que quedase de esta forma: 

	cuadrados = [x ** 2 for x in range(1, 6)]

Si queremos verlo con un ejemplo mucho más práctico podríamos suponer que tenemos una lista de diccionarios donde cada diccionario representa una persona con nombre, edad y ciudad y queremos filtrar solamente las personas que son mayores de edad y que viven en una ciudad en concreto. Para este caso es muy útil utilizar una lista de compresión.

	personas = [
		{‘nombre’: ‘Jessica’, ‘edad’: 16, ‘ciudad’: ‘Madrid’},
		{‘nombre’: ‘Paul’, ‘edad’: 25, ‘ciudad’: ‘Madrid’}, 		
		{‘nombre’: ‘George’, ‘edad’: 18, ‘ciudad’: ‘Barcelona’}, 		
		{‘nombre’: ‘Henry’, ‘edad’: 13, ‘ciudad’: ‘Barcelona’}, 		
		{‘nombre’: ‘Adán’, ‘edad’: 20, ‘ciudad’: ‘Madrid’},
	]

	personas_mayores_madrid = [persona for persona in personas if persona[‘edad’] >=18 and persona[‘ciudad’] == ‘Madrid’]

	print(‘Personas mayores de edad en Madrid: ’, personas_mayores_madrid)

En este ejemplo vemos que mediante la lista por compresión hemos conseguido crear otra lista llamada personas_mayores_madrid en la que solo se incluyen las personas que cumplen con el requisito de ser tener 18 años o más y que sean de Madrid. 


***


## ¿Qué es un argumento en Python?

Un argumento de Python se refiere a un valor que se pasa a una función cuando la llamamos. Es decir, cuando definimos una función podemos especificar parámetros que actúan como marcadores de posición para recibir estos argumentos. Los argumentos proporcionan datos de entrada a la función, que luego puede procesar y utilizar para realizar ciertas operaciones. 

Existen varios tipos de argumentos que se pueden pasar a una función:

## Argumentos posicionales: Son aquellos que se pasan a una función en el orden en que se definen en la declaración de la función. El número de argumentos posicionales debe coincidir con el número de parámetros de la función.

	def saludar(nombre, edad):
		print(‘Hola’, nombre, ‘tienes’, edad, ‘años’)

	saludar(‘Juan’, 30)

## Argumentos de palabra clave: Son argumentos que se pasan a una función utilizando el nombre del parámetro al que se asignarán. Esto nos permite cambiar el orden de los argumentos o incluso omitir algunos de ellos:

	def saludar(nombre, edad):
		print(‘Hola’ nombre, ‘tienes’, edad, ‘años’)

	saludar(edad=30, nombre=‘Juan’)

## Argumentos por defecto: Son parámetros de funcion que tienen un valor predeterminado establecido en caso de que no se proporcione ningún argumento correspondiente al llamar a la función.

	def saludar(nombre=‘Invitado’, edad=18).
		print(‘Hola’, nombre, ‘tienes’, edad, ‘años’)

	saludar()

## Argumentos arbitrarios: Se utilizan cuando no sabes cuántos argumentos se pasarán a la función. Pueden ser argumentos posicionales arbitrarios(‘*args’) o argumentos de palabra clave arbitrarios (‘**kwargs’).

	def sumar(*args):
		total = 0
		for num in args:
			total += num
		return total

	print(sumar(1, 2, 3, 4, 5))

Un argumento en Python es simplemente un valor que se pasa a una función cuando se llama. Pueden ser de diferentes tipos y se pueden utilizar de diversas formas para proporcionar flexibilidad y funcionalidad a las funciones. 


***


## ¿Qué es una función Lambda?

Una función lambda en Python es una forma concisa de definir una función anónima en una sola línea. A menudo se utilizan para crear funciones simples y rápidas que se utilizan como argumentos de otras funciones. 

La sintaxis básica de una función lambda es la siguiente:
	
	lambda argumentos: expresión

En este caso lambda es la palabra clave que indica que estamos creando una función lambda. Argumentos haría referencia a los parámetros de la función separados por comas y expresión es la operación o cálculo que realiza la función y cuyo resultado se devuelve. 

A diferencia de las funciones definidas con ‘def’, las funciones lambda no tienen un nombre especifico y pueden tener cero o más argumentos.

Un ejemplo en el que se sumarían dos números en una función lambda:

	suma= lambda x, y: x + y
		print(suma(3, 5))

En este caso ‘lambda x, y: x + y define una función lambda que toma dos argumentos ‘x’ e ‘y’ y devuelve su suma. Después se llama a la función lambda con suma(3,5) lo que nos daría un resultado de 8.

Estas funciones resultan realmente útiles cuando necesitamos una función temporal y simple que se puede pasar como argumento a otra función como map( ), filter( ) o sorted( ).


***


## ¿Qué es un paquete pip?

En Python, pip es el sistema de gestión de paquetes que se utiliza para instalar y administrar bibliotecas de software adicionales que no están incluidas en la biblioteca estándar de Python. Un paquete pip es, por tanto, un módulo o biblioteca de Python que se puede instalar fácilmente utilizando la herramienta pip. Se trata de una herramienta muy útil ya que permite gestionar paquetes de forma sencilla además de permitir a los desarrolladores aprovechar trabajos ya creados para construir sus propios proyectos. 

Para instalar un paquete de pip deberemos ejecutar el siguiente comando en nuestra terminal:

	pip instal nombre_del_paquete

Para actualizar un paquete a su última versión:

	pip install —upgrade nombre_del_paquete

Para desinstalar un paquete:

	pip uninstall nombre_del_paquete

Para listar paquetes instalados:
	
	pip list

En cualquier caso habría que sustituir “nombre_del_paquete” por el nombre del paquete que queremos instalar. 