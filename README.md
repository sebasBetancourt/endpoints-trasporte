
# City Flux
## Diseño reflexivo de endpoints (App de transporte tipo Uber)

### Autor:
*Sebastian Mauricio Betancourt*

### Preguntas:
#### 1. ¿Qué entiendes por “endpoint” en el contexto de una API?
En el contexto de un API, un endpoint es un punto en la direccion web que se agrega a la ruta principal del API, en el cual se encuentran datos, pueden ser publicos o privados, dependiendo de esto se maneja de diferente manera.

#### 2. ¿Cuál es la diferencia entre un endpoint público y uno privado?
La diferencia entre un endpoint privado y publico, es que el publico tiene informacion de lo qeu se necesite pero sin tocar datos delicados del usuario o la base de datos, y el privado tiene informacion delicada y mas que todo se utilizan herramientas para estos endpoints como JWT.


#### 3. ¿Qué información de un usuario consideras confidencial y no debería exponerse?
Yo considero que la informacion confidencial que no se debe compartir, es informacion provada del usuario o informacion con la que se maneje el negocio, estos pueden ser emails, contraseñas, transacciones, pagos, referencias.

#### 4. ¿Por qué es importante definir bien los métodos HTTP (GET, POST, PUT/PATCH, DELETE) en cada endpoint?
Se debe definir bien cada metodo ya que cada uno de estos sirve para una cosa especifica, si no se define bien puede traer problemas a la hora de consultar o incluso a la hora de insertar un dato nuevo.


#### 5. ¿Qué tipo de información requiere autenticación en este sistema?
En este sistema seria para conectar a una base de datos, para que no tenga problemas de hackeo y robo de informacion, tambien a la hora de consultar datos importantes y de cada usuario o propios.

#### 6. ¿Cómo manejarías la seguridad de la ubicación de conductores y pasajeros?
Manejaria la seguridad, teniendo sus datos segun un token especial de cada uno que contenga su informacion privada en un endpoint privado utilizando herramientas como JWT o Ouath2.


#### 7. ¿Qué pasaría si un viaje es solicitado y no hay conductores disponibles? ¿Cómo debería responder la API?
El API debe estar en una espera, no se deben dar datos o manejar los datos mientras no se encuantren conductores, y que cuando haya uno se notifique y mande directamente al API.