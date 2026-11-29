# Telecom Analysis

Proyecto de análisis de datos sobre el uso real de servicios móviles (llamadas y mensajes) de los clientes de ConnectaTel en México y Colombia, con datos registrados hasta el año 2024.

# Objetivos

Entender cómo los clientes usan realmente los servicios móviles para identificar patrones de consumo, detectar comportamientos atípicos y comprender qué segmentos muestran necesidades diferenciadas. El resultado es un perfil estadístico de los clientes que permite optimizar la oferta comercial, diseñar estrategias de retención y mejorar la experiencia del usuario.

Preguntas de negocio que guían el análisis:

- ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
- ¿Qué usuarios presentan valores atípicos que indiquen comportamientos inusuales, fraude o errores de registro?
- ¿Cómo varía el uso según la edad y el tipo de plan contratado?
- ¿Qué patrones ayudan a diseñar mejores planes y a mejorar la satisfacción del cliente?

# Datasets Utilizados

| Archivo | Contenido | Uso en el análisis |
| --- | --- | --- |
| `plans.csv` | Catálogo de planes: precio, minutos incluidos, GB incluidos, costo por extra | Contexto de la oferta actual |
| `users_latam.csv` | Clientes: `user_id`, edad, ciudad, fecha de registro, plan, churn | Base del perfil de usuario |
| `usage.csv` | Detalle de uso: llamadas (`duration`) y mensajes (`length`) | Métricas de consumo por usuario |

# Etapas de Analisis

1. **Carga y exploración.** Lectura de los tres CSV, revisión de `.shape` e `.info()` para conocer estructura y tipos de datos.
2. **Identificación de problemas de calidad.** Conteo y proporción de nulos, detección de sentinels (`-999` en `age`, `"?"` en `city`) y revisión de años fuera de rango en las fechas.
3. **Limpieza básica.** Reemplazo de sentinels, conversión de fechas con `errors='coerce'`, marcado de fechas imposibles como `NaT` y verificación de nulos MAR en `duration` y `length`.
4. **Summary statistics por usuario.** Agregación de `usage` por `user_id` (`cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`) y combinación con `users` mediante `merge`.
5. **Distribuciones y outliers.** Histogramas con `hue='plan'` para edad y métricas de uso, boxplots para detectar extremos y cálculo de límites con el método IQR.
6. **Segmentación.** Creación de `grupo_uso` (Bajo uso, Uso medio, Alto uso) y `grupo_edad` (Joven, Adulto, Adulto Mayor), con visualización mediante `countplot`.
7. **Insight ejecutivo.** Conclusiones y recomendaciones comerciales a partir de los hallazgos.
8. **Publicación.** Notebook y README versionados en GitHub.

## Cómo ejecutar el notebook

### Opción A: Google Colab (recomendada)

[![Open In Colab](https://colab.research.google.com/drive/1O8WUQ-bpUP_LBBZCruPU5B7iWVM7FajH?usp=sharing)](https://colab.research.google.com/github/TU_USUARIO/TU_REPO/blob/main/notebooks/connectatel_analysis.ipynb)

### Opción B: Entorno local

```bash
git clone https://github.com/sarabaquero22-prog/telecom-analysis.git
cd telecom-analysis
pip install pandas numpy seaborn matplotlib jupyter
jupyter notebook Project-ConnectaTel.ipynb
```

### Guía de reproducción

Abre el notebook en Colab con el botón de arriba, o clónalo y ábrelo con Jupyter.}

Sube plans.csv, users_latam.csv y usage.csv a la carpeta /datasets/ del entorno. En Colab puedes hacerlo desde el panel de archivos o con files.upload().

Si tus archivos están en otra ruta, ajusta las rutas en la primera celda de carga.

Ejecuta todas las celdas en orden: Runtime → Run all en Colab, o Kernel → Restart & Run All en Jupyter.

Verifica que no haya errores y que los gráficos se generen. El notebook está pensado para ejecutarse de principio a fin sin intervención manual.

### Requisitos

Python 3.9 o superior
pandas, numpy, seaborn, matplotlib

### Hallazgos principales

**Calidad de datos:** los problemas afectan a una minoría de filas pero de forma sistemática. age tenía el sentinel -999, city el sentinel "?", y ambas columnas de fecha incluían años imposibles. duration y length presentan ≈50 % de nulos cada una, pero son MAR: dependen de type.

**Uso polarizado:** la mayoría de los clientes tiene bajo consumo, mientras un grupo reducido concentra la mayor parte de los minutos y mensajes.

**Outliers reales:** las tres métricas de uso presentan extremos solo del lado alto. Se mantuvieron porque representan clientes de alto consumo, no errores de captura.

**Edad y plan:** la distribución de edad es simétrica y no diferencia entre Básico y Premium; la edad sirve para comunicar, no para rediseñar la oferta.

## Recomendaciones

**1. Lanzar un plan "Ligero" para el segmento de bajo uso.**
Va dirigido a los clientes con menos de 5 llamadas y 5 mensajes al mes, que son el grupo más numeroso de la base. Precio por debajo del Básico, mensajes ilimitados y un bloque pequeño de minutos. El objetivo no es vender más, es frenar el abandono de clientes que hoy no perciben valor en lo que pagan. Métrica: reducción del churn en ese segmento a 6 meses.

**2. Crear un plan "Ilimitado" para el cuartil superior de consumo.**
Apunta a los usuarios que hoy superan el límite del IQR en minutos y probablemente acumulan cargos extra. Minutos ilimitados con un precio fijo superior al Premium. Convierte ingresos variables e impredecibles en ingresos recurrentes y elimina la principal fuente de fricción de los clientes más rentables. Métrica: porcentaje de ese grupo migrado y variación del ingreso promedio por usuario.

**3. Diseñar un paquete "Digital" para menores de 30.**
Este grupo concentra mensajes y hace menos llamadas, un patrón que los planes actuales no reflejan. Mensajes y datos como eje del plan, llamadas como complemento. Métrica: adopción entre los clientes de 18 a 29 años.

**4. Activar alertas de consumo al 80 % del plan.**
No es un plan nuevo sino un ajuste operativo, y probablemente el de menor costo y mayor efecto inmediato. Avisar antes de que el cliente cruce el límite reduce la sorpresa en la factura y las quejas por cargos extra. Métrica: volumen de quejas por facturación y tickets de reclamo por cargos adicionales.

**5. Campaña de activación para clientes de bajo uso.**
El diagnóstico mostró que el problema no es precio sino percepción de valor, así que la palanca es el onboarding: guiar al cliente en sus primeras semanas hacia los casos de uso que sí le sirven. Métrica: variación en `cant_llamadas` y `cant_mensajes` a los 90 días del contacto.

**6. Corregir la captura en origen.**
Los sentinels de `age` y `city` y las fechas futuras no son un problema del análisis, son un problema del sistema que alimenta los datos. Sin validación en el punto de entrada, la próxima extracción volverá a traerlos. Métric

### Autor
**Sara Ceballos — Proyecto 6, Sprint 7.**
