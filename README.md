# Config Repository - Proyecto Final UTN

Este repositorio contiene los archivos de configuración centralizada utilizados por los microservicios del proyecto final de Java y Spring Boot.

La configuración es administrada mediante **Spring Cloud Config Server**, que obtiene estos archivos desde este repositorio de GitHub y los proporciona a los servicios que lo necesitan.

## Estructura del repositorio

```text
utn-java-spring-boot-proyecto-final-config/
│
├── application.yml
├── eureka-server.yml
├── product-service.yml
└── customer-service.yml
```

## Archivos de configuración

| Archivo | Descripción |
|---|---|
| `application.yml` | Configuración general compartida. |
| `eureka-server.yml` | Configuración del servidor Eureka. |
| `product-service.yml` | Configuración del servicio de productos financieros. |
| `customer-service.yml` | Configuración del servicio de clientes. |

## Funcionamiento

El proyecto utiliza Spring Cloud Config Server para centralizar la configuración de los microservicios.

Cuando un servicio inicia, solicita su configuración al Config Server, que consulta este repositorio de GitHub y devuelve las propiedades correspondientes.

Los servicios que utilizan esta configuración son:

- `eureka-server`
- `product-service`
- `customer-service`

## Tecnologías utilizadas

- Java 21
- Spring Boot
- Spring Cloud Config
- YAML
- Git y GitHub

## Repositorio relacionado

Este repositorio forma parte del proyecto:

**UTN - Java Spring Boot Proyecto Final**

Contiene las aplicaciones de Config Server, Eureka Server, Customer Service y Product Service.