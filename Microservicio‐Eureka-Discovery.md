# Eureka Discovery

<p align="center">
    <img width="70%" src="https://github.com/CodeSystem2022/ChacoDevsTeam_ProyectoIntegradorCuartoSemestre/assets/70241433/715c1bdf-a3d5-4400-a036-69d888a7b39d"> 
</p>

## Introducción a Eureka

Eureka es un servicio de registro y descubrimiento de servicios de código abierto desarrollado por Netflix. Permite que los servicios se registren a sí mismos y se descubran mutuamente sin necesidad de conocer sus ubicaciones físicas. Esto es especialmente útil en arquitecturas de microservicios, donde los servicios individuales pueden surgir y desaparecer dinámicamente.

## Configuración Básica en Spring Boot

Para implementar Eureka Discovery en una aplicación Spring Boot, primero necesitas configurar tu proyecto. Asegúrate de incluir las siguientes dependencias en tu archivo pom.xml para Maven:

  <dependencies>

      <dependency>

        <groupId>org.springframework.cloud</groupId>

        <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>

        <version>3.1.4</version>

     </dependency>

 </dependencies>

## Configuración del Servidor Eureka

En tu clase principal de Spring Boot, anota la aplicación con @EnableEurekaServer para habilitar la funcionalidad de servidor Eureka.

    package com.utntecnicatura.eurekaserver;

    import org.springframework.boot.SpringApplication;

    import org.springframework.boot.autoconfigure.SpringBootApplication;

    import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

    @SpringBootApplication

    @EnableEurekaServer

    public class EurekaserverApplication {
	
        public static void main(String[] args) {
		SpringApplication.run(EurekaserverApplication.class, args);
	}
    }

## application.propierties:

En el archivo de propiedades de la aplicación, configura el nombre de la aplicación y la URL del servidor Eureka:

   `spring.application.name=eureka-server`

   `server.port=8761`

   `eureka.client.register-with-eureka=false`

   `eureka.client.fetch-registry=false`

   `eureka.renewalPercentThreshold=0.85`

   `management.endpoints.web.exposure.include=*`

   `spring.cloud.compatibility-verifier.enabled=false`

   `spring.boot.admin.client.username=admin`

   `spring.boot.admin.client.password=admin`

## Registrando un Servicio en Eureka

Para registrar tu servicio en Eureka, simplemente anota tu clase de aplicación con `@EnableDiscoveryClient`:

    @SpringBootApplication

    @EnableConfigServer

    @EnableDiscoveryClient

    public class ConfigserverApplication {

	public static void main(String[] args) {
		SpringApplication.run(ConfigserverApplication.class, args);
	}

    }

