
# Transaction (Transacciones)

<p align="center">
    <img width="50%" src="https://elperuano.pe/fotografia/thumbnail/2022/11/08/000222162M.jpg" 
</p>

## Entities 

### Clase Transaction
La clase Transaction representa una transacción en un sistema de gestión de transacciones. Contiene información sobre la transacción, incluyendo el identificador de la transacción, el identificador del cliente, la fecha de la transacción, el monto, la descripción, el canal de la transacción y una lista de productos asociados a la transacción.

### Atributos

- id (long): Identificador único de la transacción.
- idCliente (long): Identificador del cliente asociado a la transacción.
- fechaTransaccion (Date): Fecha y hora de la transacción en el formato "dd/MM/yyyy HH:mm:ss", en la zona horaria "America/Argentina/Buenos_Aires".
- monto (double): Monto de la transacción.
- descripcion (String): Descripción de la transacción.
- canal (Medio): Medio de la transacción (enum definido en com.utntecnicatura.transaction.utils.enums.Medio).
- producttransactions (List<Producttransaction>): Lista de objetos Producttransaction asociados a la transacción.

### Anotaciones

- @Entity: Indica que esta clase es una entidad que se puede almacenar en una base de datos.
- @Data: Anotación de Lombok que genera automáticamente los métodos toString, equals, hashCode y otros métodos estándar.
- @NoArgsConstructor: Crea un constructor sin argumentos.
- @AllArgsConstructor: Crea un constructor que inicializa todos los atributos de la clase.
- @ToString: Genera un método toString para la clase.
- @Id: Indica que el atributo siguiente es la clave primaria de la entidad.
- @GeneratedValue: Especifica la estrategia de generación de valores para la clave primaria (en este caso, GenerationType.AUTO).
- @CreationTimestamp: Marca el campo de fecha fechaTransaccion para que se actualice automáticamente cuando se crea una nueva transacción.
- @Column: Permite especificar las propiedades de la columna en la base de datos para el campo fechaTransaccion.
- @JsonFormat: Anotación de Jackson que especifica el formato de fecha y hora en la serialización JSON.
- @OneToMany: Indica una relación uno a muchos con la clase Producttransaction.
- fetch = FetchType.LAZY: Especifica que la lista producttransactions se cargará de forma perezosa (lazy) cuando sea necesario.
- mappedBy = "transaction": Especifica el nombre del campo en la clase Producttransaction que mapea esta relación.
- cascade = CascadeType.ALL: Especifica que todas las operaciones de persistencia (crear, actualizar, eliminar) en Transaction se propagarán a 
- Producttransaction.
orphanRemoval = true: Indica que las entidades Producttransaction huérfanas (sin referencia a Transaction) se eliminarán automáticamente de la base de datos.

### Clase: producttransaction:

La clase Producttransaction representa la entidad de un producto asociado a una transacción. Cada instancia de esta clase contiene información sobre el producto, incluyendo su identificador único, cantidad y la transacción a la que está asociado.

- Atributos de la Clase
id (long)

Descripción: Identificador único de la instancia de Producttransaction.
Anotaciones: Está marcado como @Id para indicar que es la clave primaria de la tabla en la base de datos. Además, se genera automáticamente (@GeneratedValue) por la base de datos (tipo de generación: GenerationType.AUTO).

- idProducto (Long)

Descripción: Identificador único del producto asociado a esta transacción.
Anotaciones: Indica el identificador del producto en la base de datos.

- cantidadProducto (Integer)

Descripción: Cantidad del producto asociado a la transacción.
Anotaciones: Indica la cantidad de este producto incluido en la transacción.

- transaction (Transaction)

Descripción: Transacción a la que está asociado este producto.
Anotaciones: Está marcado como una relación @ManyToOne que indica que muchos Producttransaction pueden estar asociados con una sola Transaction. La anotación @JoinColumn especifica la columna de la base de datos que se utilizará para la asociación.

- Anotaciones y Uso de Lombok

@Entity
Descripción: Indica que esta clase es una entidad que será mapeada a una tabla en la base de datos.
@Data
Descripción: Es una anotación de Lombok que genera automáticamente los métodos toString(), equals(), hashCode(), getter y setter para todos los campos de la clase. Esto reduce la necesidad de escribir código boilerplate.

- Relación entre Clases

Relación con la Clase Transaction: La clase Producttransaction tiene una relación @ManyToOne con la clase Transaction. Esto significa que múltiples instancias de Producttransaction pueden estar asociadas con una instancia de Transaction. La anotación @JoinColumn especifica la columna en la tabla Producttransaction que contiene el identificador de la transacción asociada.

