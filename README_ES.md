# De Hojas de Cálculo Desconectadas a un Dashboard de Negocio

**Proyecto de portafolio · Meryulis Zambrano**

*English version: [README.md](README.md)*

## El problema del negocio

**Northline Digital Solutions** es una pequeña empresa **ficticia** de servicios tecnológicos en Columbia Británica. Ofrece desarrollo de software a medida, desarrollo web, analítica de negocio, automatización de procesos, integraciones de IA y de API, evaluaciones de ciberseguridad, hosting web y soporte técnico.

Como muchas empresas pequeñas, maneja su operación en **cinco archivos separados**, cada uno a cargo de una persona distinta. Como nada está conectado, la gerencia no puede responder fácilmente preguntas básicas:

- *¿Cuánto nos deben los clientes y desde hace cuánto?*
- *¿Facturamos todos los proyectos terminados?*
- *¿Qué servicios generan más ingresos y cuáles están creciendo?*

Este proyecto conecta los cinco archivos y los convierte en información confiable para el negocio, de la misma forma en que muchas empresas pequeñas pasan de hojas de cálculo a dashboards.

> **Nota:** todos los datos son inventados y se generaron para este portafolio. La empresa y sus clientes no existen.

## Fases del proyecto

| Fase | Herramienta | Estado |
|---|---|---|
| **1. Limpieza e integración de datos** | Python (pandas) en Google Colab | ✅ Completa |
| **2. Base de datos relacional** | MySQL | ⏳ Siguiente |
| **3. Dashboard para la gerencia** | Power BI | ⏳ Siguiente |

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Part1_Data_Cleaning.ipynb` | Notebook de la Fase 1 (inglés) |
| `Part1_Data_Cleaning_ES.ipynb` | Notebook de la Fase 1 (español) |
| `raw_data_northline.zip` | Los cinco archivos originales "desordenados" |
| `README.md` / `README_ES.md` | Este archivo (inglés y español) |

## Los datos originales

| Archivo | Lo maneja | Contenido | Problemas principales |
|---|---|---|---|
| `clients.xlsx` | Gerente de oficina | 54 filas | Filas de título sobre el encabezado, clientes duplicados, 4 formas de escribir "BC", formatos de fecha mezclados |
| `projects.xlsx` | Líderes de proyecto | 138 filas | 30 formas de escribir 8 servicios, 14 para 4 estados, montos como texto (`$19,500`, `27,000.00 CAD`) |
| `recurring_plans.csv` | Operaciones | 42 planes | Nombres de planes inconsistentes |
| `invoices.xlsx` | Tenedor de libros | 2 hojas (2025, 2026) | Convenciones de fecha distintas en cada hoja, fechas como números de serie de Excel, facturas duplicadas, números de proyecto faltantes |
| `bank_payments.csv` | Exportación del banco | 678 filas | Fechas en mes/día/año, nombres de clientes cortados, comisiones bancarias mezcladas, números de factura escritos de 6 formas distintas o ausentes |

## Fase 1 — Qué hace el notebook

1. **Perfila** la calidad de los datos de cada archivo.
2. **Funciones de limpieza reutilizables** para nombres, montos y fechas (`name_key`, `parse_money`, `parse_date`).
3. **Crea una tabla maestra de clientes** con un `client_id` y conecta todos los archivos con ella, incluidos los nombres cortados del banco.
4. **Estandariza** servicios, estados y planes.
5. **Recupera** los números de proyecto que faltan en las facturas (cliente + servicio + monto).
6. **Empareja cada pago con una factura:** por el texto de referencia, o por cliente y monto cuando falta la referencia.
7. **Calcula las cuentas por cobrar** y su antigüedad al 30 de noviembre de 2026.
8. **Revisiones del negocio:** proyectos terminados sin facturar, ingresos por línea de servicio e ingreso recurrente mensual.
9. **Registra cada problema** en un registro de calidad de datos.
10. **Exporta cinco tablas limpias y relacionadas** para MySQL.

## Hallazgos principales

| Resultado | Valor |
|---|---|
| Problemas encontrados y corregidos | 17 tipos |
| Pagos emparejados con una factura | 655 de 655 (605 por referencia, 50 por cliente + monto) |
| Total que deben los clientes (30 de nov. de 2026) | **$169,486**, de los cuales **$34,123** tienen más de 90 días de vencidos |
| Proyectos terminados nunca facturados | **7 proyectos, $91,750** (2 marcados como facturados "Yes" en la hoja) |
| Crecimiento de ingresos | **+30%** (2025 vs. ene–nov 2026) |
| Ingreso recurrente mensual | **$10,541** |

- **Fuga de ingresos:** los proyectos terminados que nunca se facturaron solo se pudieron encontrar conectando los registros de proyectos con las facturas; la columna manual "Invoiced?" no era confiable.
- **Cambio en la mezcla de servicios:** la automatización de procesos se duplicó con creces, la integración de IA es nueva en 2026 y los planes de soporte recurrentes se duplicaron.

## Modelo de datos limpio (resultado de la Fase 1)

```
clients (client_id)
 ├── projects (project_id → client_id)
 ├── recurring_plans (plan_id → client_id)
 └── invoices (invoice_no → client_id, project_id)
       └── payments (payment_id → invoice_no)
```

## Cómo ejecutarlo

1. Abre `Part1_Data_Cleaning_ES.ipynb` (o la versión en inglés) en Google Colab.
2. Descomprime `raw_data_northline.zip` y sube los cinco archivos con el ícono de carpeta (📁 → Upload).
3. Ejecuta todas las celdas (**Runtime → Run all**). Las tablas limpias se guardan en `clean_tables.zip`.

## Herramientas

Python · pandas · NumPy · Matplotlib · Expresiones regulares · Google Colab · GitHub *(siguiente: MySQL · Power BI)*

## Por qué este proyecto

En mi trabajo anterior en cuentas por cobrar, conecté los registros de facturación con los datos de operaciones y encontré trabajos terminados que nunca se habían facturado, lo que ayudó a recuperar dos años de cuentas por cobrar pendientes. Este proyecto muestra el mismo proceso con Python, SQL y herramientas de BI.

---
*Se usaron herramientas de IA (Claude) como apoyo en la generación de los datos, el desarrollo y revisión del código, las visualizaciones y la redacción del informe.*
