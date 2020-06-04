# Evitar información redundante
Las relaciones y atributos deben estar incluidas solamente una vez en la base de datos.

# Usar entidades secundarias 
Las entidades secundarias son pequeñas tablas con datos de usados frecuentemente. Por ejemplo, códigos postales, ciudades, entre otros.

# Evitar usar relaciones obligatorias de dos extremos.
Esto es así, ya que cuando se transforma, las relaciones obligatorias crean claves foráneas. Por lo cual habría un punto muerto para incluir **INSERTS**.
