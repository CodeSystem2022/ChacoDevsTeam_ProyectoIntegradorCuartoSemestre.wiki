
# Product (Producto)

<p align="center">
    <img width="50%"  src="https://us.123rf.com/450wm/anutaberg/anutaberg1605/anutaberg160500477/57030646-tienda-de-animales-productos-y-fuentes-del-perro-productos-de-la-tienda-para-el-cuidado-del-perro.jpg?>

</p>


-----


### Objetivo: 

#### Entities: 


##### Atributos:

id (long): Identificador único del cliente (clave primaria).
nombre (String): Nombre del producto.
tipo (String): Tipo de producto.
especie (String): especie de la mascota.



##### Anotaciones y Librerías #

- @Entity: Indica que la clase es una entidad JPA y está mapeada a una tabla en la base de datos.
- @Data: Anotación de Lombok que genera automáticamente los métodos toString(), hashCode(), equals(), getters y setters para los atributos de la clase.
- @NoArgsConstructor: Crea un constructor sin argumentos.
- @AllArgsConstructor: Crea un constructor que incluye todos los atributos de la clase como argumentos.
- @ToString: Genera automáticamente el método toString() para la clase.
- @Id: Indica que el atributo es la clave primaria de la entidad.
- @GeneratedValue: Especifica la estrategia de generación de valores para la clave primaria (en este caso, AUTO, lo que significa que se generan 
  automáticamente).

#### Controller:

La clase ProductRestController 

##### Anotaciones y Librerías: #

- @RestController: Indica que la clase es un controlador de Spring y que responde a solicitudes RESTful.
- @CrossOrigin: Permite solicitudes de origen cruzado desde el dominio http://localhost:3000.
- @Autowired: Anotación de Spring que permite la inyección de dependencias automáticamente.
- @GetMapping, @PostMapping, @PutMapping, @DeleteMapping: Anotaciones que mapean las solicitudes HTTP GET, POST, PUT y DELETE a métodos específicos en el controlador.

##### Atributos:

customerService (ICostumerService): Interfaz del servicio que proporciona operaciones relacionadas con los clientes. Se inyecta automáticamente en el controlador.

##### Respuestas HTTP

- 200 OK: Se utiliza para respuestas exitosas a las solicitudes GET y PUT. Devuelve el cuerpo de la respuesta con los datos solicitados o modificados.
- 201 Created: Se utiliza para respuestas exitosas a las solicitudes POST. Devuelve el cuerpo de la respuesta con los datos del nuevo cliente creado.
- 204 No Content: Se utiliza cuando no hay datos para devolver en las respuestas GET, indicando que la solicitud se completó con éxito, pero no hay 
 contenido para mostrar.
- 400 Bad Request: Se utiliza cuando hay errores en las solicitudes POST o PUT, indicando que la solicitud del cliente no pudo ser comprendida o procesada.
- 404 Not Found: Se utiliza cuando se solicita un recurso que no existe en la base de datos o cuando no se encuentra el cliente con el ID proporcionado.
- 416 Partial Content: Se utiliza cuando falta alguno de los parámetros requeridos en las solicitudes de validación de credenciales.

Esta clase proporciona un conjunto completo de endpoints para administrar clientes y validar sus credenciales en un sistema de gestión de clientes.

#### Service

##### ICostumerService:
La interfaz  define los métodos que deben ser implementados para realizar operaciones relacionadas con la entidad Customer. Proporciona una abstracción de los servicios que se pueden realizar en un cliente, como buscar por diferentes atributos, validar credenciales, y operaciones CRUD (crear, leer, actualizar, eliminar).

#### Clase CostumerServiceImpl (Implementación de ICostumerService)

##### Descripción

La clase CostumerServiceImpl implementa la interfaz ICostumerService proporcionando lógica concreta para las operaciones definidas en la interfaz. Esta clase interactúa con la base de datos a través del repositorio CustomerRepository para llevar a cabo las operaciones CRUD y las validaciones necesarias.

##### Atributos #

- ProductRepository (ProductRepository): Repositorio que permite la interacción con la base de datos para la entidad Product.

##### Métodos #

- findById(long id): Implementación del método findById de la interfaz. Utiliza el repositorio para encontrar un cliente por su ID.
- findAll(): Implementación del método findAll de la interfaz. Utiliza el repositorio para recuperar todos los productos.
- get(long id) : Implementación del método get de la interfaz. Recupera un cliente por su ID y lanza una excepción si no se encuentra.
- getByNombre(String nombre): Implementación del método getByNombre de la interfaz. Recupera un producto por su nombre y lanza una excepción si no se encuentra.
- getProductoByAnyName(String nombre): Implementación del método getProductoByAnyName de la interfaz. Recupera un producto por su nombre y lanza una excepción si no se encuentra.
- getProductoByTipo(String tipo): Implementación del método getProductoByTipo de la interfaz. Recupera un producto por su tipo y lanza una excepción si no se encuentra.
- getProductoByEspecie(String tipo): Implementación del método getProductoByEspecie de la interfaz. Recupera un producto por su tipo y lanza una excepción si no se encuentra.
- put(long id, Product input) throws ProductException: Implementación del método put de la interfaz. Actualiza un producto existente y lanza una excepción si no se encuentra.
- post(Product input): Implementación del método post de la interfaz. Crea un nuevo Producto.
- delete(Long id): Implementación del método delete de la interfaz. Elimina un producto por su ID y lanza una excepción si no se encuentra.
-updateStockProduct(Long productId): Implementación del método updateStockProduct de la interfaz. Actualiza el stock de un producto por su ID y lanza una excepción si no se encuentra.
-consultarStockProduct(Long productId): Implementación del método consultarStockProduct de la interfaz. Consulta el stock de un producto por su ID y lanza una excepción si no se encuentra.

