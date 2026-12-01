# Gestor de Proyectos — Frontend

Interfaz web del Gestor de Proyectos (Spring Boot 3.5, Thymeleaf, jQuery y Bootstrap) sobre **Java 21**.
Consume la API del backend configurada en `API_URL` (por defecto `http://localhost:8081`).
La API, la base de datos y la infraestructura (Docker, Terraform, monitoreo, k6) están en
[gestor-proyectos-backend](https://github.com/SekiroK5/gestor-proyectos-backend).

![Arquitectura DevOps](https://raw.githubusercontent.com/SekiroK5/gestor-proyectos-backend/main/docs/arquitectura/arquitectura-devops.png)

## Ejecutar

```bash
./mvnw spring-boot:run          # http://localhost:8080
```

| Variable | Uso | Valor por defecto |
|---|---|---|
| `API_URL` | URL de la API del backend | `http://localhost:8081` |
| `MANAGEMENT_PORT` | puerto privado de métricas (`/actuator/prometheus`, `/actuator/health`) | `9091` |

## Pruebas

```bash
./mvnw verify                      # 30 pruebas Java + reporte JaCoCo (target/site/jacoco)
npm ci && npm run test:cobertura   # 24 pruebas JavaScript con Jest (target/js-coverage)
npx playwright test                # pruebas de integración (requiere frontend y backend arriba)
```

## Integración y despliegue continuos

- `.github/workflows/ci.yml`: en cada push y pull request compila con Java 21, ejecuta las pruebas Java y JavaScript con
  cobertura y analiza el código con Semgrep `p/default` (las acciones están fijadas a su commit SHA).
- `Jenkinsfile`: compilación con JDK 21, pruebas, SonarQube y Trivy.
- `Dockerfile`: imagen multi-etapa (Maven + JDK 21 → JRE 21, usuario sin privilegios, `HEALTHCHECK`).
- En Railway, el servicio `gestor-frontend` lo crea Terraform (`infra/terraform` del repo backend) y se redespliega
  solo con cada push a `main`.

Documentación completa: [docs/DOCUMENTO-TECNICO.md](docs/DOCUMENTO-TECNICO.md). POM original y actualizado en `docs/pom/`.
