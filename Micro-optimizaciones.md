# Micro optimizaciones

### Herramienta y metodología

# Análisis Android Lint: Performance

Fecha: 2025-10-15

## Contexto
Se detectaron advertencias de rendimiento en el proyecto desde Android Lint. Capturas muestran dos estados: un listado general con `22 warnings`.

<img width="502" height="413" alt="Captura de pantalla 2025-11-14 201904" src="https://github.com/user-attachments/assets/b94b9b2c-bfae-4679-b94e-54365cfe91de" />

Resumen rápido:
- Total de detecciones de performance: 22 warnings
  - Invalidating All RecyclerView Data: 2
  - Overdraw: Painting regions more than once: 7
  - Unnecessary parent layout: 3
  - Unused resources: 10

---

## Reproducción
1. Ejecutar inspección en Android Studio: Analyze > Inspect Code.
2. O con Gradle: `./gradlew lint` (o `.\gradlew.bat lint` en Windows).
3. Revisar el panel **Android Lint: Performance**.

---

## Decisiones para resolver Warnings 

* Se eliminan fondos redundantes, usar `android:background` en el contenedor superior o ajustar estilos para evitar múltiples capas opacas.
* Se reemplazan contenedores innecesarios para reducir la profundidad del árbol de vistas.
* Se localizan y eliminan recursos no referenciados.


## Una vez implementadas estas mejoras se procede a realizar una nueva ejecucion.
Donde se identifican 2 warnings pendientes de solución.

<img width="352" height="93" alt="Captura de pantalla 2025-11-14 220806" src="https://github.com/user-attachments/assets/269f1fc4-5aee-434b-b1eb-b63f736f0d4a" />

- `AlbumsAdapter.kt` — 1 warning
- `MusiciansAdapter.kt` — 1 warning


El mensaje **“Invalidating All RecyclerView Data”** aparece cuando el adaptador invalida toda la lista, ya sea usando `notifyDataSetChanged()` o reasignando una nueva lista sin aplicar un mecanismo de diferencias. Esta operación fuerza un *rebind* completo de todos los ítems, elimina animaciones y genera trabajo adicional para la **CPU** y la **GPU**.  
En listas grandes o con desplazamientos frecuentes, esto se refleja en **jank**, pérdida de fluidez y un mayor consumo de recursos.

Cuando se invalida la lista completa, el sistema debe ejecutar múltiples ciclos de **layout**, **measure** y **draw**, e incluso puede aumentar el **overdraw** si existen vistas superpuestas. Esto se considera un **antipatrón** en `RecyclerView`, el cual está diseñado para manejar **actualizaciones incrementales** de manera eficiente.

Como solución, se realizó una refactorización de `AlbumsAdapter` y `MusiciansAdapter` para utilizar `ListAdapter` junto con `DiffUtil`, permitiendo actualizaciones más eficientes de los elementos.  
Adicionalmente, se reemplazó la biblioteca de carga de imágenes **Glide** por una estrategia de carga manual mediante **corutinas** y `BitmapFactory`. También se eliminaron recursos de dimensiones que no estaban siendo utilizados.
