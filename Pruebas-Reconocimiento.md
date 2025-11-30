## Monkey

* **Videos**:  [**Link**](https://drive.google.com/drive/folders/1JRHECgRdWPKIO78k-jfQlz-dqGI0Gok1?usp=sharing)

### Ejecucion 500 Eventos
* Throttle: 300
* Seed: 1764630862729
* Log: [monkey_500.log](https://github.com/user-attachments/files/23835943/monkey_500.log)
* Video: [Video](https://drive.google.com/file/d/1uKQyYA5ktcin3Ue7yCWm7OYS74zCUXyn/view?usp=sharing)
* Resultado: No se encuentran fallos en el app.


### Ejecucion 5000 Eventos
* Throttle: 0
* Seed: 1764642136180
* Log: [monkey_5000.log](https://github.com/user-attachments/files/23836457/monkey_5000.log)
* Video: [Video](https://drive.google.com/file/d/1uKQyYA5ktcin3Ue7yCWm7OYS74zCUXyn/view?usp=sharing)
* Resultado: Se evidencia un fallo en los eventos de navegacion por la velodicad del monkey en enviar enventos y porque la app no contempla la validacion del framento actual antes de permitir avanzar a una navegacion que depronto no existe desde el fragment actual. 

[ISSUE](https://github.com/haroldVirguez/VINYLS-MOBILE/issues/108)

<img width="720" height="480" alt="image" src="https://github.com/user-attachments/assets/811f0e68-7744-4923-83e5-3b6e693884db" />


### Ejecucion 10000 Eventos
* Throttle: 300
* Seed: 1764642780066
* Log:  [monkey_10000.log](https://github.com/user-attachments/files/23836566/monkey_10000.log)

* Video: [Video](https://drive.google.com/file/d/1d-XTgkRs4a_LcMh5-N0gH-dixgE2apNl/view?usp=sharing)

### Analisis

Vemos como para 500 y 10000 eventos la aplicacion funciona sin fallos usando un throtlle de 300 ms, esto para que le de tiempo a las navegaciones de completarse y que la aplicacion no crashee. Por otro lado, si no le ponemos throttle vemos como la aplicacion crashea cerca de los 2000 eventos y esto es por lo que se evidencia en el issue relacionado al caso de ejecucion, que en pocas palabras es por no validar en el codigo si podemos hacer la transicion desde el fracmento en el que está el monkey.

## Ripper (Firebase Test Lab)

<img alt="image" src="https://github.com/user-attachments/assets/ee0955ec-9151-4f44-b952-2a6428fa4b9e" />

* Video: [**Link**](https://drive.google.com/file/d/1VhGRwsmgErIImmtzC3aHhfstB2frrnjy/view?usp=sharing)

* Imagen Del Mapa de Recorrido: [**Url**](https://drive.google.com/file/d/12EXE0ThtGUOVMqQ9IRdUEJIshUowwhMs/view?usp=sharing)

<img alt="image" src="https://github.com/user-attachments/assets/38798882-0b39-4ade-ba28-7e587b91c509" />


