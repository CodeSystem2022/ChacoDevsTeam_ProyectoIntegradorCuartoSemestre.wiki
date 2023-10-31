# Admin server (Administration)

<p align="center">
    <img width="70%" src="https://github.com/CodeSystem2022/ChacoDevsTeam_ProyectoIntegradorCuartoSemestre/assets/70241433/45e9b151-0869-45e6-a5bf-136063dfc999"> 
</p>

## Introducción a Spring Boot Admin Server

Spring Boot Admin es una herramienta que proporciona una interfaz de usuario para administrar y supervisar aplicaciones basadas en Spring Boot. Con Spring Boot Admin Server, puedes monitorear el estado, la salud, las métricas y los registros de múltiples aplicaciones Spring Boot desde una sola ubicación. Facilita la gestión centralizada de aplicaciones, especialmente en entornos de microservicios.

## Configuración Básica del Servidor

Para crear un servidor de Spring Boot Admin, necesitas seguir estos pasos:

## Dependencias Maven/Gradle

Agrega la siguiente dependencia en tu archivo pom.xml (para Maven) para incluir Spring Boot Admin Server en tu proyecto:

            <dependencies>
		<dependency>
			<groupId>de.codecentric</groupId>
			<artifactId>spring-boot-admin-starter-server</artifactId>
			<version>${spring-boot-admin.version}</version>
		</dependency>
		<dependency>
			<groupId>de.codecentric</groupId>
			<artifactId>spring-boot-admin-starter-client</artifactId>
			<version>${spring-boot-admin.version}</version>
		</dependency>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-security</artifactId>
		</dependency>
		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>javax.servlet-api</artifactId>
			<version>4.0.1</version>
			<scope>compile</scope>
		</dependency>
	</dependencies>

## Anotación y Configuración del Servidor

En tu clase principal de Spring Boot, agrega las siguientes anotaciones para habilitar el servidor de Spring Boot Admin:

     @EnableAdminServer
     @SpringBootApplication
     @EnableWebSecurity
     @EnableAutoConfiguration(exclude = ReactiveManagementWebSecurityAutoConfiguration.class)
     @Configuration
     public class AdminserverApplication {
           public static void main(String[] args) {
		 SpringApplication.run(AdminserverApplication.class, args);
	 }
	.....
     }

## Configuración de las Aplicaciones Cliente

Para que las aplicaciones Spring Boot se registren en el servidor de administración, asegúrate de que tengan la siguiente dependencia y configuración:

- Dependencia Maven: 

         <dependency>
		<groupId>de.codecentric</groupId>
		<artifactId>spring-boot-admin-starter-client</artifactId>
		<version>${spring-boot-admin.version}</version>
	     </dependency>

## Configuración de la Aplicación Cliente

En el archivo application.yml de la aplicación cliente, agrega la URL del servidor de administración:

     server:

       port: 8762

     spring:

       application:

         name: admin-server

     eureka:

       instance:

         leaseRenewalIntervalInSeconds: 10

         health-check-url-path: /actuator/health

         metadata-map:

           startup: ${random.int} 

       client:

         registryFetchIntervalSeconds: 5

         serviceUrl:

           defaultZone: ${EUREKA_SERVER:http://localhost:8761/eureka}

    management:

     endpoints:

       web:

         exposure:

           include: "*"

     endpoint:

       env:

         show-values: always

       configprops:

         show-values: always

## Acceso a la Interfaz de Usuario

Después de configurar el servidor de Spring Boot Admin y las aplicaciones clientes, puedes acceder a la interfaz de usuario del servidor en la siguiente 

URL: http://localhost:8762/wallboard

![image](https://github.com/CodeSystem2022/ChacoDevsTeam_ProyectoIntegradorCuartoSemestre/assets/70241433/4215b912-0300-4dd0-8a07-e8cf19878261)

Desde esta interfaz, puedes ver el estado, las métricas, los registros y más detalles de las aplicaciones registradas.

## Ventajas de Spring Boot Admin Server

- Supervisión Centralizada: Permite supervisar varias aplicaciones Spring Boot desde una sola ubicación, facilitando la gestión y la monitorización.

- Visibilidad de Métricas y Estado: Proporciona información detallada sobre las métricas de las aplicaciones, como el uso de memoria, las solicitudes HTTP y mucho más.

![image](https://github.com/CodeSystem2022/ChacoDevsTeam_ProyectoIntegradorCuartoSemestre/assets/70241433/41831d0b-9b47-4fca-9a26-af324a31f416)


- Alertas y Notificaciones: Puedes configurar alertas para eventos específicos, como caídas de servicio o altas cargas, y recibir notificaciones en consecuencia.

![image](https://github.com/CodeSystem2022/ChacoDevsTeam_ProyectoIntegradorCuartoSemestre/assets/70241433/82ee0ccf-ebd3-46b7-aca3-a97ab3395413)


- Recopilación de Registros: Ofrece acceso a los registros de las aplicaciones, lo que facilita la solución de problemas y la depuración.

- Autenticación y Autorización: Proporciona opciones para la autenticación y la autorización, lo que asegura que solo usuarios autorizados puedan acceder a la interfaz de usuario.