# Dashboard de analítica de campañas de crédito

Dashboard de Power BI construido desde cero para reemplazar un proceso manual en Excel. Muestra el embudo completo de
aprobación de las campañas de crédito, desde el universo inicial de clientes hasta los leads finales de cada campaña, y
sigue la cosecha de cada campaña a 3 y 6 meses.

## 🎯 Contexto de negocio

La institución lanzaba cada mes varias campañas de crédito (aprobados masivos y preaprobados) en distintas líneas de
producto: EAI, Recurrente, Reenganche y más de 10 campañas piloto. El único seguimiento era una tabla histórica en Excel
con el conteo de leads por campaña: sin el detalle de los filtros, sin el embudo de aprobación y sin cosechas.

Esta solución construyó la capa analítica completa:

| Antes | Después |
|-------|---------|
| Excel manual con el conteo de leads | Power BI interactivo con 3 módulos analíticos |
| Sin detalle de filtros | Embudo completo: universo → filtros duros → filtros estratégicos → leads |
| Sin seguimiento de cosechas | Cosechas a 3M y 6M por campaña y cohorte |
| Actualización manual mensual (horas) | 3 procedimientos almacenados y un proceso documentado |

---

## 🏗️ Arquitectura

```
SQL Server (BD_Creditos)
  │
  ├── SP_LEADS_REPORTE          ← normaliza la oferta de cada campaña → HAR_LEADS_RESUMEN / HAR_LEADS_REPORTE
  ├── SP_CASCADAS_RESUMEN       ← orquesta 15 sub-procedimientos de cascada → HAR_CASCADAS_REPORTE
  └── SP_SEGUIMIENTO_CAMPAÑAS   ← calcula las cosechas → HAR_SEGUIMIENTO_RESUMEN
          │
          ▼
  Power BI Desktop (.pbix)
  ├── Pestaña Leads       — leads por campaña (aprobados, montos, rangos de score)
  ├── Pestaña Cascada     — embudo de filtros duros y estratégicos por campaña
  └── Pestaña Seguimiento — cohortes: cosechas 3M/6M, desembolsos, efectividad
          │
          ▼
  Power BI Report Server  (compartido con los equipos de negocios y riesgos)
```

---

## 📊 Módulos del dashboard

### Leads
Leads aprobados y evaluables por campaña, periodo y producto. Indicadores: total de leads, monto aprobado, distribución
por rango de score, tipo de cliente (nuevo o recurrente) y rango de oferta.

### Cascada
El embudo de filtros de cada campaña. Muestra cómo el universo inicial (más de 12 millones de clientes) se reduce con:
- **Filtros duros:** buró de crédito, nacionalidad, crédito grupal, base negativa, etc.
- **Filtros estratégicos:** reglas de elegibilidad propias de cada campaña (frecuencia, atrasos, productos excluidos,
  etc.).

Para cada filtro hay tres medidas de caída: **en cascada** (lo que el filtro quita después de los anteriores),
**individual** (lo que quitaría solo) y **única** (lo que solo ese filtro quita). Así el equipo de riesgos ve qué filtro
pesa de verdad y ajusta la política de cada campaña.

### Seguimiento
Seguimiento mensual de las cohortes de leads aprobados y preaprobados:
- monto desembolsado por campaña;
- efectividad (conversión de leads en desembolsos);
- cosecha 3M y 6M (castigos a 3 y 6 meses del desembolso), vacía mientras la cohorte no madura;
- ticket promedio y número de desembolsos.

---

## 🗄️ Procedimientos almacenados

| Archivo | Procedimiento | Propósito |
|---------|---------------|-----------|
| `sql/sp_leads_reporte.sql` | `SP_LEADS_REPORTE` | Llena HAR_LEADS_RESUMEN y HAR_LEADS_REPORTE desde la oferta |
| `sql/sp_cascadas_resumen.sql` | `SP_CASCADAS_RESUMEN` | Orquesta la cascada en 2 etapas |
| `sql/sp_seguimiento_campanas.sql` | `SP_SEGUIMIENTO_CAMPAÑAS` | Arma la tabla de seguimiento de cosechas |

### Decisiones de diseño

**Nombres de campaña normalizados en SP_LEADS_REPORTE.** El nombre de una campaña cambiaba entre periodos (por ejemplo,
`'Piloto 1'` y `'Piloto 1 – Capacidad de Pago'` eran la misma). Un `CASE WHEN` con más de 20 equivalencias lleva todas las
variantes a un código único, así la comparación histórica sigue siendo válida aunque cambie el nombre.

**Cascada en 2 etapas en SP_CASCADAS_RESUMEN.** La etapa 1 arma el embudo antes de que la tabla de oferta esté completa y
le da al equipo de riesgos un punto de validación intermedio. La etapa 2 consolida el resultado cuando negocios confirma
la oferta.

**Filtros heredados entre periodos.** El `MAESTRO_FILTROS` de cada mes parte de una copia del mes anterior y solo se
cambian los filtros nuevos. Eso mantiene la comparabilidad histórica y reduce el trabajo manual de cada mes.

**Cosechas solo con cohortes maduras.** La cosecha a 3M o 6M de una cohorte queda vacía hasta que pasan 3 o 6 meses desde
su desembolso, para no comparar cohortes inmaduras con maduras.

---

## 🛠️ Stack técnico

| Capa | Tecnología |
|------|-----------|
| Procesamiento de datos | SQL Server · procedimientos almacenados · T-SQL |
| BI y visualización | Power BI Desktop · Power BI Report Server |
| Modelo de datos | Esquema estrella con tablas intermedias HAR |
| Documentación | Guía de proceso en Markdown |

---

## 📸 Vista previa del dashboard

### Leads · resumen de campaña
![Pestaña Leads](sample_output/tab_leads.png)

### Cascada · embudo de filtros
![Pestaña Cascada](sample_output/tab_cascada.png)

### Seguimiento · cohortes
![Pestaña Seguimiento](sample_output/tab_seguimiento.png)

---

## 📋 Proceso mensual

Ver [`docs/guia_proceso.md`](docs/guia_proceso.md): la actualización paso a paso, con los puntos de validación y una guía
de solución de problemas.

---

## 📬 Contacto

**Ronaldo Chiche Surco**
[LinkedIn](https://linkedin.com/in/ronaldo-chiche) · rchiches@uni.pe
