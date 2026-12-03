# Documento técnico – Gestor de Proyectos: Java 21, CI/CD, IaC, monitoreo y rendimiento

Proyecto: **Gestor de Proyectos** (dos microservicios Spring Boot y una base de datos PostgreSQL).

| Repositorio | Contenido |
|---|---|
| https://github.com/SekiroK5/gestor-proyectos-backend | API REST (`Ejercicio5MyAPIGestor`), scripts de base de datos, infraestructura de CI en Docker y pipelines de backend y de base de datos |
| https://github.com/SekiroK5/gestor-proyectos-frontend | Interfaz web (`Ejercicio5Cliente`) y pipeline de frontend |

## 1. Migración a Java 21

### 1.1 POM originales y actualizados

Cada repositorio conserva los dos archivos en `docs/pom/`: `pom-original.xml` (tal como estaba en el proyecto original) y `pom-actualizado.xml` (copia del `pom.xml` vigente).

| Aspecto | Backend original | Backend actualizado | Frontend original | Frontend actualizado |
|---|---|---|---|---|
| Spring Boot | 2.7.17 | 3.5.16 | 3.2.5 | 3.5.16 |
| `java.version` | 11 | **21** | 17 | **21** |
| Persistencia | `javax.persistence` + driver MariaDB | `jakarta.persistence` + driver PostgreSQL | – | – |
| maven-surefire-plugin | (implícito) | 3.5.4 explícito | (implícito) | 3.5.4 explícito |
| jacoco-maven-plugin | – | 0.8.14 | – | 0.8.14 |
| sonar-maven-plugin | – | 5.5.0.6356 | – | 5.5.0.6356 |

**Justificación de las versiones**

- **Spring Boot 3.5.16**: última versión de la rama 3.x, compatible oficialmente con Java 17–24 y probada aquí con Java 21. Pasar de 2.7 a 3.x obliga a cambiar `javax.persistence` por `jakarta.persistence` en las entidades.
- **JaCoCo 0.8.14**: soporta class files de Java 21 (desde 0.8.11).
- **Surefire 3.5.4**: versión explícita para no depender de la que trae el parent y garantizar JUnit 5 en Java 21.
- **SonarScanner 5.5.0.6356**: versión pedida en la práctica.
- Se declaran versiones corregidas de Jackson (2.21.7), Tomcat (10.1.59), Log4j (2.25.5) y el driver de PostgreSQL (42.7.12) por los hallazgos de Trivy (sección 4).

### 1.2 Cambios en el código

| Microservicio | Cambio | Motivo |
|---|---|---|
| Backend | Los endpoints reciben DTOs (`dto/*Dto`, records de Java) y los repositorios se inyectan por constructor | Hallazgos de SonarQube (incidencia 10). |
| Backend | Contraseñas con BCrypt (costo 12): el alta y la actualización guardan el hash, el login busca por correo y valida con `matches`, y ninguna respuesta incluye la contraseña | Vulnerabilidad de la base de datos (incidencia 12). |
| Backend | Driver `postgresql` en lugar de `mariadb-java-client` | `application.properties` apunta a PostgreSQL; con el driver de MariaDB la API no arrancaba. |
| Backend | `GenerationType.IDENTITY` en las 5 entidades | Con `AUTO`, Hibernate 6 crea secuencias propias que ignoran la columna identity y generan ids repetidos. |
| Backend | Búsquedas por id regresan 404 y las bajas validan `existsById` | Antes respondían 200 con un objeto vacío y "1" al borrar un id inexistente. |
| Backend | Conexión configurable con `DB_URL`, `DB_USER`, `DB_PASSWORD`; propiedad `spring.datasource.driver-class-name` | Permite apuntar a la base de Docker desde Jenkins; la propiedad anterior (`dbcp2.driver-class-name`) no tenía efecto. |
| Frontend | `RestTemplate` inyectado (`config/RestConfig`) y URL de la API en `api.url` / `API_URL` | Antes se creaba un `RestTemplate` y se escribía `http://localhost:8081` en cada método; así no se podía probar ni configurar por entorno. |
| Frontend | `integrity` (SRI sha384) y `crossorigin` en los CSS de CDN de `home.html` y `proyecto.html` | Hallazgo de Semgrep html.security.audit.missing-integrity (incidencia 11). |
| Frontend | Correcciones de la práctica 2 (aviso de error en login, mensaje al fallar la carga de proyectos, id del fondo al editar, validación del rol) | Fallas encontradas por las pruebas automáticas. |

## 2. Pruebas y cobertura

