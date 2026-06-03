# seman8-caro
# Informe de Práctica: Despliegue de una Arquitectura Backend Contenerizada con Docker

## 1. Título

**Implementación de una Plataforma Backend Basada en Contenedores mediante Docker Compose, PostgreSQL, pgAdmin y Spring Boot utilizando Construcción Multi-Etapa**

---

## 2. Duración de la Práctica

**120 minutos**

---

## 3. Introducción Teórica

La virtualización ligera mediante contenedores se ha convertido en una de las tecnologías más utilizadas para el desarrollo y despliegue de aplicaciones modernas. Docker proporciona un entorno aislado y reproducible que permite ejecutar aplicaciones con todas sus dependencias, eliminando problemas de compatibilidad entre diferentes sistemas.

Cuando una solución está compuesta por varios servicios que deben interactuar entre sí, Docker Compose simplifica su administración mediante la definición de todos los componentes en un único archivo de configuración. De esta manera, es posible desplegar infraestructuras completas de forma automatizada y consistente.

En la presente práctica se implementó una solución backend conformada por tres servicios principales:

* **PostgreSQL**, encargado del almacenamiento persistente de la información.
* **pgAdmin**, utilizado para la administración gráfica de la base de datos.
* **Spring Boot**, responsable de la lógica de negocio y la exposición de servicios.

Adicionalmente, se aplicó la técnica de **Multi-Stage Build**, la cual permite separar la fase de compilación de la fase de ejecución de la aplicación. Este enfoque contribuye a reducir el tamaño de las imágenes finales y mejora la eficiencia del proceso de despliegue.

La infraestructura fue complementada con redes privadas, almacenamiento persistente y variables de entorno para una gestión centralizada de la configuración.

---

## 4. Conocimientos Requeridos

Para la correcta ejecución de la práctica fue necesario disponer de conocimientos previos en los siguientes temas:

* Administración básica de sistemas Linux.
* Uso de Docker y gestión de contenedores.
* Configuración de Docker Compose.
* Variables de entorno y archivos de configuración.
* Bases de datos relacionales PostgreSQL.
* Desarrollo de aplicaciones con Spring Boot.
* Conceptos de redes y puertos de comunicación.

---

## 5. Objetivos

### Objetivo General

Desplegar una infraestructura backend compuesta por una aplicación Spring Boot, una base de datos PostgreSQL y una herramienta de administración pgAdmin utilizando Docker Compose y técnicas de optimización de imágenes.

### Objetivos Específicos

* Configurar servicios multicontenedor mediante Docker Compose.
* Gestionar parámetros de configuración utilizando variables de entorno.
* Construir una imagen optimizada mediante Multi-Stage Build.
* Implementar almacenamiento persistente mediante volúmenes Docker.
* Establecer comunicación interna entre servicios utilizando redes virtuales.
* Validar la conectividad y funcionamiento de cada componente de la infraestructura.

---

## 6. Recursos Utilizados

### Hardware

* Computador personal con acceso a Internet.

### Software

* Docker Desktop.
* Git.
* Visual Studio Code.
* Navegador web.
* Terminal de comandos.

---

## 7. Referencias de Consulta

* Documentación oficial de Docker.
* Guía oficial de Docker Compose.
* Manual de PostgreSQL.
* Documentación de Spring Boot.
* Manual de usuario de pgAdmin.
* Repositorio proporcionado para la práctica.

---

## 8. Desarrollo de la Práctica

### 8.1 Obtención del Proyecto Base

Inicialmente se descargó el repositorio proporcionado para la práctica mediante Git:

```bash
git clone https://github.com/maguaman2/tendencias-mar22-security.git

cd tendencias-mar22-security
```

### 8.2 Configuración de Variables de Entorno

Se creó un archivo `.env` con los parámetros necesarios para la ejecución de los servicios.

```env
POSTGRES_DB=security_db
POSTGRES_USER=admin_user
POSTGRES_PASSWORD=741951
POSTGRES_PORT=5432

PGADMIN_DEFAULT_EMAIL=admin@security.com
PGADMIN_DEFAULT_PASSWORD=admin_password_123
PGADMIN_PORT=8080

DATABASE_URL=jdbc:postgresql://postgres_db:5432/security_db
SPRING_PROFILES_ACTIVE=prod
```

Estas variables permitieron centralizar la configuración de la aplicación y evitar la inclusión de datos sensibles dentro de los archivos principales del proyecto.

### 8.3 Construcción de la Imagen del Backend

Se implementó un Dockerfile basado en una estrategia de construcción por etapas.

