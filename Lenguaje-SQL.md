# SQL

SQL es un lenguaje de base de datos relacional estándar, se puede utilizar como:
- Lenguaje de definición de datos (DDL) para definir la estructura de la base de datos.
- Lenguaje de manipulación de datos (DML) para recuperar y actualizar datos.

SQL es un lenguaje declarativo, se especifica que se va hacer en lugar de cómo hacerlo.

# Estructura y restricciones

## Identificadores

En SQL los identificadores sirven para, valga la redundancia, identificar tablas, columnas, entre otros.

### Reglas

- Un identificador no debe ser más largo que 128 caracteres.
- No puede contener espacios.
- Debe empezar con una letra

## Tipos de datos

|  **Tipo de datos**| **Declaraciones** |
| ----------- | ----------- | 
| boolean |  BOOLEAN |
| caracter| CHAR, VARCHAR | 
| bit | BIT, BIT VARYING | 
| numérico exacto| NUMERIC, DECIMAL, INTEGER, SMALLINT | 
| numérico aproximado | FLOAT, REAL, DOUBLE PRECISION | 
| fecha | DATE, TIME, TIMESTAMP | 
| intervalo| INTERVAL | 
| fecha | DATE, TIME, TIMESTAMP | 

## Restricciones

### NOT NULL

Algunas columnas deben contener un valor válido, por lo tanto no debería haber null, lo que hacer esta restricción es asegurarse de que esa columna no acepte valores nulos.

`position VARCHAR(10) NOT NULL`

Por el contrario NULL permite que haya valores nulos en esa columna.

## CHECK

Permite verificar el valor de de una columna, dada una condición.

`sex CHAR NOT NULL CHECK(sex IN ('M', 'F'))`

## PRIMARY KEY

Apunta a la llave primaria de una tabla

`PRIMARY KEY (propertyNo)`

## FOREIGN KEY 

Señala la llave foránea que referencia a otra tabla

`FOREIGN KEY(branchNO) REFERENCES Branch`

## CASCADE

# Ejemplo

Un centro de vacunación le solicita diseñar la base de datos para llevar control de las vacunas, las dosis aplicadas y los pacientes.

De cada vacuna se registra la enfermedad que previene, el laboratorio y la cantidad de dosis que deben aplicarse. 
Las dosis aplicadas pertenecen a un tipo de vacuna. De cada dosis aplicada se registra el lote, la fecha de abierto el lote y la fecha de vencimiento.

Cuando un pacientes va al centro de vacunación se le aplica una o más dosis de vacunas distintas.  De cada paciente se registra su número de identificación, teléfono, edad, fecha de nacimiento, dirección y ciudad de residencia.

El anterior ejemplo en la notación Chen sería:

![EjemploSQLChen](ModeloE-R_balanta.png)

Transformando esto a SQL sería:

```
DROP TABLE aplica CASCADE CONSTRAINTS;
DROP TABLE dosis CASCADE CONSTRAINTS;
DROP TABLE paciente CASCADE CONSTRAINTS;
DROP TABLE vacuna CASCADE CONSTRAINTS;
CREATE TABLE aplica (
    dosis_id_dosis           VARCHAR2(10 CHAR) NOT NULL,
    paciente_identificacion  VARCHAR2(10) NOT NULL
);
ALTER TABLE aplica ADD CONSTRAINT aplica_pk PRIMARY KEY ( dosis_id_dosis,
                                                          paciente_identificacion );
CREATE TABLE dosis (
    id_dosis            VARCHAR2(10 CHAR) NOT NULL,
    lote                VARCHAR2(30 CHAR) NOT NULL,
    fecha_abierto_lote  DATE NOT NULL,
    fecha_vencimiento   DATE NOT NULL,
    id_vacuna           VARCHAR2(10 CHAR) NOT NULL
);
ALTER TABLE dosis ADD CONSTRAINT dosis_pk PRIMARY KEY ( id_dosis );
CREATE TABLE paciente (
    identificacion     VARCHAR2(10) NOT NULL,
    telefono           VARCHAR2(10 CHAR) NOT NULL,
    edad               INTEGER,
    feccha_nacimiento  DATE,
    direccion          VARCHAR2(30 CHAR) NOT NULL,
    ciudad_residencia  VARCHAR2(20 CHAR) NOT NULL
);
ALTER TABLE paciente ADD CONSTRAINT paciente_pk PRIMARY KEY ( identificacion );

CREATE TABLE vacuna (
    id_vacuna    VARCHAR2(10 CHAR) NOT NULL,
    e_previene   VARCHAR2(20 CHAR) NOT NULL,
    laboratorio  VARCHAR2(20 CHAR) NOT NULL,
    cant_dosis   VARCHAR2(10 CHAR) NOT NULL
);
ALTER TABLE vacuna ADD CONSTRAINT vacuna_pk PRIMARY KEY ( id_vacuna );
ALTER TABLE aplica
    ADD CONSTRAINT aplica_dosis_fk FOREIGN KEY ( dosis_id_dosis )
        REFERENCES dosis ( id_dosis );
ALTER TABLE aplica
    ADD CONSTRAINT aplica_paciente_fk FOREIGN KEY ( paciente_identificacion )
        REFERENCES paciente ( identificacion );
ALTER TABLE dosis
    ADD CONSTRAINT pertenece FOREIGN KEY ( id_vacuna )
        REFERENCES vacuna ( id_vacuna );
```