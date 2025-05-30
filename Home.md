# Wiki del Proyecto
## Análisis Financiero

## 1. Introducción

Este proyecto tiene como objetivo aplicar técnicas de análisis de datos y visualización interactiva para explorar información financiera de clientes. Se integraron datos desde un archivo CSV y una base de datos SQLite, procesados con Pandas y visualizados con Bokeh.

Para permitir el análisis cruzado, se generó una relación mediante un campo `Customer Id` que permitió fusionar lógicamente ambas fuentes de datos, inspirándose en ejemplos del módulo. El propósito es identificar patrones, comportamientos financieros relevantes y brindar soporte visual a la toma de decisiones.

---

## 2. Marco Teórico de Tecnologías/Librerías Usadas

🔹 Python

Python es un lenguaje de programación interpretado, de alto nivel y con una sintaxis clara y legible, ampliamente utilizado en ciencia de datos e inteligencia artificial debido a su gran ecosistema de librerías especializadas. Su flexibilidad lo convierte en una herramienta ideal para prototipado rápido y análisis exploratorio de datos (Van Rossum & Drake, 2009).

🔹 Pandas

Pandas es una biblioteca de código abierto que ofrece estructuras de datos rápidas, flexibles y expresivas diseñadas para trabajar con "datos relacionales" o "etiquetados" de manera sencilla. Su estructura central, el DataFrame, permite manipular datos tabulares, hacer operaciones de limpieza, filtrado, agregación y más (McKinney, 2010). Es esencial para tareas de preprocesamiento y análisis exploratorio.

🔹 SQLite

SQLite es un motor de base de datos relacional, ligero y sin servidor, ampliamente utilizado en aplicaciones embebidas, móviles y de escritorio. Es útil para almacenar datos estructurados localmente y realizar consultas SQL sin requerir infraestructura adicional. Su integración con Python a través del módulo sqlite3 facilita el análisis de bases de datos desde notebooks (Owens, 2010).

🔹 Bokeh

Bokeh es una biblioteca de visualización interactiva en Python que permite construir gráficos dinámicos e intuitivos directamente en navegadores web. Es especialmente útil para dashboards o reportes donde se requiere interacción del usuario (por ejemplo, selección de datos, zoom, tooltips) (Bokeh Development Team, 2024). Comparado con otras librerías como Matplotlib, Bokeh se enfoca en el diseño web responsivo.

🔹 Jupyter Notebook

Jupyter Notebook es un entorno computacional que permite combinar código ejecutable, visualizaciones, ecuaciones y texto explicativo en un mismo documento interactivo. Su uso está ampliamente difundido en ciencia de datos y educación, ya que facilita la trazabilidad del análisis y mejora la documentación del proceso (Kluyver et al., 2016).

---

## 3. Descripción del Dataset Usado

Se trabajó con dos fuentes de datos:

- **`credit_dataset.csv`**: contiene información personal de los clientes como nombres, país, correo electrónico, saldo y fecha de suscripción.

- **`transactions.db`** (tabla `transactions`): contiene los movimientos financieros por cliente, detallando fecha, depósitos, retiros y saldo.

Ambos datasets fueron relacionados mediante la columna `Customer Id`. Esta clave fue incorporada de forma controlada al dataset de transacciones para facilitar su fusión con la base de clientes, permitiendo un análisis unificado. Esta decisión se tomó siguiendo buenas prácticas de integración de datos y conforme al ejemplo mostrado por el docente.

---

## 4. Descripción de los Pasos Realizados en el Proyecto

### 4.1. Carga e Integración de Datos

- Se leyó el archivo CSV con Pandas.
- Se accedió a la base de datos SQLite y se extrajeron los datos de la tabla `transactions`.
- Se realizó un `merge` de ambos datasets utilizando el campo `Customer Id`.

### 4.2. Limpieza y Transformación

- Se estandarizó el formato de fechas (`datetime`).
- Se eliminaron comas en los montos para convertir los valores a `float`.
- Se creó una columna `Mes` para facilitar la agrupación por periodos temporales.

### 4.3. Análisis de Datos

- Se agruparon los datos utilizando `groupby()` para calcular totales de depósitos, retiros y saldos por cliente, país y mes.
- Se identificaron clientes más activos y patrones de comportamiento financiero.

### 4.4. Visualizaciones Generadas

- **Depósitos y Retiros por Mes:** Representa el flujo financiero mensual.
- **Top 10 Clientes por Depósitos/Retiros:** Barras horizontales para visualizar actividad.
- **Distribución por País:** Muestra los países con mayor volumen financiero.
- **Top 10 Clientes con Mayor Saldo Final:** Identifica los clientes con más fondos disponibles.
- **Gráfico libre (Cliente VIP vs Frecuencia):** Visualización complementaria de clientes destacados.

> Todas las visualizaciones fueron generadas con Bokeh y permiten interacción dinámica (hover, zoom, filtros).
> Ejemplo de grafica
![imagen](https://github.com/user-attachments/assets/985de5f9-8908-4bc3-ad37-072d91bd92e7)


---

## 5. ✅ Conclusiones

- La limpieza y estandarización de datos fue clave para asegurar la calidad del análisis.
- Se identificó una fuerte concentración de depósitos y saldos en ciertos clientes y países.
- Las visualizaciones permiten comunicar los hallazgos de forma clara y atractiva.
- Bokeh demostró ser una herramienta poderosa para presentar datos financieros de manera interactiva.
- Este ejercicio demuestra cómo la integración de fuentes diversas puede enriquecer el análisis en proyectos de inteligencia artificial aplicada.

---

## 6. Bibliografía


- [Bokeh Documentation](https://docs.bokeh.org/en/latest/)  
  Bokeh Development Team. (2024). *Bokeh Documentation*. https://docs.bokeh.org/en/latest/

- [Jupyter Documentation](https://jupyter.org/documentation)  
  Kluyver, T., Ragan-Kelley, B., Pérez, F., Granger, B., Bussonnier, M., Frederic, J., ... & Willing, C. (2016). *Jupyter Notebooks – a publishing format for reproducible computational workflows*. In F. Loizides & B. Schmidt (Eds.), *Positioning and Power in Academic Publishing: Players, Agents and Agendas* (pp. 87–90). IOS Press.

- [Pandas Documentation](https://pandas.pydata.org/docs/)  
  McKinney, W. (2010). *Data Structures for Statistical Computing in Python*. Proceedings of the 9th Python in Science Conference.

- [SQLite Documentation](https://www.sqlite.org/docs.html)  
  Owens, M. (2010). *The Definitive Guide to SQLite* (2nd ed.). Apress.

- [Python Official Docs](https://docs.python.org/3/)  
  Van Rossum, G., & Drake, F. L. (2009). *Python 3 Reference Manual*. CreateSpace.