Durante la primera fase se realizó la compilación del proyecto utilizando Maven y Java 17. Posteriormente, únicamente el archivo ejecutable generado fue copiado a una imagen ligera destinada a la ejecución de la aplicación.

```dockerfile
FROM maven:3.9.6-eclipse-temurin-17-alpine AS builder

WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline -B

COPY src ./src

RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

COPY --from=builder /app/target/*.jar app.jar

EXPOSE 8081

ENTRYPOINT ["java","-jar","app.jar"]
```

La utilización de esta técnica permitió disminuir el tamaño final de la imagen y optimizar el proceso de despliegue.

### 8.4 Configuración de Docker Compose

Posteriormente se definieron los servicios de la infraestructura dentro del archivo `docker-compose.yml`.

```yaml
version: '3.8'

services:

  postgres_db:
    image: postgres:16-alpine

  pgadmin:
    image: dpage/pgadmin4:8.4

  backend_app:
    build:
      context: .
      dockerfile: Dockerfile

volumes:
  postgres_data:
  pgadmin_data:

networks:
  backend_network:
    driver: bridge
```

La configuración permitió integrar todos los servicios dentro de una misma red virtual y habilitar la persistencia de datos mediante volúmenes.

### 8.5 Despliegue de la Solución

Una vez completada la configuración, se procedió a construir y ejecutar toda la infraestructura mediante el siguiente comando:

```bash
docker compose up --build -d
```

Docker Compose se encargó de crear automáticamente las imágenes necesarias, generar la red virtual y poner en funcionamiento todos los contenedores.

---

## 9. Arquitectura Implementada

```text
                 Usuario
                    │
        ┌───────────┴───────────┐
        │                       │
     Puerto 8081           Puerto 8080
        │                       │

┌───────────────┐      ┌───────────────┐
│ Spring Boot   │      │    pgAdmin    │
│   Backend     │      │ Administración│
└───────┬───────┘      └───────┬───────┘
        │                      │
        └──────────┬───────────┘
                   │
           backend_network
                   │
         ┌─────────┴─────────┐
         │    PostgreSQL     │
         │   Base de Datos   │
         └─────────┬─────────┘
                   │
           postgres_data
```

---

## 10. Evidencias y Resultados

Durante la ejecución de la práctica se verificó que:

* Los tres contenedores fueron desplegados correctamente.
* La aplicación Spring Boot logró establecer conexión con PostgreSQL.
* pgAdmin permitió acceder y administrar la base de datos desde el navegador.
* Los datos almacenados permanecieron disponibles gracias a los volúmenes persistentes.
* La comunicación entre servicios se realizó mediante la red privada configurada en Docker.

**Insertar capturas de pantalla correspondientes a:**
<img width="1081" height="368" alt="image" src="https://github.com/user-attachments/assets/759084e7-0a5c-4599-8ff1-4dd9176d6f55" />
<img width="1030" height="677" alt="image" src="https://github.com/user-attachments/assets/df0c9a3e-5106-4c58-96ac-753f86ae4aa9" />
<img width="1186" height="493" alt="image" src="https://github.com/user-attachments/assets/c3282bcd-a363-41d2-a02e-e380b04657b8" />


---

## 11. Conclusiones

* Docker Compose simplifica significativamente la administración de aplicaciones compuestas por múltiples servicios.
* La utilización de variables de entorno facilita la configuración y mejora la organización del proyecto.
* La estrategia Multi-Stage Build permite generar imágenes más ligeras y eficientes para entornos de despliegue.
* El uso de volúmenes garantiza la persistencia de la información incluso cuando los contenedores son eliminados o recreados.
* Las redes virtuales de Docker proporcionan un mecanismo seguro y eficiente para la comunicación interna entre servicios.
* La infraestructura implementada demuestra una arquitectura escalable y alineada con las prácticas actuales de desarrollo y despliegue de aplicaciones.

---

## 12. Bibliografía

* Docker Inc. (2025). *Multi-stage builds*. Recuperado de https://docs.docker.com/build/building/multi-stage/

* Docker Inc. (2025). *Docker Compose documentation*. Recuperado de https://docs.docker.com/compose/

* PostgreSQL Global Development Group. (2025). *PostgreSQL Documentation*. Recuperado de https://www.postgresql.org/docs/

* VMware. (2025). *Spring Boot Reference Documentation*. Recuperado de https://docs.spring.io/spring-boot/docs/current/reference/html/

* pgAdmin Development Team. (2025). *pgAdmin 4 Documentation*. Recuperado de https://www.pgadmin.org/docs/

* Merkel, D. (2021). *Docker: Lightweight Linux Containers for Consistent Development and Deployment*. Linux Journal.
