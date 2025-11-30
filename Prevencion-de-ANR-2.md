## Nuevo análisis y recomendaciones
A partir de los resultados anteriores y los ajustes implementados se realizaron nuevos análisis, incluyendo las nuevas funcionalidades de la aplicación para investigar y mitigar posibles causas de ANR y degradación de rendimiento.

# Análisis de ANR mediante Firebase Test Lab

## Objetivo
Evaluar y mitigar riesgos de ANR (Application Not Responding) mediante la ejecución de pruebas automatizadas en Firebase Test Lab, con el propósito de mejorar la estabilidad y la experiencia del usuario antes de la publicación de la aplicación.

## Herramienta utilizada
**Firebase Test Lab** actúa como una infraestructura de pruebas en la nube que permite ejecutar la APK sobre una amplia matriz de dispositivos físicos y virtuales. La plataforma facilita pruebas sistemáticas, reproducibles y orientadas a detectar comportamientos anómalos bajo condiciones reales de uso.

## Metodología aplicada
1. **Carga del artefacto:** Se sube la APK a la consola de Test Lab para iniciar el proceso de evaluación.
2. **Ejecución de pruebas:**
    - **Robo Tests**, que exploran automáticamente la interfaz para cubrir de forma amplia los distintos caminos de navegación.
    - **Pruebas instrumentadas**, diseñadas para validar flujos críticos y comportamientos específicos de la aplicación.
3. **Análisis posterior:** Se revisan los informes generados por Test Lab para identificar señales tempranas de ANR, bloqueos en el hilo principal, operaciones costosas y cualquier cuello de botella asociado al rendimiento.

## Resultados obtenidos
En cada ejecución, Firebase Test Lab genera un conjunto completo de artefactos que permiten un análisis profundo:

<img width="994" height="689" alt="image" src="https://github.com/user-attachments/assets/76064f11-ed09-44c8-9830-b31dc0f35950" />


## Graficos de rastreo

<img width="1010" height="839" alt="image" src="https://github.com/user-attachments/assets/950c6dd6-86c6-4dd7-97c5-0fff9e7b096e" />

<img width="1021" height="878" alt="image" src="https://github.com/user-attachments/assets/1ce5106e-4775-44ea-a593-52bd5330221f" />


## Capturas de pantalla

<img width="992" height="897" alt="image" src="https://github.com/user-attachments/assets/0fb67efb-8169-4b4e-b737-8647e63666e3" />
<img width="1016" height="904" alt="image" src="https://github.com/user-attachments/assets/7ec6314b-873d-45a5-8747-851c37efad48" />


## Video

https://github.com/user-attachments/assets/d1675ad9-d9d5-4e4a-a59a-791a5b341f55


https://github.com/user-attachments/assets/6b146e1b-f2fa-4835-8865-d99ffc40457b

## Resumen de la prueba de rastreo
<img width="973" height="903" alt="Captura de pantalla 2025-11-29 201539" src="https://github.com/user-attachments/assets/f6106ad1-c04a-4157-9d5e-6594566d760a" />

<img width="978" height="920" alt="Captura de pantalla 2025-11-29 201605" src="https://github.com/user-attachments/assets/7b88db6f-ea8a-44b7-a623-fbd6d88fb3af" />


## Análisis comparativo: ejecuciones Robo (moto g(30) API 31 vs Pixel 5 API 30)

Resumen breve

- Se comparan dos ejecuciones tipo Robo realizadas en Firebase Test Lab sobre dos dispositivos distintos: un Motorola moto g(30) (API 31) y un Pixel 5 (API 30).
- Ambas ejecuciones tuvieron una duración aproximada de 5 minutos y ofrecen métricas de arranque, CPU, memoria y eventos de interacción.

Métricas clave observadas

- Tiempo para la visualización inicial
  - moto g(30) (API 31): ~2.8 s (2s 802 ms).
  - Pixel 5 (API 30): ~0.89 s (890 ms).
- Perfil de CPU
  - Ambos trazados muestran picos periódicos de actividad en tiempo de ejecución; el moto g(30) presenta picos más frecuentes y más dispersos.
- Memoria (RAM)
  - En ambas pruebas hay una tendencia creciente durante la sesión con un patrón escalonado (sawtooth). En las muestras analizadas el máximo observado ronda los cientos de MB (≈100–200 MB dependiendo del gráfico).
- Red
  - Tráfico de red mínimo durante la prueba; la actividad principal parece local (UI, procesamiento y renderizado de vistas/imágenes).
- Interacciones
  - Pulsaciones sostenidas en ImageView, clicks en FrameLayout y desplazamientos en ScrollView en los primeros instantes de la ejecución.

Observaciones comparativas

- Diferencia de tiempo de arranque: el Pixel 5 arranca mucho más rápido que el moto g(30). Esto puede explicarse por diferencias de hardware (CPU, memoria, velocidad de I/O), versión de Android (API 30 vs 31), y/o estado del artefacto (cold vs warm start).
- CPU: el moto g(30) muestra picos de CPU más constantes, lo que indica más trabajo periódico o mayor esfuerzo en el hilo principal o workers durante la sesión.
- Memoria: ambas ejecuciones muestran crecimiento de memoria con picos; este patrón sugiere asignaciones repetidas y liberaciones parciales. Si el crecimiento es sostenido puede indicar fugas de memoria o acumulación por cachés no controladas.
- Riesgo de ANR: los picos de CPU en combinación con operaciones de UI (pulsaciones, desplazamientos) incrementan el riesgo de interacciones lentas o ANR en dispositivos de gama baja.


## Análisis de accesibilidad
<img width="970" height="925" alt="image" src="https://github.com/user-attachments/assets/cd6b3836-4232-4f0c-b839-7b29f575c8e2" />

<img width="956" height="907" alt="image" src="https://github.com/user-attachments/assets/e17d6587-d270-479a-85ba-34fbaf98397b" />


- Dispositivos analizados (Robo Tests): Pixel 5 (API 30) y moto g(30) (API 31).
- Resultados visibles en las capturas:
  - Pixel 5: se encontraron **18 problemas** de accesibilidad.
  - moto g(30): se encontraron **15 problemas** de accesibilidad.
- Tipos de problemas recurrentes (visibles en los informes): problemas de contraste (aprox. 9 entradas), tamaño de objetivos táctiles (al menos 1 entrada) y etiquetas de contenido faltantes o incompletas.

Impacto principal

- Contraste bajo: dificulta la lectura de textos y la identificación de elementos para usuarios con baja visión o en condiciones de luz adversas. Afecta usabilidad y cumplimiento de estándares (WCAG).
- Tamaño de objetivos táctiles: botones o controles con áreas táctiles menores al mínimo recomendado incrementan errores de interacción, especialmente para usuarios con movilidad reducida.
- Etiquetas de contenido (contentDescription) faltantes: elementos interactivos sin descripciones hacen la navegación con lectores de pantalla (TalkBack) confusa o inútil.

Evidencias (capturas)

- En los informes hay capturas que muestran áreas problemáticas marcadas (ej.: controles flotantes y tarjetas con texto de bajo contraste). Estas capturas deben ser usadas como referencia para reproducir y corregir cada caso.


