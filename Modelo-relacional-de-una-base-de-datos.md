# Elementos del modelo relacional

## Relación
Una es una tabla con columnas y filas

## Atributo
Un atributo es una columna con nombre de la relación.

## Dominio
Un dominio es el conjunto de valores permitidos para uno o más atributos.

## Tupla
Una tupla es una fila de la relación

## Grado
El grado de una relación es el número de atributos que tiene ésta

## Cardinalidad
La cardinalidad de una relación es el número de tuplas que contiene

## Base de datos relacional
Es una colección de relaciones normalizadas con diferentes nombres.

# Representación del modelo relacional.

# Restricciones de integridad.

## Null
Representa un valor para un atributo que es desconocido o no aplica a una tupla

## Integridad de la entidad
Esta restricción aplica para las entidades.Ningún atributo de una llave primaria puede ser null. Esto con el fin de que  cada tupla de la relación tenga un identificador

## Integridad referencial
Como la anterior aplicaba para las llaves primarias, esta relacionada con las llaves foráneas. Las llaves foráneas deben coincidir con el valor de la llave primaria que referencia o en su defecto, debe ser null.

## Restricciones generales
Estas restricciones son adicionales y las provee el usuario de la base de datos.
