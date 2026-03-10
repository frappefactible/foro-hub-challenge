[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=2E9BF7&width=435&lines=Foro+Hub+%F0%9F%92%AC;Spring+Boot+3+%2B+JWT+%2B+MySQL)](https://git.io/typing-svg)

# Foro Hub

![arrowRight](https://readmecodegen.vercel.app/api/social-icon?name=arrowRight&size=16&color=%232e9bf7) Este repositorio es parte de un challenge de backend en el cual estoy participando!

![arrowRight](https://readmecodegen.vercel.app/api/social-icon?name=arrowRight&size=16&color=%232e9bf7) Tecnologías utilizadas:

![Java](https://img.shields.io/badge/Java-17-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-green?logo=springboot)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6-green?logo=springsecurity)
![MySQL](https://img.shields.io/badge/MySQL-8-blue?logo=mysql)
![JWT](https://img.shields.io/badge/JWT-Auth0-red?logo=jsonwebtokens)
![Flyway](https://img.shields.io/badge/Flyway-Migrations-yellow?logo=flyway)

![arrowRight](https://readmecodegen.vercel.app/api/social-icon?name=arrowRight&size=16&color=%232e9bf7) Funcionamiento:

API REST de un Foro de programación donde los usuarios pueden crear, listar, actualizar y eliminar tópicos (preguntas o discusiones). La API está protegida con autenticación JWT (Bearer Token).

1. **POST /login**: envía email y contraseña, recibe un token JWT
2. **POST /topicos**: crea un nuevo tópico (requiere JWT)
3. **GET /topicos**: lista todos los tópicos con paginación (requiere JWT)
4. **GET /topicos/{id}**: obtiene un tópico específico (requiere JWT)
5. **PUT /topicos/{id}**: actualiza el título, mensaje o estado de un tópico (requiere JWT)
6. **DELETE /topicos/{id}**: elimina un tópico (requiere JWT)
7. Sin token válido, cualquier petición a `/topicos` devuelve **403 Forbidden**

![arrowRight](https://readmecodegen.vercel.app/api/social-icon?name=arrowRight&size=16&color=%232e9bf7) Configuración:

Antes de ejecutar, asegúrate de tener MySQL instalado y corriendo:
```sql
CREATE DATABASE foro_hub;
```

Configura las credenciales en `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:["puerto_aqui"]/foro_hub
spring.datasource.username=["nombre_de_usuario"]
spring.datasource.password=["contrasena"]
api.security.secret=["clave_secreta_para_jwt"]
```

![arrowRight](https://readmecodegen.vercel.app/api/social-icon?name=arrowRight&size=16&color=%232e9bf7) Ejecución:

```bash
mvn spring-boot:run
```

![arrowRight](https://readmecodegen.vercel.app/api/social-icon?name=arrowRight&size=16&color=%232e9bf7) Ejemplo de uso con Insomnia o Postman:

**1. Login:**
```
POST http://localhost:8080/login
Body: {"email": "admin@foro.com", "contrasena": "123456"}
```

**2. Crear tópico:**
```
POST http://localhost:8080/topicos
Header: Authorization: Bearer <tu-token>
Body: {"titulo": "Mi tópico", "mensaje": "Mi mensaje", "idAutor": 1, "nombreCurso": "Java"}
```

**3. Listar tópicos:**
```
GET http://localhost:8080/topicos
Header: Authorization: Bearer <tu-token>
```
