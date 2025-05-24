### 📊 Análisis de impacto de las micro optimizaciones
Gracias a la incorporación de micro optimizaciones —como el uso de funciones suspend, el manejo eficiente de ViewModel, el uso de caché en memoria y la integración de persistencia local mediante Room y DAOs— se evidencia una reducción notable en el consumo de CPU y memoria durante la ejecución de la aplicación.

Tal como se observa en las imágenes adjuntas, estas mejoras han permitido:

Disminuir el número de objetos alocados en memoria.

Reducir el tiempo de respuesta en la carga de datos, especialmente en listas de álbumes, artistas y coleccionistas.

Evitar llamadas innecesarias a la red al reutilizar datos almacenados localmente.

Optimizar la gestión de recursos al descargar la responsabilidad de acceso a datos desde la red hacia una base de datos SQLite gestionada por Room.

La incorporación de Room no solo mejora la experiencia de usuario en condiciones de conectividad limitada, sino que también distribuye la carga de trabajo de forma más equilibrada entre CPU, memoria y almacenamiento. El uso de DAOs permite un acceso estructurado, eficiente y seguro a la base de datos, reduciendo errores y mejorando el mantenimiento del código.

Estas optimizaciones, aunque pequeñas en su implementación individual, tienen un impacto acumulativo significativo en el desempeño general de la aplicación. En conjunto, fortalecen la escalabilidad del sistema y sientan las bases para un comportamiento más fluido, confiable y adaptable a futuros cambios.


# Huawei LYA L09

### Track Memory Consumption - Antes de micro-optimizaciones

![image](https://github.com/user-attachments/assets/49608fad-bf9d-4fca-8f4d-0c23e10f4e0b)

### Track Memory Consumption - Después de micro-optimizaciones

### Find CPU Hotspots - Antes de micro-optimizaciones

### Find CPU Hotspots - Después de micro-optimizaciones

### Network - antes de micro-optimizaciones (api desplegada en nube)

### Network - Después de micro-optimizaciones (api desplegada en nube)


# Motorola moto g84 5G

### Track Memory Consumption - Antes de micro-optimizaciones

### Track Memory Consumption - Después de micro-optimizaciones

### Find CPU Hotspots - Antes de micro-optimizaciones

### Find CPU Hotspots - Después de micro-optimizaciones

### Network - antes de micro-optimizaciones (api desplegada en nube)

### Network - Después de micro-optimizaciones (api desplegada en nube)

# Xiaomi 23090RA98G


### Track Memory Consumption - Antes de micro-optimizaciones

### Track Memory Consumption - Después de micro-optimizaciones

### Find CPU Hotspots - Antes de micro-optimizaciones

### Find CPU Hotspots - Después de micro-optimizaciones

### Network - antes de micro-optimizaciones (api desplegada en nube)

### Network - Después de micro-optimizaciones (api desplegada en nube)

