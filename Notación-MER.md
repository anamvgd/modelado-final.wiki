# NOTACIÓN CHEN PARA MODELAR
El modelo entidad-relación se puede incorporar a partir de la información semántica sobre el mundo real, utilizando técnicas para poder identificar las distintas parte que modelarán el problema. En este caso, se tiene en cuenta que se debe considerar las entidades y relaciones que se identifican dentro del mundo del problema. 

## 1. Entidad 
Una **entidad** es "algo" o una "cosa" que se puede identificar y distinguir de las demás. Se puede reconocer como una persona en específico, una compañía o un evento, son ejemplos de entidad. 
Igualmente, es importante aclarar que una entidad puede pertenecer a un **conjunto de entides** que contienen sus mismas características. Por ejemplo un *hombre* pertenece al conjunto de entidades *persona*.

*Dentro del diagrama, cada conjunto de entidad está representado por un cuadro rectangular.*

## 2. Relación
Una **relación** se caracteriza por ser una asociación entre entidades, es decir, las conecta por alguna característica o acción que comparten entre ambas. Por ejemplo, la relación *"padre-hijo"* es entre dos entidades llamadas ambas *"persona"*, pero teniendo en cuenta que cada una cumple un rol particular.

*Dentro del diagrama, cada conjunto de relaciones está representado por una caja en forma de diamante.*

### 3. Información de una entidad o relación
La información sobre una entidad o relación es obtenida a partir de la observación o investigación que se tiene sobre cada una y se expresa por un conjunto de **atributos** de distintos valores. Esos valores pueden ser números, nombres, colores, edades, cantidad de dinero, entre muchos más. 
Por lo tanto un *atributo* se puede definir formalmente como una función que es asignada desde una entidad o una relación a un conjunto de valores:

![definición formal de atributo](atributos.png)

Es importante diferenciar cada entidad de otra, para poder lograr eso es necesario identificar una **llave primaria** dentro de los *atributos* que será la encargada de asignar unos valores a la entidad correspondiente. El papel que cumple el *número de empleado (ID)* para cada *empleado* dentro de una compañía es diferenciar a cada uno de los empleados del otro, por lo que es un excelente ejemplo para definir una *llave primaria* pues, no se encontrará ningún empleado con un ID repetido. En el caso de no existencia de una llave primaria, el nombre de la entidad es **entidad débil**. *En el caso del diagrama, una entidad débil se representa por medio de una caja rectangular dentro de otra caja rectangular más grande.*
Dado que las entidades involucradas identifican una relación, la clave principal de una relación puede ser representada por las claves primarias de las entidades involucradas.

Cuando una relación es utilizada para identificar entidades, esas entidades se llaman **relación entidades débiles**. Las cuales se pueden encontrar dentro de relaciones binarias que van asignadas de 1:n en donde la existencia de n entidades dependen de una sola entidad. Por ejemplo, un *empleado* puede tener n *dependientes* y la existencia de esos dependientes dependen de la existencia del empleado correspondiente. *Este método de identificación de entidades por relaciones con otras entidades puede se aplica de forma recursiva hasta que se alcanzan las entidades que pueden identificarse por sus propios valores de atributo.*

Si la relación no es utilizada para identificar otras entidades, se le llama **relación de entidades regulares**.

![Diagrama de una relación simple entre entidades](relaenti.png)

### Representación con diagrama 

# Elementos sintácticos de la notación pata de Gallina

Entidad 

![Entidad](entidad.png)

Relaciones
![Relaciones](relaciones.PNG)

# Chen vs Pata de Gallina

Para poder comparar estas dos notaciones, y hacerle más didáctico y visible, se hará con el siguiente ejemplo.

La tienda veterinaria _littlest pet shop_ lo contactó para hacer un pequeño sistema de información para manejar la información de los clientes  de sus mascotas, las citas, los veterinarios y las pólizas de atención.
Los clientes de la veterinaria son personas, amantes de los animales que tienen una o más mascotas. En la aplicación se deben registrar los datos de los clientes tales como número de identificación, nombre, apellido, teléfono de contacto y dirección. Los clientes adoptan las mascotas y de cada mascota adoptada por un cliente se guardan el nombre de la mascota Y especie (sí es perro, gato, tortuga, etc).

La tienda veterinaria _littlest pet shop_ se diferencia do las demás por su sistema de pólizas. Las pólizas representan un seguro para cubrir los gastos del servicio veterinario. Existen tres tipos de pólizas (estándar, silver y gold). Cada póliza tiene un identificador único y un precio. Los clientes compran las pólizas para solicitar citas para sus mascotas.  Todos  los clientes tienen al menos una póliza.

El sistema de información  también registra la información de las citas y los veterinarios. Cada cita es única y de ella se registran su identificador, fecha, hora y dirección. De cada veterinario se registra su cédula, nombre, apellidos y teléfono. Al solicitar una cita. el cliente debe informar el nombre de la mascota que va a ser atendida. Cuando una cita es solicitada, la secretaria le informa al cliente los datos de la cita y además los datos del veterinario encargado de atender a su mascota.

En Notación Chen el diagrama quedaría de la siguiente manera

![Vete Chen](vChen.png)

Para el caso de la notación Pata de Gallina sería así

![Vete PdG](vPdG.png)


## Similitudes

- En ambas notaciones se puede identificar la llave primaria de los demás atributos, ya que está subrayada en ambos casos.
- Las relaciones tienen nombres, y también atributos.
- Los tipos de relaciones y su obligatoria son visibles.

## Diferencias

- En la notación Pata de Gallina no hay sintaxis que nos permita identificar una identidad débil, esto sólo se puede saber ya que como vemos en el ejemplo, esa identidad no tiene identificador.


