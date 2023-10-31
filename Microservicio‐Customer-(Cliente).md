# Customer (Cliente)

<p align="center">
    <img width="70%" src="https://github.com/CodeSystem2022/ChacoDevsTeam_ProyectoIntegradorCuartoSemestre/assets/70241433/c41407f0-9e0e-432a-91c5-461b8429eda3"> 
</p>


### Objetivo: Crear la entidad necesarias para poder abstraer la entidad de un usuario del ecommerce.

#### Entidad: 

La clase Customer representa la entidad de un cliente en el sistema. Contiene información básica sobre un cliente, como su nombre, apellido, dirección, número de celular y dirección de correo electrónico. Además, la clase también registra la fecha y hora de registro del cliente, así como la última fecha y hora de actualización de sus datos.

##### Atributos
- id (long): Identificador único del cliente (clave primaria).
- nombre (String): Nombre del cliente.
- celular (String): Número de celular del cliente.
- apellido (String): Apellido del cliente.
- direccionEnvio (String): Dirección de envío del cliente.
- email (String): Dirección de correo electrónico del cliente.
- contraseña (String): Contraseña del cliente, almacenada de forma segura utilizando el algoritmo de hash BCrypt.
- fechaRegistro (LocalDateTime): Fecha y hora de registro del cliente (se genera automáticamente al crear un nuevo cliente).
- fechaActualizacion (LocalDateTime): Fecha y hora de la última actualización de los datos del cliente (se actualiza automáticamente cuando se modifican 
 los datos del cliente).

##### Métodos

- setContraseña(String contraseña): Método que establece la contraseña del cliente. La contraseña se almacena de forma segura utilizando el algoritmo de hash BCrypt para garantizar la seguridad de las credenciales del cliente.

##### Anotaciones y Librerías

- @Entity: Indica que la clase es una entidad JPA y está mapeada a una tabla en la base de datos.
- @Data: Anotación de Lombok que genera automáticamente los métodos toString(), hashCode(), equals(), getters y setters para los atributos de la clase.
- @NoArgsConstructor: Crea un constructor sin argumentos.
- @AllArgsConstructor: Crea un constructor que incluye todos los atributos de la clase como argumentos.
- @ToString: Genera automáticamente el método toString() para la clase.
- @Id: Indica que el atributo es la clave primaria de la entidad.
- @GeneratedValue: Especifica la estrategia de generación de valores para la clave primaria (en este caso, AUTO, lo que significa que se generan 
  automáticamente).
- @CreationTimestamp: Anotación de Hibernate que establece la fecha y hora de creación de la entidad (se utiliza para el atributo fechaRegistro).
- @UpdateTimestamp: Anotación de Hibernate que establece la fecha y hora de la última actualización de la entidad (se utiliza para el atributo 
 fechaActualizacion).

##### BCryptPasswordEncoder: 

Clase proporcionada por Spring Security para realizar el hash de las contraseñas de forma segura.
Esta clase representa un modelo de datos para los clientes en una aplicación y está diseñada para ser utilizada en un contexto de persistencia de datos, generalmente en una base de datos relacional.

#### Controller:

La clase CustomerRestController es un controlador de Spring que maneja las solicitudes HTTP relacionadas con las operaciones de clientes en el sistema. Este controlador proporciona endpoints para crear, leer, actualizar y eliminar clientes, así como para validar credenciales de usuario.

##### Anotaciones y Librerías:

- @RestController: Indica que la clase es un controlador de Spring y que responde a solicitudes RESTful.
- @CrossOrigin: Permite solicitudes de origen cruzado desde el dominio http://localhost:3000.
- @Autowired: Anotación de Spring que permite la inyección de dependencias automáticamente.
- @GetMapping, @PostMapping, @PutMapping, @DeleteMapping: Anotaciones que mapean las solicitudes HTTP GET, POST, PUT y DELETE a métodos específicos en el controlador.

- ResponseEntity: Representa toda la respuesta HTTP: código de estado, encabezados y cuerpo de la respuesta.

##### Atributos:

customerService (ICostumerService): Interfaz del servicio que proporciona operaciones relacionadas con los clientes. Se inyecta automáticamente en el controlador.

##### Métodos

- findAll() (GET): Método que maneja las solicitudes GET en /customer/listarClientes. Retorna una lista de todos los clientes en la base de datos.
- get(long id) (GET): Método que maneja las solicitudes GET en /customer/buscarId/{id}. Retorna un cliente específico según el ID proporcionado.
- getByNombre(String nombre) (GET): Método que maneja las solicitudes GET en /customer/buscarNombre/{nombre}. Retorna un cliente por su nombre.
- getByApellido(String apellido) (GET): Método que maneja las solicitudes GET en /customer/buscarApellido/{apellido}. Retorna un cliente por su 
 apellido.
- getByEmail(String email) (GET): Método que maneja las solicitudes GET en /customer/buscarEmail/{email}. Retorna un cliente por su dirección de correo 
 electrónico.
- put(long id, Customer input) (PUT): Método que maneja las solicitudes PUT en /customer/modificar/{id}. Modifica un cliente existente según el ID 
 proporcionado y los datos del cliente en el cuerpo de la solicitud.
- post(Customer input) (POST): Método que maneja las solicitudes POST en /customer/nuevoCliente. Crea un nuevo cliente utilizando los datos 
 proporcionados en el cuerpo de la solicitud.
- validarCredenciales(Credencial credencial) (POST): Método que maneja las solicitudes POST en /customer/validarCredenciales. Valida las credenciales 
 del cliente (correo o nombre y contraseña) y retorna un cliente si las credenciales son válidas.
- delete(long id) (DELETE): Método que maneja las solicitudes DELETE en /customer/borrar/{id}. Elimina un cliente según el ID proporcionado.
 
##### Excepciones

- BusinessRuleException: Excepción personalizada que se lanza en caso de errores en las reglas del negocio, como datos faltantes o credenciales incorrectas.

##### Respuestas HTTP

- 200 OK: Se utiliza para respuestas exitosas a las solicitudes GET y PUT. Devuelve el cuerpo de la respuesta con los datos solicitados o modificados.
- 201 Created: Se utiliza para respuestas exitosas a las solicitudes POST. Devuelve el cuerpo de la respuesta con los datos del nuevo cliente creado.
- 204 No Content: Se utiliza cuando no hay datos para devolver en las respuestas GET, indicando que la solicitud se completó con éxito, pero no hay 
 contenido para mostrar.
- 400 Bad Request: Se utiliza cuando hay errores en las solicitudes POST o PUT, indicando que la solicitud del cliente no pudo ser comprendida o procesada.
- 404 Not Found: Se utiliza cuando se solicita un recurso que no existe en la base de datos o cuando no se encuentra el cliente con el ID proporcionado.
- 416 Partial Content: Se utiliza cuando falta alguno de los parámetros requeridos en las solicitudes de validación de credenciales.

Esta clase proporciona un conjunto completo de endpoints para administrar clientes y validar sus credenciales en un sistema de gestión de clientes.

