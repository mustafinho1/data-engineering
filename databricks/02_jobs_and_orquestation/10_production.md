# Lakeflow Jobs in Production and Best Practices

## 1. Compute Selection

El compute determina los recursos utilizados para ejecutar las tareas de Databricks.

### 1.1 Interactive Clusters (All-purpose Compute)

Diseñados principalmente para desarrollo y análisis interactivo.

**Usos:**
- Ad-hoc analysis.
- Data exploration.
- Notebook development.

**Inconvenientes en producción:**
- Pueden resultar más costosos para ejecutar Jobs.
- Los recursos pueden compartirse entre usuarios.
- Disponibilidad y escalabilidad menos adecuadas para cargas automatizadas.

### 1.2 Job Clusters (Classic Jobs Compute)

Compute destinado a ejecutar tareas automatizadas.

**Características:**
- Se crea para ejecutar un Job.
- Se termina cuando finaliza la ejecución.
- Permite configurar máquinas y recursos.
- Tiene un tiempo de arranque (*startup latency*).
- Requiere gestionar su configuración y mantenimiento.

### 1.3 Serverless Compute

Databricks gestiona automáticamente la infraestructura necesaria para ejecutar los Jobs.

**Ventajas:**

- **Simplicity:** no necesitas seleccionar manualmente el tipo de VM.
- **High efficiency:** Photon está habilitado por defecto para Serverless Jobs.
- **Faster startup:** Databricks gestiona el aprovisionamiento de infraestructura.
- **Reliability:** Databricks administra la infraestructura subyacente.

### Comparación

| Característica | Interactive | Classic Jobs | Serverless |
|---|---|---|---|
| Uso principal | Desarrollo y análisis | Jobs automatizados | Jobs automatizados |
| Configuración de máquinas | Manual | Manual | Gestionada por Databricks |
| Gestión de infraestructura | Usuario | Usuario | Databricks |
| Recomendación | Desarrollo | Producción | Producción |

---

## 2. Pricing Structure

### 2.1 Classic Compute

El modelo tradicional tiene diferentes componentes de coste:

- **DBUs:** consumo de unidades de Databricks.
- **Cloud infrastructure:** coste de las máquinas virtuales y recursos del proveedor cloud.

### 2.2 Serverless Compute

Modelo de facturación simplificado:

- Se factura mediante DBUs.
- Incluye infraestructura y gestión operativa.
- Databricks administra el aprovisionamiento y escalado.

**Ventajas:**
- Menor complejidad operativa.
- Infraestructura gestionada.
- Optimizaciones automáticas.
- Posible reducción del TCO (*Total Cost of Ownership*).

---

## 3. Modular Design

Consiste en dividir procesos complejos en Jobs independientes y reutilizables.

### 3.1 Run Job Task

Permite ejecutar un Job desde otro Job.

**Ejemplo de arquitectura:**

```text
Main Job
   |
   ├── Run Job → Bronze Job
   |
   ├── Run Job → Silver Job
   |
   └── Run Job → Gold Job
```

**Ventajas:**
- **Maintainability:** facilita el mantenimiento.
- **Reusability:** permite reutilizar Jobs.
- **Team collaboration:** facilita el trabajo entre equipos.
- **Scalability:** permite ampliar los procesos de forma organizada.

###