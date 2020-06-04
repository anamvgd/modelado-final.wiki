# Elementos del modelo relacional

## Relación
Una es una tabla con columnas y filas.

## Atributo
Un atributo es una columna con nombre de la relación.

## Dominio
Un dominio es el conjunto de valores permitidos para uno o más atributos.

## Tupla
Una tupla es una fila de la relación.

## Grado
El grado de una relación es el número de atributos que tiene ésta.

## Cardinalidad
La cardinalidad de una relación es el número de tuplas que contiene.

## Base de datos relacional
Es una colección de relaciones normalizadas con diferentes nombres.

# Representación del modelo relacional.

Una base de datos relacional consiste en **N** relaciones normalizadas.

El estándar para representar una base de datos relacional es: el nombre a la relación, seguido de los los nombres de los atributos, estos en paréntesis. La llave primaria se subraya.

Branch(<ins>branchNo</ins>, street, city, postcode)

Staff(<ins>staffNo</ins>, fName, lName, branchNo, noOfProperties)

PropertyForRent(<ins>propertyNo</ins>, street, city, postcode, type, rooms, rent, ownerNo, staffNo, branchNo)

PrivateOwner(<ins>ownerNo</ins>, fName, lName, address, telNo) 

El esquema conceptual es el conjunto de todos los esquemas para la base de datos.

Branch

![Branch](branch.PNG)

Staff

![Staff](staff.PNG)

PropertyForRent

![PropertyForRent](pfr.PNG)

PrivateOwner

![PrivateOwner](privateowner.PNG)

# Restricciones de integridad.

## Null
Representa un valor para un atributo que es desconocido o no aplica a una tupla.

## Integridad de la entidad
Esta restricción aplica para las entidades. Ningún atributo de una llave primaria puede ser null. Esto con el fin de que  cada tupla de la relación tenga un identificador.

## Integridad referencial
Como la anterior aplicaba para las llaves primarias, ésta, está relacionada con las llaves foráneas. Las llaves foráneas deben coincidir con el valor de la llave primaria que referencia o en su defecto, debe ser null.

## Restricciones generales
Estas restricciones son adicionales y las provee el usuario de la base de datos.
