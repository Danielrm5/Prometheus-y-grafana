# Prometheus y Grafana — Monitorización de Sistemas

Repositorio de prácticas de **Administración de Sistemas Informáticos en Red (ASIR)** sobre despliegue, configuración, visualización, pruebas de carga y alertas con **Prometheus** y **Grafana** en servidores Linux Debian (`debian204`, `paris` y `roma`).

## Índice de prácticas

- [0. Introducción a Prometheus y Grafana](./0.%20Introduccion_a%20_Prometheus_y_Grafana.md)
- [1.- Instalación de Prometheus](./1.-%20Instalación%20de%20Prometheus.md)
- [2.- Instalación de Grafana](./2.-%20Instalación%20de%20Grafana.md)
- [3.- Añadir Prometheus como Data Source](./3.-%20Añadir%20Prometheus%20como%20Data%20Source.md)
- [4.- Monitorización de varios servidores](./4.-%20Monitorización%20de%20varios%20servidores.md)
- [5.- Estresando al servidor](./5.-Estresando%20al%20servidor.md)
- [6.- Creación de consultas personalizadas y diseño de nuevos paneles](./6.-%20Creación%20de%20consultas%20personalizadas%20y%20diseño%20de%20nuevos%20paneles.md)
- [7.- Alertas con gmail](./7.-%20Alertas%20con%20gmail.md)
- [8.- Tarea: Monitorización de bases de datos mariadb](./8.-%20Tarea%20-%20Monitorización%20de%20bases%20de%20datos%20mariadb.md)
- [9. Monitorización de un servidor web](./9.%20Monitorización%20de%20un%20servidor%20web.md)

## Documentación completa y recursos

- **Documento PDF recopilatorio (puntos 0 al 9):** [Prometheus-y-Grafana-Documentacion-Completa.pdf](./Prometheus-y-Grafana-Documentacion-Completa.pdf)
- **Dashboard personalizado exportado:** [MI-Dashboard-DaneilRomero.json](./MI-Dashboard-DaneilRomero.json)

## Tecnologías utilizadas

- **Prometheus** y **PromQL** (TSDB, *scraping* pull, `promtool`).
- **Grafana** (Data Sources, dashboards comunitarios y personalizados, *Unified Alerting* por Gmail SMTP).
- **Exporters:** `prometheus-node-exporter`, `prometheus-mysqld-exporter`, `prometheus-apache-exporter`.
- **Herramientas de pruebas de carga:** `stress-ng`, `mysqlslap`, `ab` (ApacheBench).
