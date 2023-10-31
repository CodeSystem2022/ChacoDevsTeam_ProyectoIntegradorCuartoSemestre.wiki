# Config Server (Configuration)

<p align="center">
    <img width="70%" src="https://github.com/CodeSystem2022/ChacoDevsTeam_ProyectoIntegradorCuartoSemestre/assets/70241433/804a5f27-5033-49d9-b2bd-5cdd859399ad"> 
</p>

## Introducción a Spring Cloud Config Server

Spring Cloud Config Server es una herramienta que proporciona un servidor de configuración centralizada para aplicaciones basadas en Spring. Permite externalizar la configuración de las aplicaciones en un repositorio centralizado (como Git), lo que facilita la gestión, la actualización y la coherencia de la configuración en un entorno de microservicios. Los clientes (las aplicaciones) pueden recuperar su configuración de este servidor de configuración en tiempo de ejecución.

## Configuración Básica del Servidor

Para crear un servidor de configuración con Spring Cloud Config Server, necesitas seguir estos pasos:

## Dependencias Maven/Gradle

Agrega la siguiente dependencia en tu archivo pom.xml (para Maven) para incluir Spring Cloud Config Server en tu proyecto:

     <dependency>
	     <groupId>org.springframework.cloud</groupId>
	     <artifactId>spring-cloud-config-server</artifactId>
	</dependency>
	<dependency>
	     <groupId>org.springframework.boot</groupId>
	     <artifactId>spring-boot-starter-security</artifactId>
	</dependency>
	     <dependency>
	     <groupId>org.springframework.boot</groupId>
	     <artifactId>spring-boot-starter-web</artifactId>
	</dependency>
	<dependency>
	     <groupId>javax.servlet</groupId>
	     <artifactId>javax.servlet-api</artifactId>
	     <version>4.0.1</version>
	     <scope>compile</scope>
         </dependency>


## Anotación y Configuración del Servidor

En tu clase principal de Spring Boot, agrega las siguientes anotaciones para habilitar el servidor de configuración:

       package com.utntecnicatura.configserver;

       import org.springframework.boot.SpringApplication;

       import org.springframework.boot.autoconfigure.SpringBootApplication;

       import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
       
       import org.springframework.cloud.config.server.EnableConfigServer;

       @SpringBootApplication

       @EnableConfigServer

       @EnableDiscoveryClient

       public class ConfigserverApplication {

            public static void main(String[] args) {
	
        	SpringApplication.run(ConfigserverApplication.class, args);
	
          }

      }

## Configuración del Repositorio

Configura el servidor para apuntar a tu repositorio de configuración externo (por ejemplo, en Git). Puedes hacerlo en el archivo application.properties o application.yml:

  spring:

    application:

      name: infraestructuradomain-configserver

    cloud:

      compatibility-verifier:

        enabled: 'false'

      config:

        server:

          git:

            default-label: master

            clone-on-start: 'true'

            strictHostKeyChecking: 'false'

            uri: https://github.com/Renzo-Espinola/config-server-repo.git

          bootstrap: 'true'

    security:

      user:

        password: qwerty

        name: admin

    server:

     port: '8888'

    eureka:

     client:

      serviceUrl:

        defaultZone: ${EUREKA_SERVER:http://localhost:8761/eureka}


## Acceso a las Configuraciones 

Después de configurar el servidor, las aplicaciones pueden acceder a sus configuraciones utilizando la siguiente URL:

- Production: http://localhost:8888/config-client/production
- Development: http://localhost:8888/config-client/development
- Testing: http://localhost:8888/config-client/testing

## Ventajas de Spring Cloud Config Server

- Centralización de la Configuración: Todas las configuraciones de las aplicaciones se encuentran en un solo lugar, lo que facilita la gestión y la coherencia.

- Gestión de Versiones: Puedes gestionar las versiones de las configuraciones utilizando herramientas de control de versiones como Git, lo que permite un control preciso sobre los cambios de configuración.

- Recarga Dinámica: Las aplicaciones pueden recuperar la configuración en tiempo de ejecución sin necesidad de reiniciar, lo que permite la recarga dinámica de la configuración.

- Seguridad: Spring Cloud Config Server permite la seguridad a nivel de endpoint y la autenticación basada en OAuth2 para proteger las configuraciones sensibles.

- Perfiles y Entornos: Puedes organizar las configuraciones por perfiles y entornos, lo que facilita la gestión de diferentes configuraciones para diferentes situaciones.
