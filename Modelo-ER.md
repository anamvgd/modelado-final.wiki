# Diseño de una base de datos: requerimientos.

## 1. Requerimientos
Para satisfacer los requerimientos de información de una organización, es necesario previamente
haber entrevistado a los usuarios finales del aplicativo, esto con la finalidad de tener un formato formal con la especificación de los requerimientos, los cuales pueden consistir en: datos a procesar,
relaciones naturales y el software en el que se desea implementar.

## 2. Diseño lógico
Es deseable que en este paso se muestren la totalidad de los datos y relaciones recolectadas en el paso
anterior, esto se puede hacer mediante lenguajes tales como UML o ER.

### 2.1 Modelo conceptual de los datos
Una vez escogido el lenguaje en el cual se hizo un bosquejo de los requerimientos, se procede a analizar
de manera exhaustiva los datos, para así determinar todas las posibles relaciones y tipos de estas, esto
se puede hacer en lenguaje natural.

### 2.2 Vista integrada
Como todo proceso de software, el del diseño de una base de datos también es un trabajo en equipo, por ende
pueden surgir diferentes perspectivas para llegar a una solución óptima, lo cual puede derivar en redundancias y/o 
inconsistencias. Para no incurrir en estos errores lo más acertado es tener una sola vista global, que debe ser 
con la semántica ER.

### 2.3 Normalización de tablas
Este paso consiste en: simplificar los campos de un registro buscando que estos sean atómicos, eliminar las relaciones
cuyos datos no dependan enteramente de la PK del registro, y por último eliminar relaciones con dependencias transitivas.

## 3. Diseño físico 
Una vez terminado el diseño lógico y normalizadas las tablas se empieza a definir como será el almacenamiento y acceso a los datos para que la base de datos pueda rendir de acuerdo a lo esperado.

## 4. Implementación, monitoreo y modificación
Ya completado el diseño la base de datos se crea la base de datos mediante el lenguaje DDL, posteriormente se podrá consultar y actualizar la base de datos con el lenguaje DML. Cuando entre en operación la base de datos se monitorea si su rendimiento es el esperado, si el usuario final está satisfecho, en caso de que sea lo contrario se deben hacer modificaciones.

# Elementos de un modelo conceptual: entidades, atributos, relaciones.

## 1. Entidades
Estas son los principales objetos de datos de los cuales se desean almacenar información,
suelen representar elementos de la vida real tales como: personas, lugares, cosas, entre otros.
	
## 2. Atributos
Características únicas de las entidades que brindan una descripción de estas. A una ocurrencia 
(o instancia) de un atributo en una relación o entidad se le conoce como *valor de atributo*.
Existen dos tipos de atributos:

**Identificador/llave**: detalla una característica única de una entidad. Pueden existir más de un
identificador en una entidad.
	
**Descriptor**: detalla una característica no única de una entidad.
	
## 3. Relaciones
Representan asociaciones del mundo real entre una o más entidades, no tiene existencia física o
conceptual, pues depende de las asociaciones entre entidades. Las relaciones se describen en:
grado, conectividad y existencia.
### 3.1 Roles 
También conocidas como relación recursiva o uniaria, es una relación entre una misma entidad.

### 3.2 Participación de una entidad en una relación
Cuando nos referimos a la participación de una entidad en una relación, nos remitimos a dos posibilidades *opcional* y *mandatoria*

**Opcional**: esto sucede cuando la ocurrencia de una relación no necesita existir siempre.

**Mandatoria**: cuando la ocurrencia de una relación siempre existe.

### 3.3 Cardinalidad de una entidad en una relación
La cardinalidad de una entidad en una relación determina la ocurrencia de una entidad a otra con la que está asociada.
<<<<<<< HEAD
Hay dos posibles valores *uno* y *muchos*, juntando estas obtenemos tres posibilidades: *uno-a-uno*, *uno-a-muchos* y *muchos-amuchos*.

=======
Hay dos posibles valores *uno* y *muchos*, juntando estas obtenemos tres posibilidades: *uno-a-uno*, *uno-a-muchos* y *muchos-a-muchos*.
>>>>>>> 0117c9289ff861f8058bb6cab17eeef52a2a6548
	
# Explicar el proceso para hacer un modelo conceptual usando un ejemplo

Para realizar un modelo conceptual, primeramente se necesita un enunciado. 

> *Credits Sort*, una micro empresa, con 3 años de antigüedad, ubicada en el oriente de la ciudad de Cali, se dedica a vender electrodomésticos a crédito.

> La empresa lleva su sistema de ventas en un libro, por lo tanto ha decidido dar el salto hacia lo digital, es por eso que todos los datos alojados en este libro se desean trasladar a un base de datos con las siguiente especificaciones: registrar datos de los clientes tales como, número de identificación, nombre, apellidos, teléfono y dirección. Una vez registrado el cliente, este podrá comprar uno o más artículos, del artículo es necesario saber: su código, descripción, precio y unidades en stock. De la compra se desea almacenar: la fecha de la misma y las unidades compradas.

>Adaptado de: [gestionbasesdatos.readthedocs.io](https://gestionbasesdatos.readthedocs.io/es/latest/Tema2/Actividades.html#obten-el-diagrama-relacional-a-partir-el-e-r-obtenido-en-la-cuestion-8)

Una vez que tengamos el enunciado procedemos a identificar las posibles entidades y relaciones, esto se puede lograr resaltando todos los sustantivos presentes en el enunciado, en este primer filtro tenemos entidades candidatas.

Para este sencillo ejemplo, las posibles identidades serían: *Cliente*, *Compra*, *Artículo* y *Libro*.

Ahora bien, para determinar que una entidad candidata, en efecto es una entidad a modelar, recurrimos otra vez al enunciado, en este verificamos si, el sustantivo descrito, representa un objeto, lugar o cosa y que a su vez tenga atributos y un identificador.

Así, las entidades en este ejemplo sería: *Cliente* y *Artículo*. *Libro* y *Compra* se descartan, ya que: la primera no tiene atributos y la segunda, si bien tiene atributos no tiene un identificador, por ende es una relación. 

Para el siguiente paso, se hará una matriz con las entidades en el que cada espacio será como se relacionan estas.

|  | **Cliente**| **Artículo** |
| ----------- | ----------- | ----------- |
| **Cliente** |  | Compra un |
| **Artículo** | Es comprado por | |

Finalmente se diagraman las entidades, atributos, relaciones y cardinalidades que se obtuvieron del paso anterior.
![Diagrama](diagramaConceptual.png)