| Microservicio | Pruebas | Métodos | Líneas | Herramienta |
|---|---|---|---|---|
| Backend | 58 (JUnit 5 + MockMvc + Mockito) | **100 %** (116/116) | 100 % | JaCoCo |
| Frontend Java | 30 (JUnit 5 + MockRestServiceServer) | **100 %** (96/96) | 100 % | JaCoCo |
| Frontend JavaScript | 24 (Jest + jsdom) | 86 % de funciones | 94.5 % | Istanbul (lcov) |

Las pruebas validan resultados (códigos HTTP, cuerpo de la respuesta, datos enviados a la API, llamadas al repositorio), no solo que el código se ejecute.

**Exclusiones de cobertura justificadas**

- `Ejercicio5MyApiGestorApplication` y `Ejercicio5ClienteApplication`: solo contienen `main()` con `SpringApplication.run(...)`. El arranque del contexto sí se prueba con `contextLoads`, pero el `main` no es lógica evaluable.
- En el frontend, `proyecto.js` y `pplmproyecto.js` (vista de tareas) quedan fuera del cálculo de cobertura de Sonar: dependen de la sesión del navegador y de Bootstrap en tiempo real, y se cubren con las pruebas de integración (Playwright) de la práctica 2.
- Ramas: 90 % en el backend. Antes eran 71 % por la validación `!objeto.equals(null)`, que nunca podía ser falsa; se eliminó al atender el hallazgo java:S2159 de SonarQube (incidencia 10).

## 3. Integración continua en Docker

`ci/docker-compose.yml` (repo backend) levanta:

| Servicio | Imagen | Uso |
|---|---|---|
| `jenkins` | `gestor-jenkins:jdk21` (de `ci/jenkins/Dockerfile`, basada en `jenkins/jenkins:lts-jdk21`) | Jenkins sobre **JDK 21.0.13**, con psql, Node.js, sqlfluff y Trivy |
| `sonarqube` | `sonarqube:26.10.0.133078-community` | Análisis de calidad del código |
| `gestor-db` | `postgres:16` | Base `dbgestor` con `database/schema.sql` y `database/datos.sql` |

Configuración en Jenkins:

- **JDK**: herramienta `JDK 21` → `/opt/java/openjdk` (Java 21 del contenedor).
- **Maven**: herramienta `Maven 3.9.11` (instalación automática desde Apache), compatible con Java 21.
- **SonarQube**: servidor `SonarQube` → `http://sonarqube:9000`, credencial `sonar-token` (Secret text).

### 3.1 Pipelines

| Job | Jenkinsfile | Etapas |
|---|---|---|
| `gestor-backend` | `Jenkinsfile` (backend) | Entorno (java/mvn) → Compilar → Pruebas y cobertura (JUnit + JaCoCo) → Análisis SonarQube → Escaneo Trivy → Empaquetar |
| `gestor-frontend` | `Jenkinsfile` (frontend) | Entorno → Compilar → Pruebas Java y cobertura → Pruebas JavaScript (Jest) → Análisis SonarQube → Escaneo Trivy → Empaquetar |
| `gestor-base-datos` | `database/Jenkinsfile` (backend) | Análisis del SQL (sqlfluff) → Análisis de configuración (Trivy) → Crear base de prueba → Aplicar esquema y datos → Verificar integridad → Compatibilidad con el backend (Hibernate `validate` con Java 21) → Respaldo |

### 3.2 Escaneo de vulnerabilidades sin carpetas `target`

- Trivy: `trivy fs --skip-dirs target --skip-dirs "**/target"` (y `node_modules` en el frontend). El código fuente, el `pom.xml` y los Dockerfile sí se analizan.
- SonarQube: `sonar.exclusions=**/target/**` (y `node_modules` en el frontend).
- En el frontend SonarQube analiza el código Java; el JavaScript se valida con las pruebas de Jest del mismo pipeline (incidencia 8).

## 4. Incidencias encontradas y cómo se atendieron

