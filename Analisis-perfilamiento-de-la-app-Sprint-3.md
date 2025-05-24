### 📊 Análisis de impacto de las micro optimizaciones
Gracias a la incorporación de micro optimizaciones —como el uso de funciones suspend, el manejo eficiente de ViewModel, el uso de caché en memoria y la integración de persistencia local mediante Room y DAOs— se evidencia una reducción notable en el consumo de CPU y memoria durante la ejecución de la aplicación.

Tal como se observa en las imágenes adjuntas, estas mejoras han permitido:

Disminuir el número de objetos alocados en memoria.

Reducir el tiempo de respuesta en la carga de datos, especialmente en listas de álbumes, artistas y coleccionistas.

Evitar llamadas innecesarias a la red al reutilizar datos almacenados localmente.

Optimizar la gestión de recursos al descargar la responsabilidad de acceso a datos desde la red hacia una base de datos SQLite gestionada por Room.

La incorporación de Room no solo mejora la experiencia de usuario en condiciones de conectividad limitada, sino que también distribuye la carga de trabajo de forma más equilibrada entre CPU, memoria y almacenamiento. El uso de DAOs permite un acceso estructurado, eficiente y seguro a la base de datos, reduciendo errores y mejorando el mantenimiento del código.

Estas optimizaciones, aunque pequeñas en su implementación individual, tienen un impacto acumulativo significativo en el desempeño general de la aplicación. En conjunto, fortalecen la escalabilidad del sistema y sientan las bases para un comportamiento más fluido, confiable y adaptable a futuros cambios.



# Samsung SM-A057M

### Track Memory Consumption - Antes de micro-optimizaciones(rutina crear Album)

![image](https://github.com/user-attachments/assets/64a23b8a-5e93-4d16-a11e-d7c0e1a39474)

### Track Memory Consumption - Antes de micro-optimizaciones( resto de la app)

![image](https://github.com/user-attachments/assets/5eb006dd-04f4-4755-9c52-304bf02203c6)

### Find CPU Hotspots - Antes de micro-optimizaciones(rutina crear album)

![image](https://github.com/user-attachments/assets/cda3fead-b091-4e36-94c4-703a8d7d31c8)

### Find CPU Hotspots - Antes de micro-optimizaciones(resto de la app)

![image](https://github.com/user-attachments/assets/4d192fb8-f61a-4e5d-9c66-1f8adaf3175f)

### Network - antes de micro-optimizaciones (api desplegada en nube)(rutina crear album)

![image](https://github.com/user-attachments/assets/619851d8-9d83-4462-b38c-3f21baf6cedd)

### Network - antes de micro-optimizaciones (api desplegada en nube)(resto de la app)

![image](https://github.com/user-attachments/assets/ae4c7ca7-0865-4279-9d76-87ae297dedd2)



# Xiaomi 23090RA98G

### Track Memory Consumption - Antes de micro-optimizaciones

![image](https://github.com/user-attachments/assets/cc65aac6-2bc6-4893-8927-8cbb94e38412)

### Find CPU Hotspots - Antes de micro-optimizaciones(rutina crear album)

![image](https://github.com/user-attachments/assets/d3411450-f74d-4248-acde-359d2590197a)

### Find CPU Hotspots - Antes de micro-optimizaciones(resto de la app)

![image](https://github.com/user-attachments/assets/5cd8655c-6ca4-43b9-95e4-84de4f64544f)

### Network - antes de micro-optimizaciones (api desplegada en nube)(rutina crear album)

![image](https://github.com/user-attachments/assets/03c9341b-07c8-4bde-9076-6b0de1cbf074)

### Network - antes de micro-optimizaciones (api desplegada en nube)(resto de la app)

![image](https://github.com/user-attachments/assets/de923238-49ca-4afd-81bf-2a3a3d8e826a)

