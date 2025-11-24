# ♿ Reporte de Accesibilidad 
**Validación con Accessibility Scanner (Test de Accesibilidad)**

## 1. Introducción  

Para este sprint se realizó un ciclo completo de validación de accesibilidad utilizando la herramienta **Accessibility Scanner** (la misma app disponible en Google Play como *Test de Accesibilidad*).  
El objetivo fue identificar problemas relacionados con áreas táctiles, contraste de texto, etiquetas y elementos que pudieran afectar la experiencia de usuarios con necesidades de accesibilidad.  

- Tamaño mínimo de áreas táctiles  
- Contraste de color  
- Etiquetas y descripciones para usuarios de TalkBack  
- Espaciado y distribución  
- Elementos no alcanzables o poco accesibles  

La evaluación se ejecutó en dispositivo físico Android, revisando cada pantalla del flujo del detalle del álbum, artista y coleccionista para identificar mejoras necesarias en elementos interactivos.

---

## 2. Resultados Generales

A continuación se presentan algunas de las capturas obtenidas durante la validación de accesibilidad, junto con las correcciones aplicadas en cada caso. Estas imágenes ilustran los problemas detectados inicialmente por Accessibility Scanner y cómo fueron resueltos para cumplir con los lineamientos de accesibilidad de Android.

### Área táctil insuficiente
<img width="236" height="420" alt="Screenshot_20251119_171531" src="https://github.com/user-attachments/assets/c2056c90-f6db-4ef3-89cb-9b98de1d6599" />
<img width="236" height="420" alt="Screenshot_20251119_194202" src="https://github.com/user-attachments/assets/d41be9d8-9d9f-4212-94d7-59498bebce4d" />  

Tras ajustar los paddings, alturas y márgenes de estos componentes, se ejecutó nuevamente la herramienta. En la segunda captura se observa que **la pantalla ya no presenta sugerencias**, confirmando que las mejoras aplicadas fueron efectivas y que los elementos ahora cumplen con los estándares de accesibilidad recomendados por Android.


### Bajo contraste en el botón **“Guardar”**

<img width="236" height="420" alt="Screenshot_20251119_171619" src="https://github.com/user-attachments/assets/f4f9b1f5-d9a2-4085-9bd4-f336b092b1b8" />
<img width="236" height="420" alt="Screenshot_20251119_194212" src="https://github.com/user-attachments/assets/c2465012-d7e7-4bf6-a429-9d6f282e4738" />

Accessibility Scanner detectó un contraste insuficiente en el texto del botón **“Guardar”**, por lo que se ajustaron los colores del botón y del texto para mejorar la legibilidad y cumplir con las recomendaciones de accesibilidad; tras la corrección, la herramienta confirmó que ya no existían sugerencias relacionadas con contraste.

### Campo de entrada con área táctil y contraste insuficientes

<img width="236" height="420" alt="Screenshot_20251119_180219" src="https://github.com/user-attachments/assets/2dbd2197-193d-4ac1-92dd-4997a2b14b5e" />
<img width="236" height="420" alt="Screenshot_20251119_194313" src="https://github.com/user-attachments/assets/9e9e23bb-afbf-482c-a072-6c67fd3b0877" />
<img width="236" height="420" alt="Screenshot_20251119_200612" src="https://github.com/user-attachments/assets/880940eb-e0e9-4c98-a829-8dfc0cbaf613" />


Accessibility Scanner detectó que el campo **“Nombre de la canción”** tenía un área táctil reducida y un contraste bajo entre el texto y el fondo. Se aumentó el padding del campo y se ajustó el color del texto y del placeholder para mejorar la legibilidad y cumplir los lineamientos de accesibilidad; la validación posterior confirmó que ya no se presentan sugerencias.

---

## 3. Conclusión  
La validación con **Accessibility Scanner** permitió identificar y corregir mejoras clave en la interfaz, incluyendo áreas táctiles insuficientes, bajo contraste en texto y ajustes necesarios en los campos de entrada.  
Tras aplicar los cambios, todas las pantallas revisadas quedaron **sin sugerencias pendientes**, garantizando una experiencia más accesible, legible y usable para todos los usuarios.  