| # | Origen | Hallazgo | Clasificación | Atención |
|---|---|---|---|---|
| 1 | Jenkins (BD #1) | El pipeline pedía la JDK `JDK21`, pero Jenkins ya tenía `JDK 21` sin ruta | Configuración | Se configuró `JDK 21` → `/opt/java/openjdk` y se usó ese nombre en los Jenkinsfile. |
| 2 | sqlfluff (BD #2) | `verificacion.sql`: columnas sin alias (AL03), formato de `UNION` (LT09, LT11) | Calidad de código | Se reescribió la consulta de resumen; BD #4 pasa sin observaciones. |
| 3 | Trivy config (BD #3) | Dockerfile de Jenkins: `RUN cd` en vez de `WORKDIR` (DS-0013, MEDIUM) y sin `HEALTHCHECK` (DS-0026, LOW) | Mala configuración real | Se usó `WORKDIR` y se agregó `HEALTHCHECK`; el contenedor ahora reporta *healthy*. |
| 4 | Maven / Trivy | Maven Central respondió 429 (Too Many Requests) porque Trivy descargaba los POM en cada escaneo | Problema de infraestructura | Trivy corre con `--offline-scan` usando el repositorio local de Maven que llena la etapa de pruebas. |
| 5 | Trivy (backend #1) | 19 vulnerabilidades: Tomcat 10.1.55 (4 CRITICAL), Jackson 2.21.4 (5 HIGH, 5 MEDIUM), driver PostgreSQL 42.7.11 (HIGH), Log4j 2.24.3 (MEDIUM) | Vulnerabilidades reales en dependencias | Tomcat 10.1.59, Jackson 2.21.7, PostgreSQL 42.7.12, Log4j 2.25.5. |
| 6 | Trivy (frontend) | 88 vulnerabilidades por Spring Boot 3.2.5 (Tomcat 10.1.20, Thymeleaf 3.1.2, Spring 6.1.6, Jackson 2.15.4…) | Vulnerabilidades reales | Actualización a Spring Boot 3.5.16 más las mismas versiones corregidas. |
| 7 | Trivy | CVE-2026-47884 y CVE-2026-47890 en `spring-webmvc` 6.2.19 (CRITICAL), corregidas solo en Spring 7.0.9 | **No aplica (justificado)** | 47884 requiere usar `XsltView` y 47890 requiere SSE con fragmentos de vista; ninguno de los dos microservicios los usa (la API responde JSON y el frontend usa Thymeleaf normal). Migrar a Spring Boot 4 se deja como trabajo futuro. |
| 8 | SonarQube (frontend #1–#3) | El analizador de JavaScript de Sonar (Node.js) no arrancaba o agotaba la memoria de Docker, que llegó a dejar de responder | Infraestructura (memoria) | El equipo tiene 7.3 GB de RAM. Se limitó la memoria de SonarQube, Jenkins usa un solo ejecutor, los contenedores se reinician solos y el frontend analiza en Sonar solo el código Java; el JavaScript queda cubierto por Jest (24 pruebas, 94.5 % de líneas). |
| 9 | Revisión de datos | El volcado original de la base tenía nombres, correos y contraseñas reales en texto plano | Exposición de datos personales | No se subió a los repositorios públicos; `database/datos.sql` usa datos ficticios. |
| 10 | SonarQube (backend #4) | 33 hallazgos: 18 vulnerabilidades java:S4684 (entidades JPA como `@RequestBody`, riesgo de *mass assignment*), 10 bugs java:S2159 (`!obj.equals(null)` siempre verdadero) y 5 code smells java:S6813 (inyección por atributo) | Reales | DTOs como records para la entrada de cada endpoint, inyección por constructor y eliminación de las comparaciones inútiles. El frontend quedó en 0 hallazgos. |
| 11 | Semgrep (`p/default`, sin `target`) | Código original: 20 hallazgos (18 `spring-http-request` por URLs `http://localhost:8081` fijas en `GestorController` y 2 `missing-integrity` en CSS de CDN). Después de la migración quedaban los 2 de `missing-integrity` | Reales | Las URLs ya se habían externalizado (`RestConfig` y `api.url`); se agregó `integrity` + `crossorigin` a los dos CSS. Semgrep queda en 0. |
| 12 | Auditoría de la base de datos | Contraseñas en texto plano, sin llaves foráneas, columnas obligatorias que aceptaban NULL y correo sin `UNIQUE` | Reales | BCrypt en el backend; en `schema.sql`: 4 llaves foráneas con `ON DELETE CASCADE`, `NOT NULL`, `UNIQUE` en el correo y `CHECK` de hash BCrypt y de rol. `verificacion.sql` comprueba las llaves, que no haya contraseñas planas y que la base rechace una contraseña plana y un correo repetido. |

## 5. Cómo reproducir

```bash
# en el repo backend
cd ci
docker network create jenkins-ci   # solo la primera vez
docker compose up -d
```

Jenkins queda en http://localhost:8080 y SonarQube en http://localhost:9000. Los tres jobs apuntan a la rama `main` de los repositorios de GitHub.

## 6. Despliegue de la aplicación con imágenes Docker

Cada microservicio tiene un `Dockerfile` multi-etapa en la raíz de su repositorio:

| Imagen | Etapa de compilación | Etapa de ejecución | Puerto |
|---|---|---|---|
| `gestor-backend:1.0` | `maven:3.9.11-eclipse-temurin-21` (`mvn package`) | `eclipse-temurin:21-jre`, usuario sin privilegios, `HEALTHCHECK` | 8081 |
| `gestor-frontend:1.0` | `maven:3.9.11-eclipse-temurin-21` (`mvn package`) | `eclipse-temurin:21-jre`, usuario sin privilegios, `HEALTHCHECK` | 8080 (publicado en 8082) |

`deploy/docker-compose.yml` (repo backend) levanta la aplicación completa: PostgreSQL 16 con `schema.sql` y `datos.sql`,
el backend conectado con `DB_URL` / `DB_USER` / `DB_PASSWORD` y el frontend conectado a la API con `API_URL=http://backend:8081`.
No hubo que cambiar el código: esas variables ya existían desde la migración a Java 21.

```bash
cd gestor-proyectos-backend/deploy
docker compose up -d --build      # http://localhost:8082
```

Instrucciones completas en `deploy/README.md` del repositorio backend.

## 7. Circuito DevOps con Infraestructura como Código (Unidad III)

![Arquitectura DevOps](https://raw.githubusercontent.com/SekiroK5/gestor-proyectos-backend/main/docs/arquitectura/arquitectura-devops.png)

| Fase | Implementación | Evidencia |
|---|---|---|
| Código y control de versiones | Dos repositorios en GitHub, rama `main` | historial de commits |
| Integración continua | GitHub Actions en cada push y pull request; Jenkins con SonarQube y Trivy | `.github/workflows/ci.yml`, `Jenkinsfile` |
| Calidad y seguridad | 58 + 30 pruebas JUnit y 24 de Jest, JaCoCo 100 % de métodos, Semgrep `p/default` con `--error`, acciones fijadas a SHA | ejecuciones `46580670770` y `46580676112` en verde |
| Infraestructura como Código | Terraform crea 5 servicios de Railway con sus variables, dominios y volumen | `infra/terraform` |
| Despliegue continuo | cada servicio apunta a `main`; Railway reconstruye solo los servicios cuyos `watch_patterns` cambiaron | `main.tf` |
| Monitoreo y observabilidad | Actuator + Micrometer → Prometheus → Grafana, alertas en ambos | `monitoring/` |
| Rendimiento | k6 con umbrales de p95 y de errores | `performance/` |

Los diagramas se editan en draw.io (`docs/arquitectura/arquitectura-devops.drawio`, 3 páginas) y se exportan a PNG y SVG.

### 7.1 Integración continua en GitHub Actions

![Flujo CI/CD](https://raw.githubusercontent.com/SekiroK5/gestor-proyectos-backend/main/docs/arquitectura/flujo-ci-cd.png)

| Repositorio | Trabajo | Qué hace |
|---|---|---|
| Backend | Compilar y probar | `mvn -B verify` con PostgreSQL 16 como servicio, resumen de cobertura JaCoCo y reportes como artefacto |
| Backend | SAST con Semgrep | `semgrep scan --config p/default --exclude=target --error` (falla si hay hallazgos) |
| Backend | Validar IaC | `terraform fmt -check`, `terraform init -backend=false`, `terraform validate` |
| Frontend | Compilar y probar | `mvn -B verify` + `npm ci` + `jest --coverage` |
| Frontend | SAST con Semgrep | igual que el backend, excluyendo `target` y `node_modules` |

**SonarQube Cloud** (organización `sekirok5`, activado el 3 de diciembre de 2026): ambos proyectos con Quality Gate *Passed* y calificación A en seguridad, confiabilidad y mantenibilidad; cobertura 98.4 % (backend) y 97.1 % (frontend, Java + JavaScript). El primer análisis encontró 4 vulnerabilidades DOM XSS en el frontend (I-10).

Permisos del token de GitHub limitados a `contents: read` y cada acción fijada a su commit SHA (incidencia I-03).

## 8. Infraestructura como Código (Terraform + Railway)

![Recursos Terraform](https://raw.githubusercontent.com/SekiroK5/gestor-proyectos-backend/main/docs/arquitectura/recursos-terraform.png)

| Recurso | Cantidad | Detalle |
|---|---|---|
| `railway_project` | 1 | `gestor-proyectos-iac`, privado |
| `railway_service` | 5 | `gestor-db` (con volumen), `gestor-backend`, `gestor-frontend`, `gestor-prometheus`, `gestor-grafana`; cada uno se construye con su `Dockerfile` desde GitHub |
| `railway_variable_collection` | 4 | conexión a la BD, URL interna de la API, URL de Prometheus y usuario de Grafana |
| `railway_service_domain` | 3 | frontend (:8080), API (:8081) y Grafana (:3000); BD y Prometheus quedan solo en la red privada |
| `random_password` | 2 | contraseñas de PostgreSQL (32) y Grafana (24); no aparecen en el código |

Ciclo: `terraform init` → `plan` → `apply` (crea todo) → `output` (URLs) → `destroy` (borra todo).
El token de Railway va en `secret.auto.tfvars` y el estado en `terraform.tfstate`; ambos están en `.gitignore`.
`deploy/docker-compose.yml` reproduce el mismo entorno en local con los mismos nombres internos.

## 9. Monitoreo y observabilidad

- **Métricas:** cada microservicio publica `/actuator/prometheus` en el puerto de administración 9091 (privado):
  peticiones por endpoint y código, histograma de latencia con SLO de 100/300/500 ms y 1 s, CPU, memoria, hilos, GC
  y conexiones de HikariCP.
- **Recolección:** Prometheus 3.5 cada 15 s, retención de 7 días.
- **Tablero:** Grafana 11.6 aprovisionado como código, 13 paneles (disponibilidad, throughput, latencia p50/p95/p99,
  errores 4xx/5xx, CPU, heap, hilos, conexiones a la BD, GC).
- **Alertas:** 5 reglas en Prometheus (servicio caído, errores 5xx > 5 %, p95 > 1 s, CPU > 85 %, heap > 85 %) y 3 alertas
  de Grafana (servicio caído, errores 5xx, latencia p95).
- **Logs:** salida estándar de cada contenedor (Railway *View logs* / `docker compose logs`).

## 10. Evaluación de rendimiento

Prueba con k6 (`performance/k6/prueba-carga.js`): 5 minutos, hasta 40 usuarios virtuales, recorriendo frontend, API y BD.

| Métrica | Línea base (Docker local) | Railway (2 dic 2026) | Umbral |
|---|---|---|---|
| Peticiones | 14 798 | 15 300 | — |
| Throughput | 49.3 req/s | 51.0 req/s | — |
| Tasa de errores | 0 % | 0 % | < 1 % ✔ |
| Latencia promedio | 150.5 ms | 137.9 ms | — |
| Latencia p95 | 739.8 ms | 164.6 ms | < 800 ms ✔ |
| Latencia p99 / máxima | 3 150 ms / 5 909 ms | 463 ms / 4 171 ms | — |
| Inicio de sesión (promedio) | 2 093 ms | 140 ms | — |

El endpoint más lento fue `/getUsuarioLogin` (p95 4.26 s): BCrypt costo 12 más `open-in-view=true` retenían conexiones
del pool (10/10 activas) con la CPU al 100 %. Se desactivó `spring.jpa.open-in-view` (incidencia I-04).
En Railway desapareció la cola de latencia (p99 463 ms), aunque el promedio por petición sube por la latencia de red hasta
`us-east4`. La mejora combina `open-in-view=false` y más CPU disponible; la medición local que separaría ambos efectos se
invalidó por falta de memoria (I-05). Análisis completo en `performance/README.md`.

## 11. Bitácora de incidencias de la Unidad III

Resumen; el detalle (evidencia, diagnóstico, corrección, nueva ejecución, resultado) está en `docs/BITACORA-UNIDAD3.md`.

| # | Incidencia | Estado |
|---|---|---|
| I-01 | Login en Railway respondía 502 por reenviar los encabezados de la API | corregido |
| I-02 | Registro con correo repetido respondía 500 | seguro, mejora de mensaje pendiente |
| I-03 | Semgrep: 13 acciones de GitHub con etiqueta movible | corregido, CI en verde |
| I-04 | p99 de 3.1 s y pool de conexiones saturado | corregido: en Railway p95 165 ms y p99 463 ms |
| I-05 | Segunda prueba de carga invalidada por falta de memoria | pendiente de repetir |
| I-06 | Límite del plan Trial de Railway | resuelto: workspace Pro de la empresa, `terraform apply` con 16 recursos |
| I-07 | Token de Railway visible en un error de Terraform (pegado sin comillas) | token rotado; `*.tfplan` ignorado |
| I-08 | Verificar Prometheus sin exponerlo a Internet | verificado por logs de Railway y Grafana |