- Consideraciones de Uso
Esta clase representa un producto específico incluido en una transacción.

La anotación @JsonIgnore en el campo transaction evita la recursión infinita al serializar objetos JSON, lo que podría ocurrir debido a la relación bidireccional entre Transaction y Producttransaction.

Al usar Lombok con @Data, se generan automáticamente los métodos comunes necesarios para la manipulación de objetos, lo que simplifica el código y mejora la legibilidad.

## Controller

### TransactionRestController

La clase TransactionRestController es un controlador Spring que maneja las operaciones relacionadas con las transacciones. Este controlador proporciona puntos finales (endpoints) para realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) en objetos de tipo Transaction.

### Atributos

- utilsTransaction (UtilsTransaction): Una instancia de la clase UtilsTransaction que proporciona utilidades relacionadas con las transacciones.
- iTransactionService (ITransactionService): Una instancia de la interfaz ITransactionService que define métodos para manipular las transacciones.
- logger (Logger): Una instancia del registrador de eventos (Logger) de SLF4J para realizar registros de eventos en el controlador.

### Anotaciones

- @CrossOrigin(origins = "http://localhost:3000", maxAge = 3600): Permite solicitudes desde el origen http://localhost:3000 con un tiempo máximo de caché de 3600 segundos (1 hora).
- @RestController: Indica que la clase es un controlador REST que maneja las solicitudes HTTP y devuelve respuestas JSON.
- @RequestMapping("/transaction"): Especifica la ruta base para todas las solicitudes manejadas por este controlador.

### Métodos
- GET /listarTransacciones: Recupera y devuelve una lista de todas las transacciones almacenadas en la base de datos. Retorna una lista de objetos Transaction en forma de JSON.
- GET /transacciones/{id}: Recupera y devuelve una transacción específica por su ID. Retorna un objeto Transaction en forma de JSON.
- GET /transaccionesCliente/{id}: Recupera y devuelve todas las transacciones asociadas a un cliente específico por su ID. Retorna una lista de objetos Transaction en forma de JSON.
- PUT /modificarTransaccion/{id}: Modifica una transacción existente con la información proporcionada en el cuerpo de la solicitud. Retorna la transacción modificada en forma de JSON.
- POST /nuevaTransaccion: Crea una nueva transacción con la información proporcionada en el cuerpo de la solicitud. Retorna la transacción creada en forma de JSON.
- DELETE /borrarTransaccion/{id}: Elimina una transacción existente por su ID. Retorna una respuesta HTTP 200 si la transacción se elimina correctamente, o una respuesta HTTP 404 si la transacción no se encuentra.

### Manejo de Excepciones

- BusinessRuleException: Se lanza cuando se viola una regla de negocio durante la ejecución de una operación relacionada con las transacciones.
UnknownHostException: Se lanza cuando no se puede determinar la dirección IP de un host dado.

### Registros de Eventos

El controlador utiliza el objeto logger para registrar eventos como consultas de transacciones, creación, modificación y eliminación de transacciones. Estos registros proporcionan información útil para el seguimiento y la depuración del sistema.
Este controlador proporciona una interfaz RESTful para gestionar transacciones y está diseñado para funcionar con solicitudes HTTP realizadas por clientes, como aplicaciones web o dispositivos móviles. Las operaciones CRUD permiten a los usuarios interactuar con las transacciones almacenadas en la aplicación, mientras que los registros de eventos facilitan el seguimiento del comportamiento del sistema.

## Clase MicroserviceClients

La clase MicroserviceClients es una clase de utilidad que maneja las interacciones con microservicios externos relacionados con clientes y productos. Estos microservicios proporcionan funcionalidades como buscar clientes por ID, obtener información del producto, y actualizar el stock del producto. A continuación, se detalla la funcionalidad y las características clave de esta clase:

### Atributos

- CUSTOMER_CONNECTION (String): URL base del microservicio de clientes.
- PRODUCT_CONNECTION (String): URL base del microservicio de productos.
- webClientBuilder (WebClient.Builder): Constructor del cliente WebClient utilizado para realizar solicitudes HTTP a los microservicios.

### Métodos

- public JsonNode getClienteConnection(long id) throws UnknownHostException: Realiza una solicitud GET al microservicio de clientes para obtener un cliente por su ID. Retorna un objeto JsonNode que representa la respuesta JSON del microservicio.

- public JsonNode getProductConnection(Long id) throws UnknownHostException: Realiza una solicitud GET al microservicio de productos para obtener un producto por su ID. Retorna un objeto JsonNode que representa la respuesta JSON del microservicio.

