# Reporte de Evaluación de Rendimiento y Carga
Fecha de ejecución: 2026-12-02 15:37:45

| Endpoint | Peticiones | Errores | Tasa Error | Latencia Min (ms) | Latencia Media (ms) | Latencia p95 (ms) | Latencia Max (ms) | Throughput (req/s) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Backend Healthcheck (/actuator/health) | 100 | 0 | 0% | 28 | 47.95 | 72 | 208 | 20.48 |
| Backend Metrics (/actuator/prometheus) | 100 | 0 | 0% | 99 | 155.97 | 201 | 210 | 6.39 |
| API Usuarios MariaDB (POST /buscarUsuarios) | 100 | 0 | 0% | 31 | 67.42 | 82 | 2188 | 14.71 |
| API Proyectos MariaDB (POST /buscarProyectos) | 100 | 0 | 0% | 26 | 44.45 | 62 | 133 | 22.2 |
| Frontend Home (GET /) | 100 | 0 | 0% | 37 | 58.53 | 79 | 139 | 16.93 |
