# Eureka Server

Este proyecto es un servidor de descubrimiento de servicios (Eureka Server) para el sistema Bancary System, construido con Spring Boot y Spring Cloud Netflix Eureka.

## Descripción

El Eureka Server actúa como un registro central donde los microservicios pueden registrarse y descubrir otros servicios en el sistema. Esto facilita la comunicación entre servicios en una arquitectura de microservicios.

## Tecnologías Utilizadas

- **Java**: 17
- **Spring Boot**: 3.2.5
- **Spring Cloud**: 2023.0.1
- **Spring Cloud Netflix Eureka Server**

## Prerrequisitos

- Java 17 o superior
- Maven 3.6+ o Gradle (si se configura)

## Configuración

El servidor está configurado para ejecutarse en el puerto 8761. La configuración se encuentra en `src/main/resources/application.yaml`.

- **Puerto**: 8761
- **Nombre de aplicación**: eurekaserver
- **Registro con Eureka**: Deshabilitado (ya que es el servidor)
- **Config Server**: Opcional, importa configuración desde `http://localhost:8888`

## Cómo Ejecutar

### Usando Maven

1. Clona el repositorio.
2. Navega al directorio del proyecto.
3. Ejecuta el comando:

   ```bash
   mvn spring-boot:run
   ```

### Usando el JAR

1. Construye el proyecto:

   ```bash
   mvn clean package
   ```

2. Ejecuta el JAR:

   ```bash
   java -jar target/eurekaserver-0.0.1-SNAPSHOT.jar
   ```

### Usando Docker

Si tienes Docker configurado, puedes usar el Dockerfile incluido:

```bash
docker build -t eurekaserver .
docker run -p 8761:8761 eurekaserver
```

## Acceso al Dashboard

Una vez que el servidor esté ejecutándose, puedes acceder al dashboard de Eureka en:

[http://localhost:8761](http://localhost:8761)

## Registro de Servicios

Los microservicios pueden registrarse con este servidor configurando sus `application.yaml` con:

```yaml
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

## Contribución

Para contribuir a este proyecto, por favor sigue las guías estándar de contribución.

## Licencia

Este proyecto está bajo la licencia [especificar licencia si aplica].
