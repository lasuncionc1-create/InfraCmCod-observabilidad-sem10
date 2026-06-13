# Monitoreo

En este laboratorio exploraremos monitoreo con herramientas disponibles


## Aplicaciones
```bash
docker compose up -d --build
```

## Servicios y URLs
| Servicio       | URL                         | Notas                                  |
|----------------|-----------------------------|----------------------------------------|
| Frontend       | http://localhost:8080       | Hello World + botones de tráfico/carga |
| Backend (API)  | http://localhost:3001       | `/api/hello`, `/metrics`, `/load`      |
| Grafana        | http://localhost:3000       | admin / admin                          |
| Prometheus     | http://localhost:9090       | datasource ya provisionado             |
| Loki           | http://localhost:3100       | datasource ya provisionado             |
| Alloy (UI)     | http://localhost:12345      | estado del recolector de logs          |
| cAdvisor       | http://localhost:8081       | métricas por contenedor                |
| node-exporter  | http://localhost:9100/metrics | métricas del host                    |

## Configuraciones
- **Datasources** Prometheus y Loki (provisionados automáticamente).
- Logs etiquetados por Alloy con `tier=application` o `tier=infrastructure`.

## Actividad
- El **dashboard** (paneles de CPU + logs de app e infra).
- La **alarma** de CPU > 50%.

## Reset
```bash
docker compose down -v   # borra también dashboards/alarmas creados
```

## Limitaciones que tuve
Durante la implementación del laboratorio de observabilidad, se identificaron algunas limitaciones asociadas al entorno de ejecución basado en GitHub Codespaces y contenedores Docker.

En primer lugar, el componente node-exporter presentó problemas de compatibilidad debido a restricciones del entorno virtualizado, lo que impidió la recolección de métricas completas del sistema host.

Asimismo, el sistema de logs basado en Loki y Alloy presentó inicialmente dificultades en la ingesta y visualización de logs en Grafana, las cuales fueron resueltas parcialmente mediante reinicios del stack y ajustes de configuración.

Estas limitaciones no afectaron el funcionamiento del sistema de métricas principales, ya que Prometheus, Grafana y cAdvisor operaron correctamente, permitiendo la visualización de métricas de CPU y la configuración de alertas.

En conclusión, el laboratorio logró cumplir sus objetivos principales de observabilidad, aunque con restricciones propias del entorno de ejecución.

> Nota de versiones: el tag `prom/prometheus:latest` apunta aún a la rama 2.x (LTS),
> por eso fijamos `v3.8.1`. Promtail EOL (2026-03-02); el recolector de logs
> es Grafana Alloy.