##### Excepciones #

- ProductException: Excepción personalizada que se lanza en caso de errores en las reglas del negocio, como datos faltantes o credenciales incorrectas.
- ProductNotFoundException: Excepción personalizada que se lanza en caso de no encontrar el producto.
- InsufficientStockException: Excepción personalizada que se lanza en caso de faltante de stock de algun producto.

##### Anotaciones ?

- @Autowired: Anotación de Spring que permite la inyección automática de dependencias en el atributo customerRepository.
Respuestas HTTP
- 200 OK: Se utiliza para respuestas exitosas a las solicitudes GET, PUT y POST. Devuelve el cuerpo de la respuesta con los datos solicitados o modificados.
- 201 Created: Se utiliza para respuestas exitosas a las solicitudes POST. Devuelve el cuerpo de la respuesta con los datos del nuevo cliente creado.
- 404 Not Found: Se utiliza cuando se solicita un recurso que no existe en la base de datos.
- 412 Precondition Failed: Se utiliza cuando no se cumplen las condiciones previas para realizar una operación, como cuando se intenta actualizar o eliminar un cliente que no existe.
- 500 Internal Server Error: Se utiliza para errores internos del servidor que no están relacionados con las solicitudes del cliente.

#### Clase CustomerRepository

##### Descripción #

La clase ProductRepository es una interfaz de repositorio de Spring Data JPA que define métodos para realizar operaciones de consulta en la entidad Product. Proporciona métodos para buscar productos por su nombre, id, tipo, especie y nombre del producto . Esta interfaz extiende JpaRepository, lo que significa que hereda métodos para realizar operaciones CRUD básicas en la entidad Product, como guardar, eliminar y recuperar registros.

##### Anotaciones #
-  @Query("SELECT c FROM Product c WHERE c.nombre = ?1"): Anotación que especifica una consulta JPQL para el método findByNombre. La consulta busca un producto cuyo nombre coincida con el parámetro proporcionado.
-  @Query("SELECT stock FROM Product c WHERE c.id = ?1"): Anotación que especifica una consulta JPQL para el método findStockById. La consulta busca un producto cuyo id coincida con el parámetro proporcionado.
-  @Query("SELECT c FROM Product c WHERE c.tipo = ?1"): Anotación que especifica una consulta JPQL para el método findProductByTipo. La consulta busca un oproducto cuya dirección de tipo coincida con el parámetro proporcionado.
-  @Query("SELECT c FROM Product c WHERE c.especie = ?1"): Anotación que especifica una consulta JPQL para el método findProductByEspecie. La consulta busca un producto cuya especie coincida con el parámetro proporcionado.
-  @Query("SELECT c FROM Product c WHERE c.nombre LIKE %?1%"): Anotación que especifica una consulta JPQL para el método findAnyProductByNombre. La consulta busca un producto cuya marca coincida con el parámetro proporcionado.

##### Herencia #

JpaRepository<Product, Long>: Interfaz que extiende PagingAndSortingRepository e CrudRepository. Proporciona métodos genéricos para realizar operaciones CRUD en la entidad Product y métodos adicionales para paginación y ordenación si es necesario.
Esta interfaz de repositorio proporciona una capa de abstracción sobre la base de datos para realizar operaciones de consulta en la entidad Product de manera sencilla y eficiente, utilizando consultas personalizadas y métodos heredados de Spring Data JPA.

#### Exception Handler

##### Clase ApiExceptionHandler

##### Descripción #

La clase ApiExceptionHandler es un controlador de manejo de excepciones (@RestControllerAdvice) que se encarga de manejar las excepciones lanzadas durante las operaciones en la API. Proporciona métodos para manejar excepciones específicas y transformarlas en respuestas HTTP estandarizadas con códigos de estado y mensajes descriptivos.


##### Anotaciones #

- @RestControllerAdvice: Indica que la clase es un controlador de manejo de excepciones que se aplica a todos los controladores de la aplicación.

##### Respuestas HTTP

- 206 Partial Content: Se utiliza cuando la solicitud del cliente está parcialmente cumplida. En este caso, puede deberse a un error de conexión.
- 404 Not Found: Se utiliza cuando se solicita un recurso que no existe en la API.
- 400 Bad Request: Se utiliza cuando hay errores en la solicitud del cliente, como datos inválidos.

#### Clase BusinessRuleException

##### Descripción

La clase BusinessRuleException es una excepción personalizada que representa errores relacionados con reglas de negocio en la aplicación. Permite especificar un código de error, un mensaje descriptivo y un código de estado HTTP que se enviará al cliente en caso de esta excepción.

##### Atributos
- id (long): Identificador asociado con la excepción (opcional).
- code (String): Código de error que identifica la naturaleza del problema.
- httpStatus (HttpStatus): Código de estado HTTP que se enviará al cliente en la respuesta.

##### Métodos
- BusinessRuleException(long id, String code, String message, HttpStatus httpStatus): Constructor que permite inicializar la excepción con un ID, un código de error, un mensaje descriptivo y un código de estado HTTP.
- BusinessRuleException(String code, String message, HttpStatus httpStatus): Constructor que permite inicializar la excepción con un código de error, un mensaje descriptivo y un código de estado HTTP.
- getId(): long: Método que devuelve el ID asociado con la excepción.
- getCode(): String: Método que devuelve el código de error de la excepción.
- getHttpStatus(): HttpStatus: Método que devuelve el código de estado HTTP de la excepción.

Esta clase proporciona una forma estructurada de manejar errores específicos de negocio en la aplicación, permitiendo una mejor comunicación entre el servidor y el cliente en situaciones donde las reglas de negocio no se cumplen.























































































































































