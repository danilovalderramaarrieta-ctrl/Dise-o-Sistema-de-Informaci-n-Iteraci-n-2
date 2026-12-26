# Parking — API para la gestión de un parqueadero

API REST en **Java con Spring Boot y MySQL** para administrar un parqueadero: usuarios, vehículos, celdas, registro de ingreso y salida de vehículos, y pagos.

Proyecto grupal de la asignatura Ingeniería de Software (iteración 2 del diseño del sistema de información), Tecnología en Desarrollo de Software, IU Digital de Antioquia. Incluye el diagrama de arquitectura (`ArquitecturaParqueadero.drawio`) y el script de la base de datos (`ParkingMYSQL/car_parking.sql`).

## Tecnologías

- Java 8, Spring Boot (Web, Data JPA)
- MySQL
- Maven

## Endpoints principales (prefijo `/api`)

| Recurso | Rutas |
|---|---|
| Usuarios | `GET /usuario/all`, `POST /usuario/create`, `PUT /usuario/update/{id}`, `DELETE /usuario/delete/{id}` |
| Celdas | `GET /celda/all`, `POST /celda/create`, `PUT /celda/update/{id}` |
| Registro | `GET /registro/all`, `POST /registro/create` (ingreso), `PUT /registro/updateSalida/{id}` (salida) |
| Pagos | `GET /pagos/all`, `POST /pagos/create` |
| Vehículos | `GET /vehiculo/all`, `POST /vehiculo/create`, `PUT /vehiculo/update/{id}` |

## Puesta en marcha

1. Cree la base de datos con `ParkingMYSQL/car_parking.sql`.
2. Defina las variables de entorno `DB_URL`, `DB_USERNAME` y `DB_PASSWORD` (por defecto: MySQL local en el puerto 3307, usuario `root`).
3. Ejecute:

```bash
./mvnw spring-boot:run
```

El servicio queda en `http://localhost:8082/api`.

## Autores ✒️

* **Luis David Gil**
* **Darwin**
* **Carlos Havit**

Repositorio publicado por Danilo Valderrama.