- public JsonNode updateStockProductConnection(String id, String cantidad) throws UnknownHostException: Realiza una solicitud POST al microservicio de productos para actualizar el stock de un producto específico. Toma un ID de producto y una cantidad como parámetros y retorna un objeto JsonNode que representa la respuesta JSON del microservicio.

- public JsonNode getProductByIdAndQuantity(Long id, int quantity): Realiza una solicitud POST al microservicio de productos para actualizar el stock de un producto específico. Toma un ID de producto y una cantidad como parámetros y retorna un objeto JsonNode que representa la respuesta JSON del microservicio.

### Manejo de Excepciones

- UnknownHostException: Se lanza cuando no se puede determinar la dirección IP del host del microservicio.
Configuración de Conexión
La clase configura un cliente HttpClient de Reactor Netty con opciones específicas, como el tiempo de espera de conexión y el tiempo de espera de lectura/escritura.

### Funcionalidad General

La clase utiliza el framework WebClient de Spring Web Reactive para realizar solicitudes HTTP a los microservicios. Se gestionan los encabezados, los parámetros de solicitud y los datos del cuerpo utilizando WebClient.
Registros de Eventos

La clase utiliza el objeto logger para registrar eventos, incluyendo el estado de la conexión con los microservicios (éxito o error) y los detalles de las solicitudes y respuestas HTTP.

Esta clase facilita la integración y la comunicación con microservicios externos, permitiendo a la aplicación interactuar de manera eficaz con sistemas externos para realizar operaciones específicas. El manejo adecuado de excepciones y los registros detallados hacen que esta clase sea robusta y fácil de mantener.

## ITransactionService e ImplTransactionService

### Interfaz ITransactionService

La interfaz ITransactionService define los métodos que deben ser implementados por cualquier servicio relacionado con la gestión de transacciones en la aplicación. Estos métodos proporcionan operaciones CRUD (Crear, Leer, Actualizar, Eliminar) sobre objetos de tipo Transaction.

### Métodos de la Interfaz

- save(Transaction transaction) throws UnknownHostException, BusinessRuleException

- Descripción: Guarda una nueva transacción en la base de datos.
- Parámetros: 
- transaction (Transaction): Objeto de tipo Transaction que representa la transacción a ser guardada.

### Excepciones:

- UnknownHostException: Se lanza cuando no se puede determinar la dirección IP del host durante la operación de guardado.
- BusinessRuleException: Se lanza cuando se viola una regla de negocio durante la operación de guardado.

- List<Transaction> findAll()

Descripción: Recupera todas las transacciones almacenadas en la base de datos.
Retorno: Lista de objetos de tipo Transaction que representan todas las transacciones almacenadas.

- Optional<Transaction> findById(Long id)

Descripción: Recupera una transacción por su ID.
Parámetros:
id (Long): Identificador único de la transacción.
Retorno: Objeto Optional que contiene la transacción encontrada (si existe).

- List<Transaction> findTransactionByIdCustomer(Long idCustomer) throws BusinessRuleException

Descripción: Recupera todas las transacciones asociadas a un cliente específico por su ID.
Parámetros:
idCustomer (Long): Identificador único del cliente.

- Excepciones:
BusinessRuleException: Se lanza cuando no se encuentran transacciones asociadas al cliente proporcionado.
Retorno: Lista de objetos de tipo Transaction que representan las transacciones asociadas al cliente.
Transaction put(Transaction input) throws BusinessRuleException
Descripción: Actualiza una transacción existente con nueva información.

- Parámetros:
input (Transaction): Objeto de tipo Transaction con los datos actualizados.
Excepciones:
BusinessRuleException: Se lanza cuando se viola una regla de negocio durante la operación de actualización.
Retorno: Objeto de tipo Transaction que representa la transacción actualizada.

- void delete(Transaction transaction)

Descripción: Elimina una transacción existente de la base de datos.
Parámetros:
transaction (Transaction): Objeto de tipo Transaction que representa la transacción a ser eliminada.

### Clase ImplTransactionService

La clase ImplTransactionService implementa la interfaz ITransactionService y proporciona la lógica concreta para las operaciones definidas en la interfaz.

### Métodos de la Clase

- findById(Long id)

Descripción: Implementación del método para recuperar una transacción por su ID.

- findTransactionByIdCustomer(Long idCustomer) throws BusinessRuleException

Descripción: Implementación del método para recuperar transacciones por el ID del cliente asociado.

- save(Transaction transaction) throws UnknownHostException, BusinessRuleException

Descripción: Implementación del método para guardar una nueva transacción. También valida el cliente y los productos asociados antes de guardar la transacción.

- findAll()

Descripción: Implementación del método para recuperar todas las transacciones.

- put(Transaction input) throws BusinessRuleException

