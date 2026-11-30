[README_back.md](https://github.com/user-attachments/files/35591775/README_back.md)# MineStore · Backend

API REST de **MineStore**, una tienda de Minecraft donde se compra con la moneda emblemática del juego: la **esmeralda**. Está construida con Spring Boot, protegida con JWT y documentada con Swagger.

- **API desplegada (Render):** https://minestore-back.onrender.com
- **Swagger UI:** https://minestore-back.onrender.com/swagger-ui/index.html
- **Health check:** `GET /api/health`
- **Repositorio del frontend:** https://github.com/ironpi1/minestore-front

## Tecnologías

- Java 21 y Spring Boot 4.1
- Spring Security con JWT (jjwt 0.12.6)
- Spring Data JPA y PostgreSQL
- Spring HATEOAS (versión V2 de la API)
- Bean Validation
- springdoc-openapi (Swagger)
- Lombok
- Docker (despliegue en Render)

## Arquitectura

Arquitectura por capas, organizada por dominio:

```
src/main/java/com/mineStore/MineMine/
├── Controller/    Usuarioss, Productoss, Ventass (versiones V1 y V2) y Detalle
├── Service/       Lógica de negocio
├── Repository/    Acceso a datos (JPA)
├── Model/         Entidades
├── DTO/           Objetos de transferencia
├── Assemblers/    Modelos HATEOAS (V2)
├── Security/      SecurityConfig, JwtService, JwtAuthenticationFilter
├── config/        CORS, Swagger y Tomcat
└── salud/         Health check
```

Existen dos versiones de la API: **V1** (`/api/v1/...`, JSON plano) y **V2** (`/api/v2/...`, con enlaces HATEOAS).

## Modelo de datos

Entidades principales: usuario, rol, región, comuna, producto, categoría, imagen, venta, detalle de venta, tipo de venta, método de pago y método de envío.

## Endpoints principales (V1)

| Recurso | Ruta base |
|---|---|
| Autenticación | `/api/v1/auth/login` |
| Usuarios | `/api/v1/usuarios` |
| Roles | `/api/v1/roles` |
| Regiones y comunas | `/api/v1/regiones`, `/api/v1/comunas` |
| Productos | `/api/v1/productos` |
| Categorías | `/api/v1/categorias` |
| Imágenes | `/api/v1/imagenes` |
| Ventas | `/api/v1/ventas` |
| Detalles de venta | `/api/v1/detalles` |
| Tipos de venta | `/api/v1/tipos` |
| Métodos de pago y envío | `/api/v1/metodos-pago`, `/api/v1/metodos-envio` |

La referencia completa está en Swagger.

## Autenticación y roles

El login (`POST /api/v1/auth/login`) recibe:

```json
{ "correo_electronico": "usuario@correo.cl", "contrasena": "12345678" }
```

y responde con el token JWT (vigencia de 24 horas), `id_usuario`, `nombre_usuario` y `rol`. El token se envía en cada petición protegida:

```
Authorization: Bearer <token>
```

Roles: `ADMIN`, `VENDEDOR` y `CLIENTE`.

| Acción | Acceso |
|---|---|
| Registrarse (`POST /usuarios`), consultar productos, categorías, imágenes, regiones, comunas, roles, tipos y métodos | Público |
| Crear y consultar ventas y detalles | `CLIENTE`, `ADMIN` y `VENDEDOR` |
| Crear productos e imágenes | `VENDEDOR` |
| Cualquier otra operación (editar y eliminar productos, gestionar usuarios y roles, etc.) | `ADMIN` |

## Requisitos previos

- JDK 21
- Maven (o el wrapper `mvnw` incluido)
- Una base de datos PostgreSQL

## Configuración

La aplicación lee estas variables de entorno (o un archivo `.env` en la raíz):

| Variable | Descripción |
|---|---|
| `DB_URL` | URL JDBC de PostgreSQL, por ejemplo `jdbc:postgresql://localhost:5432/minestore` |
| `DB_USERNAME` | Usuario de la base de datos |
| `DB_PASSWORD` | Contraseña de la base de datos |
| `PORT` | Puerto del servidor (por defecto `8080`) |
| `CORS_ORIGINS` | Orígenes permitidos, separados por coma. Debe incluir el dominio del frontend |

Ejemplo de `.env`:

```
DB_URL=jdbc:postgresql://localhost:5432/minestore
DB_USERNAME=postgres
DB_PASSWORD=tu_contraseña
CORS_ORIGINS=http://localhost:5173,https://<dominio-del-front>.vercel.app
```

Hibernate crea y actualiza las tablas automáticamente (`ddl-auto: update`).

## Ejecución local

```bash
git clone https://github.com/hector-941D/minestore-back.git
cd minestore-back
./mvnw spring-boot:run
```

La API queda en http://localhost:8080 y Swagger en http://localhost:8080/swagger-ui/index.html.

## Pruebas

```bash
./mvnw test
```

Incluye pruebas unitarias de los servicios de Producto, Usuario y Venta.

## Despliegue

El backend se despliega en **Render** con el `Dockerfile` del repositorio (compilación con Maven y Java 21, ejecución del `.jar` en una imagen liviana). Las variables de entorno se configuran en el panel de Render.

## Equipo

- Backend: hector-941D
- Frontend: ironpi1

Proyecto de la asignatura Desarrollo Fullstack II (DSY1104), Evaluación Parcial 3.
