## Monkey

* **Videos**:  [**Link**](https://drive.google.com/drive/folders/1JRHECgRdWPKIO78k-jfQlz-dqGI0Gok1?usp=sharing)




### Ejecucion 500 Eventos

* **Throttle:** 300  
* **Seed:** 1764630862729  

* **Log:** [monkey_500.log](https://github.com/user-attachments/files/23835943/monkey_500.log)

* **Video:** [Video](https://drive.google.com/file/d/1uKQyYA5ktcin3Ue7yCWm7OYS74zCUXyn/view?usp=sharing)

* **Resultado:** No se encuentran fallos en el app.




### Ejecucion 5000 Eventos

* **Throttle:** 0  
* **Seed:** 1764642136180  

* **Log:** [monkey_5000.log](https://github.com/user-attachments/files/23836457/monkey_5000.log)

* **Video:** [Video](https://drive.google.com/file/d/1uKQyYA5ktcin3Ue7yCWm7OYS74zCUXyn/view?usp=sharing)

* **Resultado:**  
  Se evidencia un fallo en los eventos de navegación debido a la velocidad del Monkey al enviar eventos, sumado a que la app no valida el fragmento actual antes de permitir avanzar a una navegación que no existe desde el estado actual.

* **ISSUE:**  
  https://github.com/haroldVirguez/VINYLS-MOBILE/issues/108

<img width="720" height="480" alt="image" src="https://github.com/user-attachments/assets/811f0e68-7744-4923-83e5-3b6e693884db" />




### Ejecución 10000 Eventos

* **Throttle:** 300  
* **Seed:** 1764642780066  

* **Log:**  [monkey_10000.log](https://github.com/user-attachments/files/23836566/monkey_10000.log)

* **Video:**  
  [Video](https://drive.google.com/file/d/1d-XTgkRs4a_LcMh5-N0gH-dixgE2apNl/view?usp=sharing)



### Análisis

Vemos cómo para **500 y 10000 eventos** la aplicación funciona sin fallos usando un *throttle de 300 ms*.  
Esto permite que las navegaciones se completen y evita que la app se bloquee o falle.

Por otro lado, **al no usar throttle**, la aplicación crashea cerca de los **2000 eventos**, tal como se observa en el issue relacionado.  
La causa principal es la **ausencia de validación del fragmento actual** antes de ejecutar la navegación, lo cual se vuelve crítico bajo cargas rápidas generadas por Monkey.



---

## Ripper (Firebase Test Lab)

<img alt="image" src="https://github.com/user-attachments/assets/ee0955ec-9151-4f44-b952-2a6428fa4b9e" />



* **Video:**  
  [Link](https://drive.google.com/file/d/1VhGRwsmgErIImmtzC3aHhfstB2frrnjy/view?usp=sharing)



* **Imagen del mapa de recorrido:**  
  [URL](https://drive.google.com/file/d/12EXE0ThtGUOVMqQ9IRdUEJIshUowwhMs/view?usp=sharing)

Para ver en completitud la ruta que tomó el ripper ingrese al link señalado arriba. En esta imagen vemos como fue el flujo que tomo el Firebase Test Lab. La aplicacón fue recorrida en su totalidad y paso varias veces por las mismas pantallas. Se interactuó con varios elementos como lo fueron InputTexts, DropDowns, Buttons y la navegacion con el menu interno del App.

<img width="1080" height="640" alt="image" src="https://github.com/user-attachments/assets/38798882-0b39-4ade-ba28-7e587b91c509" />





### Issues encontrados

Se presentan los siguientes hallazgos en la ejecución de Ripper:

<img width="1080" height="640" alt="image" src="https://github.com/user-attachments/assets/61ff9f96-c97b-43b1-af03-aad550a0f524" />

Vemos como solo hay una alerta y es relacionado a que tanto tamaño tienen los objetos tactiles, en este caso el elemento de la lista de Albumes. Pero si hacemos un analisis visual vemos que solo lo detecto luego de que el elemento fue escrolleado hasta la mitad, es decir, **no es el elemento como tal** sino el momento en que se tomo el screen shot. En la Imagen siguiente se puede ver con mas claridad:


<img width="240" height="480" alt="image" src="https://github.com/user-attachments/assets/563105fa-be45-49a3-b310-ec83771d49c6" />


### Análisis

En esta ejecucion del ripper pudimos probar todos los flujos del APP y no hubo ningun crasheo del app. Por lo que la prueba fue satisfactoria.

