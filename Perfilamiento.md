## Dispositivos físicos utilizados
- **Motorola Edge 40 Pro** (Android 15)
- **Motorola Moto X4** (Android 9)
- **Motorola G6 Forge** (Android 8)

## Historias de usuario perfiladas
1. **Consultar el listado de artistas**
2. **Asociar tracks con un álbum**
3. **Crear un álbum**

---

# HU 1: Consultar el listado de artistas

## Motorola Edge 40 Pro

| Métrica | Valor |
|--------|--------|
| CPU | 5% |
| Memoria  | <img alt="studio64_7bBjC9DIhc" src="https://github.com/user-attachments/assets/79692b62-cca7-41da-96ef-c6dfef6ca37d" /> |
| Threads | 55 |
| Network | <img alt="studio64_b5fKOaPZtj" src="https://github.com/user-attachments/assets/a8f83eae-50c1-4dca-83e7-d3c956b7d954" /> |

## Motorola G6 Forge

| Métrica | Valor |
|--------|-------|
| CPU | 15% |
| Memoria | <img alt="studio64_UpPhobNJB9" src="https://github.com/user-attachments/assets/80b060d0-1dd3-4ad9-94cb-6967c8dce646" /> |
| Threads | 48 |
| Network | <img alt="studio64_eLc6eGbcm4" src="https://github.com/user-attachments/assets/dd55c2b8-4b17-4822-9b61-923312d0ccc4" /> |

## Motorola Moto X4

### Valores

| Métrica | Valor |
|--------|--------|
| CPU | 10% |
| Memoria | ![CPU y Memoria](https://github.com/user-attachments/assets/9b985013-0c81-4112-8922-12d446bbab57) |
| Threads | 41 |
| Network | ![Network](https://github.com/user-attachments/assets/eac012a4-63d2-43e4-9a8b-01b7245c9633) |

---

# HU 2: Asociar tracks con un álbum

## Motorola Edge 40 Pro

| Métrica | Valor |
|--------|--------|
| CPU | 5% |
| Memoria | <img alt="studio64_UPA0roFXdv" src="https://github.com/user-attachments/assets/49e58f3a-c7e6-4443-ac36-cf42d6554a04" /> |
| Threads | 61 |
| Network | <img alt="studio64_lrbhmXrFfx" src="https://github.com/user-attachments/assets/4a2d63b1-a00c-426f-ba5d-0428e727fbb6" /> |

## Motorola G6 Forge

| Métrica | Valor |
|--------|-------|
| CPU | 25% |
| Memoria | <img alt="studio64_k5EH9PIKeO" src="https://github.com/user-attachments/assets/c9ea3597-059b-4582-8dd2-4e7499818708" /> |
| Threads | 63 |
| Network | <img alt="studio64_9QxkKVBtvb" src="https://github.com/user-attachments/assets/9e4f72b5-2074-4a25-b677-0660bd9d50c6" /> |

## Motorola Moto X4

| Métrica | Valor |
|--------|--------|
| CPU | 10% |
| Memoria | <img alt="studio64_bNaUMa9fVG" src="https://github.com/user-attachments/assets/358dda32-ceaa-4ee2-8cd9-689838f3494a" /> |
| Threads | 48 |
| Network | <img alt="studio64_wovyOJV9To" src="https://github.com/user-attachments/assets/48a771a4-9cd3-4760-a967-8ebc83d0fa45" /> |

---

# HU 3: Crear un álbum

## Motorola Edge 40 Pro

| Métrica | Valor |
|--------|-------|
| CPU | 7% |
| Memoria | <img alt="studio64_lkAALfLzWC" src="https://github.com/user-attachments/assets/5c4bf300-f073-4aa4-9d73-89c20df9eacb" /> |
| Threads | 67 |
| Network | <img alt="studio64_SCOJ0MmjgU" src="https://github.com/user-attachments/assets/b964e684-ec42-48d0-b158-e36f3cdce82c" /> |

## Motorola G6 Forge

| Métrica | Valor |
|--------|-------|
| CPU | 30% |
| Memoria | <img alt="studio64_nMh5lXRhPL" src="https://github.com/user-attachments/assets/bd8da86d-7ddc-4562-ab41-767dba9e93dd" /> |
| Threads | 52 |
| Network | <img alt="studio64_FKtyNJXWGu" src="https://github.com/user-attachments/assets/a1d56fac-7cf5-40b9-a1ef-7068fdbd25c6" /> |

## Motorola Moto X4

| Métrica | Valor |
|--------|--------|
| CPU | 13% |
| Memoria | <img alt="studio64_VYQ7JHYMnI" src="https://github.com/user-attachments/assets/b1324d5a-44d7-40f8-bd3b-74c3b02ca148" /> |
| Threads | 50 |
| Network | <img alt="studio64_SYtgre1GD8" src="https://github.com/user-attachments/assets/7874bd1c-3263-4afb-a7fa-b3d719071664" /> |

# Conclusiones

Luego de perfilar las tres historias de usuario seleccionadas en los tres dispositivos físicos (Edge 40 Pro, Moto X4 y G6 Forge), se obtuvieron las siguientes conclusiones generales:

1. Rendimiento general:
   La aplicación reacciona dentro de los tiempos esperados en todos los dispositivos. Las transiciones, listados y operaciones principales mantienen una experiencia fluida. No se presentaron ANRs ni bloqueos del hilo principal.

2. Impacto de las corutinas:
   El uso adecuado de corutinas permitió mover operaciones costosas al hilo secundario, lo cual se reflejó en menores picos de CPU y una mayor fluidez general. Esta fue probablemente la optimización con mayor impacto directo en el desempeño.

3. Uso de CPU:
   Existe variación entre dispositivos:
   - Edge 40 Pro mantiene un consumo bajo (5–7%), coherente con su hardware de gama alta.
   - Moto X4 presenta consumo medio (10%).
   - Motorola G6 Forge es el que más esfuerzo requiere (15–30%), especialmente en la HU 3 (Crear álbum), donde se percibe mayor lentitud.
   Esta diferencia confirma que el desempeño cambia de acuerdo con la fragmentación de hardware.

4. Uso de memoria:
   El consumo de memoria fue estable y proporcional a la RAM de cada dispositivo. No se identificaron fugas de memoria. La app maneja correctamente el ciclo de vida y los objetos utilizados en las pantallas probadas.

5. Consumo de batería y hardware:
   No se apreciaron indicios de consumo excesivo. No se encontró actividad persistente en segundo plano ni patrones que sugieran "energy leaks".

6. Fragmentación:
   Los resultados muestran diferencias entre dispositivos, especialmente en el Motorola G6 Forge donde el rendimiento es más limitado. La app sigue siendo utilizable, pero el hardware más antiguo sí genera tiempos ligeramente mayores al procesar los flujos más pesados.

7. Estabilidad general:
   En todos los dispositivos, la aplicación completó los flujos sin cierres inesperados, sin OutOfMemoryErrors y sin congelamientos prolongados.