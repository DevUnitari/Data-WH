Proyecto Data Warehouse - Sistema de Monitoreo de Camiones GLP
Descripción del Proyecto
Este proyecto consiste en el diseño e implementación de una solución de Inteligencia de Negocios (BI) mediante la construcción de un Data Warehouse para un sistema de monitoreo y seguimiento de camiones de distribución de gas.
El sistema permite centralizar y analizar información operacional relacionada con camiones, conductores, rutas, zonas, eventos y reportes, con el objetivo de facilitar la toma de decisiones basada en datos.
Objetivo
Diseñar e implementar un Data Warehouse utilizando la metodología HEFESTO, integrando procesos ETL en SQL Server Integration Services (SSIS) y habilitando el análisis de datos mediante un modelo dimensional en estrella.
Arquitectura del Sistema
El proyecto se compone de tres capas principales:
Base de datos operacional (OLTP): PostgreSQL (Supabase)
Proceso ETL: SQL Server Integration Services (SSIS)
Data Warehouse: SQL Server (modelo dimensional)
Modelo de Datos
Tabla de Hechos
FactDistribucion
Dimensiones
DimTiempo
DimCamion
DimConductor
DimRuta
DimZona
Proceso ETL
El proceso ETL sigue el flujo:
1. Extracción
Datos obtenidos desde la base operacional en PostgreSQL (Supabase) mediante conexión ODBC.
2. Transformación
Se aplican reglas de limpieza y estandarización:
Conversión de tipos de datos
Tratamiento de valores nulos
Eliminación de duplicados
Homologación de estados
Normalización de fechas
3. Carga
Los datos transformados se cargan en SQL Server mediante paquetes SSIS, organizados en Data Flow Tasks por cada dimensión y tabla de hechos.
Indicadores del Proyecto
El Data Warehouse permite analizar:
Eventos por camión
Eventos por zona
Eventos por ruta
Tiempo promedio de llegada (ETA)
Cantidad de reportes
Comportamiento de conductores
Evolución temporal de eventos
🛠️ Tecnologías Utilizadas
SQL Server
PostgreSQL (Supabase)
SQL Server Integration Services (SSIS)
Power BI (visualización)
Metodología HEFESTO
