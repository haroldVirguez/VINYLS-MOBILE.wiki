## ⚙️ Micro-optimizaciones  
En esta iteración se incorporaron ajustes orientados a mejorar la fluidez y la experiencia visual dentro de la aplicación.

---

### 🔄 1. Migración a **Glide** para la carga de imágenes

Se reemplazaron métodos previos de carga de imágenes por **Glide**, lo que permitió:

- Manejo más eficiente de memoria.  
- Carga asíncrona sin bloquear el **UI thread**.  
- Mejor rendimiento al trabajar con listas extensas (`RecyclerView`).

---

### 💾 2. Implementación de Glide con **caché** (disk + memory)

Se configuraron estrategias de caché para reducir descargas repetidas y acelerar el renderizado de las pantallas.

**Beneficios principales:**

- Menor tráfico de red.  
- Imágenes reutilizadas entre navegaciones.  
- Scroll más fluido y estable.

**Ejemplo de configuración de caché:**

```kotlin
diskCacheStrategy(DiskCacheStrategy.AUTOMATIC)
```

### 🖼️ 3. Uso de **placeholder** y **fallback** en la carga de imágenes

Para la pantalla de detalle del álbum se añadieron imágenes temporales y de respaldo usando Glide, con el fin de mejorar la experiencia visual mientras se carga el cover o cuando ocurre un error.

```kotlin
Glide.with(requireContext())
    .load(album.cover.toUri().buildUpon().scheme("https").build())
    .placeholder(R.drawable.placeholder_img)
    .error(R.drawable.ic_broken_image)
    .diskCacheStrategy(DiskCacheStrategy.ALL)
    .into(binding.imgAlbumCover)
```
### ✅ Resultados

- Se evita mostrar espacios vacíos al cargar el cover del álbum.
- El usuario siempre ve una imagen válida incluso si la URL falla o el recurso no existe.

---

### ⚡ 4. Corutinas + Retrofit (ya presentes desde SP1)

Desde el SP1 el proyecto ya contaba con:

- Llamadas de red `suspend` no bloqueantes mediante corutinas.  
- Integración con **Retrofit** para manejar peticiones de forma eficiente.  
- Menor carga sobre el hilo principal al ejecutar operaciones de red.

Por lo tanto, estas optimizaciones de backend/async ya estaban implementadas; en esta etapa se reforzó principalmente el desempeño en la capa de presentación (UI), especialmente en el manejo de imágenes.

---

### 📌 Resumen

Las optimizaciones aplicadas aportan:

- Mejor rendimiento visual.  
- Reducción de tiempos de carga percibidos por el usuario.  
- Menor consumo de red y recursos.  
- Experiencia de navegación y scroll más fluida.

Estas mejoras complementan el trabajo realizado en el SP1 y fortalecen la base para futuros incrementos de funcionalidad.