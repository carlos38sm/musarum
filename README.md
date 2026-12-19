# Musarum

Plataforma autoalojada de streaming musical, desarrollada de extremo a extremo como proyecto fin de grado del CFGS en Desarrollo de Aplicaciones Web (DAW). Calificación: **10/10**.

Musarum permite alojar tu propia biblioteca musical en tu servidor y reproducirla desde tus dispositivos, sin depender de servicios de streaming de terceros.

## Qué incluye

- **Backend** en Java con Spring Boot: API REST con autenticación JWT y control de acceso por roles (RBAC), persistencia con JPA/Hibernate.
- **App Android** en Kotlin.
- **Despliegue con Docker**: todos los servicios se levantan con Docker Compose en un servidor propio, accesible de forma segura a través de VPN.

## Arquitectura

| Carpeta | Contenido |
|---|---|
| `backend/` | API REST en Java / Spring Boot (Maven, con su `Dockerfile`) |
| `mobile/` | App Android en Kotlin (Gradle Kotlin DSL) |
| `emendatium/` | Servicio en Java / Spring Boot (Maven, con su `Dockerfile`) |
| `deploy/` | Ficheros de despliegue |

El `docker-compose.yml` de la raíz define cuatro servicios: `db` (base de datos), `backend`, `emendatium` y `caddy` (proxy inverso).

## Puesta en marcha

Requisitos: Docker y Docker Compose.

```bash
git clone https://github.com/carlos38sm/musarum.git
cd musarum
cp .env.example .env   # ajusta los valores a tu entorno
docker compose up -d --build
```

- Backend: `http://localhost:8081`
- Emendatium: `http://localhost:8090`

### Desarrollo local

Backend (con la base de datos en Docker):

```bash
cd backend
mvn spring-boot:run
```

App Android:

```bash
cd mobile
./gradlew assembleDebug
```

## Autor

**Carlos Sánchez Miranda** — Desarrollador Backend Junior (Java · Spring Boot · APIs REST)

- Web: [carlossanchezmiranda.com](https://www.carlossanchezmiranda.com/)
- LinkedIn: [linkedin.com/in/carlos38sm](https://www.linkedin.com/in/carlos38sm)
- GitHub: [github.com/carlos38sm](https://github.com/carlos38sm)
