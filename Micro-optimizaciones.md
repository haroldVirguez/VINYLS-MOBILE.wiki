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

"Invalidating All RecyclerView Data" aparece cuando el adaptador invalida toda la lista (por ejemplo con notifyDataSetChanged() o reasignando la lista sin diff). Esto fuerza rebinds completos, pierde animaciones y genera trabajo extra en la GPU/CPU — visible en listas grandes o scrolleos frecuentes como jank y alto consumo de CPU. En este panorama operaciones completas provocan múltiples layout/measures y repintados (overdraw si además hay vistas superpuestas). Es un antipatrón en RecyclerView donde se dispone de actualizaciones incrementales.
Se realizo una refactorización de  `AlbumsAdapter` y `MusiciansAdapter` para usar `ListAdapter` con `DiffUtil` para actualizaciones de listas más eficientes y reemplaza el uso de la biblioteca de carga de imágenes Glide con la carga manual de imágenes mediante corrutinas y `BitmapFactory`. Además, elimina recursos de dimensiones no utilizados.