# 📊 Resultados y Reporte de la Estrategia de Pruebas

Durante la iteración se ejecutaron dos tipos principales de pruebas: **pruebas unitarias** y **pruebas end-to-end (E2E)**, con el objetivo de validar tanto la lógica interna del código como el comportamiento funcional completo de la aplicación **Vinyls**.

---

## 🧪 Pruebas Unitarias (JUnit)

Las pruebas unitarias fueron ejecutadas sobre el *flavor* `e2eDebug` mediante Gradle, con el siguiente comando:

**Resultado:**
```
BUILD SUCCESSFUL in 5s
31 actionable tasks: 5 executed, 26 up-to-date
```

- Todas las pruebas configuradas pasaron exitosamente.
- No se reportaron fallos ni excepciones.
- Las pruebas se enfocaron en validar la correcta inicialización de componentes, la generación de `ViewModels` y la coherencia en la arquitectura MVVM.

Los resultados se almacenan automáticamente en la carpeta:
```
app/build/reports/tests/testE2eDebugUnitTest/index.html
```
El archivo `index.html` presenta un resumen visual con los escenarios ejecutados y tiempos de respuesta.
<img alt="Screenshot 2025-11-02 at 6 07 21 PM" src="https://github.com/user-attachments/assets/12342c54-3065-4736-b31a-e19796b53027" />
---

## 🤖 Pruebas End-to-End (Kraken, Appium y Cucumber)

Las pruebas E2E se ejecutaron con el comando:

```bash
npm run test:android
```

Estas pruebas simulan la interacción del usuario dentro del emulador Android, validando la navegación, la visualización de álbumes y la carga de detalles desde la **mock API**.  
El entorno de pruebas se ejecutó con Appium (servidor en `http://127.0.0.1:4723`) y con las capacidades definidas en el archivo `mobile.json`.

**Resultado de la ejecución:**
```
2 scenarios (2 passed)
7 steps (7 passed)
```

**Evidencia generada:**
Los reportes se encuentran en el módulo `e2e-kraken`, dentro del directorio:
```
./e2e-kraken/reports/index.html
```

El archivo `index.html` presenta un resumen visual con los escenarios ejecutados, tiempos de respuesta y dispositivo utilizado.

---

## ⚠️ Registro y seguimiento de errores

- En esta ejecución **no se presentaron errores** en ninguno de los niveles de prueba.
- En caso de fallos futuros, se seguirán las siguientes buenas prácticas:
  1. Crear un **issue en GitHub** describiendo el escenario afectado.
  2. Adjuntar los **logs de Kraken/Appium** y la **captura de pantalla** del dispositivo.
  3. Etiquetar el issue con `bug`, `E2E`, o `unit-test` según corresponda.

---

## 📁 Evidencia en el repositorio

Los resultados de todas las pruebas se encuentran dentro del repositorio, organizados de la siguiente forma:

```
Vinyls-android/
├── app/
│   └── build/reports/tests/testE2eDebugUnitTest/
│       └── index.html
└── e2e-kraken/
    └── reports/
        └── index.html
```

---

## 🧩 Conclusión

La estrategia de pruebas fue ejecutada satisfactoriamente.  
Los módulos unitarios y funcionales demostraron estabilidad, y las pruebas E2E confirmaron el correcto funcionamiento de los flujos principales de la aplicación.  
Con ello, se garantiza que la versión entregada del *flavor* `e2eDebug` cumple los criterios de calidad establecidos para esta iteración.
