
# Product (Producto)

<p align="center">
    <img width="50%"  src="https://us.123rf.com/450wm/anutaberg/anutaberg1605/anutaberg160500477/57030646-tienda-de-animales-productos-y-fuentes-del-perro-productos-de-la-tienda-para-el-cuidado-del-perro.jpg?>

</p>


#### Objetivo: Crear la entidad necesarias para poder abstraer la entidad de un producto del ecommerce.

#### Entities: 	

La clase Product representa la entidad producto en el sistema. Contiene información básica sobre un producto, como su Id, nombre , tipo y especie de su mascota.

##### Atributos:
-	id (long): Identificador único del producto (clave primaria).
-	código (String) : Código Identificador único del producto.
-	nombre (String): Nombre del producto.
-	precio (double): Valor del producto.
-	tipo (Tipo): Tipo de producto.
-	especie (Especie): Tipo de especie a la que va dirigida el producto.
-	stock (Int): Numero de stock del product.



##### Anotaciones y Librerías 

- @Entity: Indica que la clase es una entidad JPA y está mapeada a una tabla en la base de datos.
- @Data: Anotación de Lombok que genera automáticamente los métodos toString(), hashCode(), equals(), getters y setters para los atributos de la clase.
- @NoArgsConstructor: Crea un constructor sin argumentos.
- @AllArgsConstructor: Crea un constructor que incluye todos los atributos de la clase como argumentos.
- @ToString: Genera automáticamente el método toString() para la clase.
- @Id: Indica que el atributo es la clave primaria de la entidad.
- @GeneratedValue: Especifica la estrategia de generación de valores para la clave primaria (en este caso, AUTO, lo que significa que se generan 
  automáticamente).

#### Controller:

La clase ProductRestController es un controlador de Spring que maneja las solicitudes HTTP relacionadas con las operaciones de clientes en el sistema. Este controlador proporciona endpoints para listar, obtener, modificar, agregar, eliminar, actualizar y obtener el stock de los productos.
##### Anotaciones y Librerías: #

- @RestController: Indica que la clase es un controlador de Spring y que responde a solicitudes RESTful.
- @CrossOrigin: Permite solicitudes de origen cruzado desde el dominio http://localhost:3000.
- @Autowired: Anotación de Spring que permite la inyección de dependencias automáticamente.
- @GetMapping, @PostMapping, @PutMapping, @DeleteMapping: Anotaciones que mapean las solicitudes HTTP GET, POST, PUT y DELETE a métodos específicos en el controlador.

##### Atributos:

productService (ImplProductService): Interfaz del servicio que proporciona operaciones relacionadas con los productos. Se inyecta automáticamente en el controlador.

##### Métodos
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

##### Excepciones
ProductNotFoundException e: Excepción personalizada que se lanza en caso de errores en la actualización de stock de productos.
InsufficientStockException e: Excepción personalizada que se lanza en caso de errores en la actualización de stock de productos.
Exception e: Excepción personalizada que se lanza en caso de errores en la actualización de stock de productos.
Exception be: Excepción personalizada que se lanza en caso de errores en la consulta de stock de productos.


##### Respuestas HTTP