Descripción: Implementación del método para actualizar una transacción existente con nuevos datos. También valida el monto antes de la actualización.

- delete(Transaction transaction)

Descripción: Implementación del método para eliminar una transacción existente.

### Atributos Autowired

- transactionRepository (TransactionRepository): Repositorio para acceder a la base de datos y realizar operaciones CRUD en las transacciones.
- utilsTransaction (UtilsTransaction): Clase de utilidad para realizar validaciones relacionadas con las transacciones.
- logger (Logger): Instancia del registrador de eventos (Logger) de SLF4J para realizar registros de eventos en la clase.

Esta implementación proporciona una funcionalidad robusta para manejar las transacciones, incluyendo la validación de clientes y productos, la recuperación y la actualización de transacciones existentes, y la eliminación de transacciones de la base de datos. Además, se incluyen registros detallados de eventos para facilitar el seguimiento y la depuración del sistema.

### UtilsTransaction:

La clase UtilsTransaction contiene métodos utilitarios para validar transacciones y gestionar la interacción con microservicios externos relacionados con clientes y productos. Estos métodos se utilizan para verificar el stock de productos, validar el monto de la transacción y asegurarse de que tanto el cliente como los productos asociados a la transacción sean válidos y tengan suficiente stock disponible.

### Métodos de la Clase

- public boolean validarStock(Transaction transaction, JsonNode jsonTransaction)

Descripción: Valida si hay suficiente stock disponible para los productos asociados a la transacción.
Parámetros:
transaction (Transaction): Objeto de tipo Transaction que contiene la información de la transacción.
jsonTransaction (JsonNode): Objeto JSON que representa la información del producto asociado a la transacción.
Retorno: Devuelve true si hay suficiente stock, false si no.

- public boolean validarMonto(double amount)

Descripción: Valida si el monto de la transacción es válido (mayor o menor que cero).
Parámetros:
amount (double): Monto de la transacción a ser validado.
Retorno: Devuelve true si el monto es válido, false si no.

- public void validarCliente(Transaction transaction) throws UnknownHostException, BusinessRuleException

Descripción: Valida si el cliente asociado a la transacción es válido y existe en el sistema.
Parámetros:
transaction (Transaction): Objeto de tipo Transaction que contiene la información de la transacción.
Excepciones:
UnknownHostException: Se lanza cuando no se puede determinar la dirección IP del host durante la validación.
BusinessRuleException: Se lanza cuando el cliente no es válido y no existe en el sistema.

- public void validarProductos(Transaction transaction) throws UnknownHostException, BusinessRuleException

Descripción: Valida si los productos asociados a la transacción son válidos y tienen suficiente stock.
Parámetros:
transaction (Transaction): Objeto de tipo Transaction que contiene la información de la transacción.
Excepciones:
UnknownHostException: Se lanza cuando no se puede determinar la dirección IP del host durante la validación.
BusinessRuleException: Se lanza cuando los productos no son válidos o no tienen suficiente stock.

- Dependencias

MicroserviceClients (Autowired): Una instancia del servicio MicroserviceClients se inyecta para interactuar con microservicios externos relacionados con clientes y productos.

- Consideraciones Adicionales

La clase es anotada con @Component, lo que indica que puede ser escaneada automáticamente por Spring como un componente y se puede inyectar en otras clases.
Esta clase proporciona una funcionalidad esencial para asegurar que las transacciones se realicen correctamente, verificando la validez de los clientes y productos, así como la disponibilidad de stock. También se encarga de interactuar con los microservicios externos para obtener y actualizar información relevante. Las excepciones lanzadas proporcionan información detallada sobre los problemas encontrados durante las validaciones, lo que facilita la identificación y solución de problemas en el sistema.

### Enum: Medio

El enum Medio define diferentes tipos de medios de pago que pueden utilizarse en una transacción. Cada tipo de medio de pago tiene un código y una descripción asociados. Los enums son una forma efectiva de representar un conjunto fijo de valores constantes dentro de un programa.

- Valores del Enum

MERCADO_PAGO

Código: "01"
Descripción: Representa el medio de pago a través del servicio Mercado Pago.

TARJETA_CREDITO

Código: "02"
Descripción: Representa el medio de pago a través de tarjeta de crédito.

EFECTIVO

Código: "03"
Descripción: Representa el medio de pago en efectivo.

- Métodos y Propiedades del Enum

private final String codigo: Almacena el código asociado al medio de pago. Es privado para evitar modificaciones externas.
private final String descripcion: Almacena la descripción del medio de pago. También es privado y constante.
public String getCodigo(): Método público que devuelve el código asociado al medio de pago.
public String getDescripcion(): Método público que devuelve la descripción del medio de pago.