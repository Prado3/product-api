Product API – CRUD con Spring Boot

Proyecto sencillo para practicar y demostrar un CRUD completo utilizando Spring Boot, Spring Data JPA y una base de datos H2.
Incluye operaciones básicas para gestionar productos, con una arquitectura clara y separada por capas. Ideal para un portfolio orientado a Java Backend.

Características principales
CRUD completo de productos (crear, listar, actualizar y eliminar).
Persistencia con Spring Data JPA.
Base de datos H2 en memoria para pruebas rápidas.
Arquitectura organizada en capas (Controller, Service, Repository).
Endpoints REST estandarizados.
Implementado con Spring Boot 3 y Java 17.

Tecnologías utilizadas
Java 17
Spring Boot 3
Spring Web
Spring Data JPA
H2 Database
Lombok
Maven

Estructura del proyecto
src/main/java/com.lucasprado.productapi/
│
├── controller/
│   └── ProductController.java
│
├── model/
│   └── Product.java
│
├── repository/
│   └── ProductRepository.java
│
├── service/
│   ├── ProductService.java
│   └── ProductServiceImpl.java
│
└── ProductapiApplication.java

Cómo ejecutar el proyecto
1. Clonar el repositorio
git clone https://github.com/tuusuario/product-api-spring.git
cd product-api-spring

2. Ejecutar con Maven
mvn spring-boot:run

La API quedará disponible en:
👉 http://localhost:8080

Endpoints disponibles
📌 Obtener todos los productos

GET /products
📌 Obtener un producto por ID

GET /products/{id}
📌 Crear producto

POST /products
Body:
{
  "name": "Notebook",
  "price": 2500,
  "stock": 10
}

📌 Actualizar producto
PUT /products/{id}
Body:
{
  "name": "Notebook Gamer",
  "price": 3000,
  "stock": 7
}

📌 Eliminar producto
DELETE /products/{id}

Consola H2
Disponible en:
👉 http://localhost:8080/h2-console
Config:
JDBC URL: jdbc:h2:mem:productdb
User: sa
Password: (vacío)

Autor

Lucas Prado
Enfocado en desarrollo Backend con Java, Spring Boot y buenas prácticas.
