# Handling Task Failures and Monitoring Jobs Performance

## 1. Handling Task Failures

### 1.1 Repair and Rerun

**Repair and Rerun** permite recuperar ejecuciones fallidas de un Lakeflow Job sin tener que volver a ejecutar todo el Job desde cero.

Su objetivo es reducir el tiempo y los recursos necesarios para recuperarse de errores.

Cuando una tarea falla (`Task Failure`), podemos:

- Modificar la tarea y volver a ejecutarla.
- Modificar sus parámetros y volver a ejecutarla.
- Ejecutar únicamente las tareas fallidas, evitando repetir las que terminaron correctamente.

### 1.2 Repair Run

Un **Repair Run** permite volver a ejecutar las tareas que han fallado dentro de una ejecución del Job.

**Ventajas:**
- Reduce el tiempo de recuperación.
- Evita ejecutar de nuevo tareas que ya finalizaron correctamente.
- Reduce el consumo de recursos y costes.
- Permite corregir parámetros o configuraciones antes de reintentar.

### 1.3 After Repair Run

Después de realizar un Repair Run:

- Las tareas fallidas vuelven a ejecutarse.
- Las tareas que ya finalizaron correctamente no necesitan repetirse.
- El historial del Job conserva información de la ejecución y su reparación.

---

## 2. Monitoring Jobs Performance

Databricks proporciona herramientas para supervisar las ejecuciones, analizar el rendimiento e identificar posibles cuellos de botella (*bottlenecks*).

Las dos herramientas principales estudiadas son:

- **System Tables**
- **Spark UI**

### 2.1 System Tables: `system.lakeflow`

`system.lakeflow` es un catálogo integrado y de solo lectura (*read-only*) que registra la actividad de los Jobs de Databricks en la región.

Permite analizar:
- Duración de las ejecuciones.
- Rendimiento de las tareas.
- Concurrencia de los Jobs.
- Cumplimiento de los SLA.
- Consumo y eficiencia de recursos.

#### Timeline Tables

Las tablas de tipo Timeline dividen las ejecuciones en intervalos horarios.

Utilizan dos campos importantes:

- `period_start_time`: inicio del intervalo.
- `period_end_time`: final del intervalo.

Esto permite analizar la duración, la concurrencia y el cumplimiento de los SLA a lo largo del tiempo.

#### Key Tables

| Table | Description |
|---|---|
| `jobs` | Información básica de los Jobs. |
| `job_tasks` | Definiciones básicas de las tareas. |
| `job_run_timeline` | Historial temporal de las ejecuciones de Jobs. |
| `job_task_run_timeline` | Historial temporal de las ejecuciones de cada tarea. |
| `pipelines` | Información básica de los pipelines. |

### 2.2 Spark UI

**Spark UI** permite analizar cómo Spark ejecuta las operaciones y localizar problemas de rendimiento.

Ayuda a identificar:

- **Task timing:** cuánto tarda cada tarea.
- **Task overlaps:** qué tareas se ejecutan simultáneamente.
- **Planning time:** tiempo dedicado a planificar la ejecución.
- **Execution time:** tiempo dedicado a ejecutar las operaciones.
- **Bottlenecks:** operaciones que ralentizan el procesamiento.

Su objetivo es optimizar el rendimiento y mejorar la eficiencia de los recursos.

---

## 3. Key Takeaways

| Concept | What to remember |
|---|---|
| Repair and Rerun | Recupera ejecuciones fallidas sin repetir necesariamente todo el Job. |
| Repair Run | Permite volver a ejecutar las tareas fallidas y modificar parámetros. |
| `system.lakeflow` | Catálogo de solo lectura que registra la actividad de los Jobs. |
| Timeline Tables | Permiten analizar duración, concurrencia y SLA. |
| Spark UI | Ayuda a identificar cuellos de botella y optimizar Spark. |

## 4. Exam Focus

Debes saber distinguir:

- **Repair Run vs. Full Rerun:** Repair Run permite recuperar tareas fallidas sin repetir las que ya finalizaron correctamente.
- **System Tables vs. Spark UI:** System Tables sirven para analizar el historial y la actividad de los Jobs; Spark UI permite investigar el comportamiento y rendimiento de Spark.
- **`job_run_timeline` vs. `job_task_run_timeline`:** la primera analiza ejecuciones de Jobs; la segunda, ejecuciones de tareas individuales.