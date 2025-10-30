# 📊 Estrategia de Pruebas Spinify – Sprint 1  
**MISW4203 – Ingeniería de Software Móvil**

---

## 👥 Integrantes
- Daniel Serna  
- Fernando Parra  
- Harold Virgüez  
- Jonatan Hernández  

---

## 1. Aplicación Bajo Pruebas

### 1.1. Nombre de la Aplicación  
**Spinify**

### 1.2. Versión  
**1.0**

### 1.3. Video Explicativo  

---

### 1.4. Descripción  

**Spinify** es una aplicación móvil que permite a los usuarios explorar y gestionar información sobre el mundo musical de forma organizada y atractiva.  
La plataforma está dirigida tanto a **visitantes**, interesados en descubrir artistas y álbumes, como a **coleccionistas registrados**, que pueden enriquecer el catálogo y compartir sus gustos musicales.

Los usuarios visitantes pueden navegar por un **catálogo interactivo de álbumes**, consultar su información detallada, acceder al listado de **artistas** y conocer sus perfiles con biografía, obras y reconocimientos.  
Además, tienen la posibilidad de explorar el **listado de coleccionistas**, visualizando sus preferencias y estilos musicales.

Por su parte, los **coleccionistas** pueden crear y administrar contenido dentro del sistema: registrar nuevos álbumes, asociar tracks a cada uno, comentar obras musicales, definir sus artistas favoritos, y gestionar su propia colección agregando álbumes para exhibir o intercambiar.  
También pueden actualizar la información de los artistas, agregar músicos a bandas, crear y asociar premios y reconocimientos otorgados por distintas organizaciones.

**Spinify** integra estas funcionalidades dentro de una **interfaz moderna** que facilita la búsqueda, filtrado y visualización de álbumes, artistas y coleccionistas, ofreciendo una experiencia centrada en la exploración musical y la participación de los usuarios.

---

### 1.5. Funcionalidades Core

#### 🎵 Álbum
- **Catálogo de álbumes:** Permite a los usuarios navegar por un catálogo visual e interactivo de álbumes, con opciones de búsqueda y filtrado.  
- **Detalle de álbum:** Muestra información completa de un álbum: nombre, carátula, descripción, fecha de lanzamiento, género, editorial, artista y lista de tracks.  
- **Creación de álbumes:** Permite a los coleccionistas agregar nuevos álbumes al catálogo con sus datos correspondientes.  
- **Comentarios de álbumes:** Permite a los usuarios escribir opiniones o reseñas sobre los álbumes.  
- **Asociación de tracks:** Posibilita agregar o editar las canciones que conforman un álbum.  

#### 👩‍🎤 Artistas
- **Listado de artistas:** Presenta todos los artistas registrados, con opciones para seleccionar y consultar sus perfiles individuales.  
- **Detalle de artista:** Despliega la biografía, fotografía, fechas relevantes (nacimiento o formación) y premios asociados a un artista.  
- **Gestión de artistas favoritos:** Los coleccionistas pueden seleccionar y mostrar sus artistas favoritos dentro de su perfil.  
- **Asociación de álbumes a artistas:** Facilita la relación entre álbumes y artistas, asegurando que cada obra esté correctamente atribuida.  
- **Asociación de músicos a bandas:** Permite actualizar la composición de una banda, agregando o editando los músicos que la integran.  

#### 💽 Coleccionistas
- **Listado de coleccionistas:** Permite visualizar los perfiles públicos de coleccionistas registrados en la aplicación.  
- **Detalle de coleccionista:** Muestra información del coleccionista, incluyendo sus artistas favoritos y álbumes asociados.  
- **Gestión de colección personal:** Los coleccionistas pueden agregar álbumes a su colección para exhibir, vender o intercambiar.  

#### 🏆 Premios
- **Creación de premios:** Los coleccionistas pueden registrar nuevos premios o reconocimientos otorgados en el sistema.  
- **Asociación de premios a artistas:** Permite vincular premios creados con los artistas correspondientes.  

---

### 1.6. Arquitectura 
👉 [Diagrama de Componentes](https://uniandes-my.sharepoint.com/:i:/g/personal/f_parrav_uniandes_edu_co/EbtwAjQ-VxJKmllDYSgzj_IB1402z3VmWo82HLfXtmpUkg?e=Rpdmcd)

👉[Diagrama de Contexto](https://uniandes-my.sharepoint.com/:i:/g/personal/f_parrav_uniandes_edu_co/EZDQHmJq_aNPqaQEDMBkpKcBN_L9biTUydF0HkTEnAjTQA?e=4qm830)

👉 [Modelo de Datos](https://uniandes-my.sharepoint.com/:i:/g/personal/f_parrav_uniandes_edu_co/ETTATREuEmVLkzDnYHDSfpUBSMkNkS7VpMXEK_Fkxpxegg?e=ZniHQJ)  

👉 [Modelo de GUI](https://www.figma.com/proto/XXYBEsHXggBVuupaVCttnD/Vinyls?node-id=120-22&p=f&t=zB8TcUT1epDuJKZu-0&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=120%3A22)  