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


- Elementos sintácticos de la notación de Chen.
- Elementos sintácticos de la notación pata de Gallina.
- Estándares de nombrado: Chen.
- Estándares de nombrado: pata de Gallina.
- Chen vs Pata de Gallina.
