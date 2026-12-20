# RetailPro | Proyecto de Análisis de Datos

Proyecto académico desarrollado en el curso de Análisis de Datos de Coderhouse. El objetivo es organizar y analizar información de ventas de productos tecnológicos para obtener indicadores útiles para la toma de decisiones comerciales.

## Herramientas

- **SQL Server y SQL (T-SQL):** creación de tablas, carga de datos y consultas analíticas.
- **Power BI:** trabajo de transformación y visualización de datos (archivo `.pbix` incluido en el repositorio).
- **GitHub:** almacenamiento y documentación de entregables.
- **Microsoft Copilot:** asistencia en la revisión y documentación; las propuestas requieren validación humana.

## Archivos principales

| Archivo | Descripción |
| --- | --- |
| `ventas_tech_db.sql` | Estructura y datos de la base de ventas. |
| `m4_consultas_negocio.sql` | Consultas de negocio: resumen mensual, ranking de productos y otros indicadores. |
| `m5_consultas_joins.sql` | Consultas que relacionan ventas, clientes, productos y categorías. |
| `modulo2_unidad1_diseno.sql` | Trabajo de diseño de base de datos del módulo 2. |
| `modulo2_unidad2_bodegatech.sql` | Ejercicio del módulo 2 sobre BodegaTech. |
| `Pipeline_ETL_Moreno_Ezequiel.pbix` | Archivo de Power BI para el trabajo de ETL. |
| `Documentación Power BI.docx` | Documentación del trabajo en Power BI. |
| `Descargar Entregable_Final_PowerBI_Corregido.docx` | Documento de entrega relacionado con Power BI. |

## Cómo ejecutar los scripts SQL

1. Abrir **SQL Server Management Studio (SSMS)** o un editor compatible con SQL Server y conectarse a una instancia de SQL Server con permisos para crear tablas e insertar registros.
2. Crear o seleccionar una **base de datos de trabajo** destinada al proyecto.
3. Abrir `ventas_tech_db.sql`, revisar las instrucciones y ejecutarlo en la base de datos seleccionada para crear y poblar las tablas.
4. Ejecutar **solo las secciones de consultas** de `m4_consultas_negocio.sql` y `m5_consultas_joins.sql` sobre las tablas ya cargadas.
5. Verificar los resultados y los recuentos de registros antes de utilizarlos en informes.

> **Precaución:** algunos scripts de entregas incluyen instrucciones `DROP TABLE`, `CREATE TABLE` e `INSERT`. No se deben ejecutar repetidamente sobre una base con datos que se deseen conservar. Revisar cada archivo antes de ejecutarlo y trabajar en una base de pruebas.

## Análisis incluidos

- Resumen ejecutivo mensual: facturación, número de operaciones y ticket promedio.
- Ranking de productos según facturación.
- Consultas con `INNER JOIN` para integrar información de ventas, clientes, productos y categorías.
- Consultas con `LEFT JOIN` para identificar entidades sin ventas.

## Alcance y limitaciones

Los datos de ejemplo de los scripts de ventas incluyen **10 operaciones de marzo de 2024**. Esta muestra sirve para comprobar consultas y practicar el análisis, pero no permite inferir tendencias comerciales generales. La facturación no equivale a rentabilidad: no se incluyen costes suficientes para calcular márgenes.

## Autor

Ezequiel Moreno · Proyecto académico de Coderhouse.
