Deber #2
 Nombre: Freddy Jose Sotomayor
 Carrera: Computacion
 Ciclo 2do
 Fecha de entrega: 13\04\2023
 tema: Python



 Definición de una clase:
 Una clase es una plantilla para crear objetos. Define las propiedades y comportamientos que tendrán los objetos de esa clase. Para definir una clase en Python, utilizas la palabra clave class, seguida del nombre de la clase en CamelCase.
 Ejemplo:
 class MiClase:

`class MiClase:
    # Variables de clase
    variable_de_clase = "Hola, soy una variable de clase"`

 2. Creación de objetos (instanciación):
 Una vez que tienes una clase definida, puedes crear objetos (instancias) de esa clase utilizando la siguiente sintaxis:

 `objeto = MiClase(parametro1, parametro2)`

 En el ejemplo anterior, se crea un objeto llamado objeto utilizando la clase MiClase y se pasan los valores parametro1 y parametro2 al constructor.

 3. Acceder a atributos y métodos:
 Puedes acceder a los atributos y métodos de un objeto utilizando la sintaxis de punto (.). Por ejemplo, para acceder a la variable de clase variable_de_clase y llamar al método metodo1, harías lo siguiente:

`print(objeto.variable_de_clase)  # Imprime "Hola, soy una variable de clase"
objeto.metodo1()  # Imprime "Este es el método 1"
Herencia de clases:
Python también admite la herencia de clases, lo que significa que puedes crear una nueva clase basada en una clase existente. La clase nueva heredará los atributos y métodos de la clase base.
`

> 
Fuentes:
"Python Crash Course" by Eric Matthes. No Starch Press, 2019.
"Python Cookbook" by David Beazley and Brian K. Jones. O'Reilly Media, 2013.

obejtos en Python

En Python, todo es un objeto. Un objeto es una instancia de una clase, que puede contener datos (llamados atributos) y funciones (llamadas métodos) relacionadas a esos datos. Los objetos en Python tienen las siguientes características:
1. atributos:
Los atributos son variables que almacenan datos relacionados con el objeto. Pueden ser variables de instancia, que son únicas para cada objeto, o variables de clase, que son compartidas por todos los objetos de una clase
2. Métodos: Los métodos son funciones asociadas a un objeto en particular. Pueden realizar operaciones sobre los datos del objeto y pueden ser llamados utilizando la sintaxis de punto.
3. Constructor: Un constructor es un método especial que se llama automáticamente al crear un nuevo objeto de una clase. Se utiliza para inicializar los atributos del objeto.
4. Encapsulación: La encapsulación es el principio de la programación orientada a objetos que consiste en ocultar los detalles internos de un objeto y proporcionar una interfaz para interactuar con él. Esto se logra definiendo los atributos y métodos como públicos (accesibles desde fuera del objeto), privados (accesibles solo desde dentro del objeto) o protegidos (accesibles solo desde dentro del objeto y sus subclases).
5. Herencia: La herencia es un mecanismo que permite crear una nueva clase basada en una clase existente. La clase nueva (llamada subclase o clase hija) hereda los atributos y métodos de la clase existente (llamada clase base o clase padre). Esto permite la reutilización de código y la creación de jerarquías de clases.
6. Polimorfismo: El polimorfismo permite utilizar una interfaz común para objetos de diferentes clases. Esto significa que un objeto puede tomar muchas formas diferentes y responder de manera diferente según el contexto en el que se utilice. El polimorfismo se logra mediante el uso de herencia y métodos con el mismo nombre pero comportamiento diferente en las clases derivadas.

Fuentes:
"Python Crash Course" by Eric Matthes. No Starch Press, 2019.
"Python Cookbook" by David Beazley and Brian K. Jones. O'Reilly Media, 2013.

Constructores en Python 

El constructor en Python es un método especial llamado __init__() que se utiliza para inicializar los atributos de un objeto al crear una instancia de una clase. Se define dentro de la clase y se llama automáticamente al crear un objeto. Su función principal es asignar valores iniciales a los atributos del objeto.

Fuentes:
"Python Crash Course" by Eric Matthes. No Starch Press, 2019.
"Python Cookbook" by David Beazley and Brian K. Jones. O'Reilly Media, 2013.

<html>
<body>
<!--StartFragment-->

Característica | Java | Python
-- | -- | --
Clases y objetos | Se definen con la palabra clave class. | Se definen con la palabra clave class.
Herencia | Se admite la herencia simple y múltiple mediante la palabra clave extends y implements. | Se admite la herencia simple mediante la palabra clave class.
Encapsulación | Se utiliza la visibilidad (public, private, protected) para controlar el acceso a los miembros de la clase. | No se utiliza la visibilidad, pero se utiliza una convención de nomenclatura con guiones bajos para indicar que un atributo o método es privado (_atributo, _metodo).
Polimorfismo | Se logra mediante la herencia y la implementación de métodos con el mismo nombre en diferentes clases. | Se logra mediante la herencia y la implementación de métodos con el mismo nombre en diferentes clases.
Métodos y atributos | Se definen dentro de la clase y se acceden utilizando la instancia de la clase. | Se definen dentro de la clase y se acceden utilizando la instancia de la clase.
Constructores | Se utilizan métodos especiales llamados constructores que tienen el mismo nombre que la clase. | Se utilizan métodos especiales llamados __init__() que se llaman automáticamente al crear un objeto.
Interfaces | Se utilizan interfaces para definir contratos que las clases deben cumplir. | No se utilizan interfaces, pero se pueden lograr comportamientos similares mediante herencia y polimorfismo.
Palabras clave especiales | Utiliza palabras clave como this y super para referirse a la instancia actual y a la clase base, respectivamente. | Utiliza palabras clave como self para referirse a la instancia actual.

<!--EndFragment-->
</body>
</html>




