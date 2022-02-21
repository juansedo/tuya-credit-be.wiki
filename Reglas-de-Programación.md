# Reglas generales

* Siempre usar getters y setters:
  * Porque permiten añadir comportamiento.
  * Así solo existe un único punto de acceso.
  * Atributos siempre privados.
* Coloque la información del autor del código de cada archivo en la parte de arriba de cada archivo (como un comentario).

# Modelos

* Siempre definir setters y getters.
* Poner siempre comentario que indique los atributos de la clase.
* Nombre de modelo siempre en singular.
* Agregar método de validación de campos que se debe llamar antes de crear cada modelo.

# Controladores

* Validaciones no en controlador. Validaciones en modelo:
  * Así siempre valido desde un mismo lugar.
  * Cuando tengo distintos controladores que necesitan validar una misma clase, es mejor que las validaciones estén solo en el modelo.

# Rutas:

* Toda ruta debe estar asociada a un método de algún controlador.
* Siempre seguir el mismo formato de las primeras rutas. Mantener la uniformidad.

