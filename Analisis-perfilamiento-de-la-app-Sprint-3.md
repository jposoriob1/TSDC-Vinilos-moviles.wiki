### 📊 Análisis de impacto de las micro optimizaciones
Gracias a la incorporación de micro optimizaciones —como el uso de funciones suspend, el manejo eficiente de ViewModel, el uso de caché en memoria y la integración de persistencia local mediante Room y DAOs— se evidencia una reducción notable en el consumo de CPU y memoria durante la ejecución de la aplicación.

Tal como se observa en las imágenes adjuntas, estas mejoras han permitido:

Disminuir el número de objetos alocados en memoria.

Reducir el tiempo de respuesta en la carga de datos, especialmente en listas de álbumes, artistas y coleccionistas.

Evitar llamadas innecesarias a la red al reutilizar datos almacenados localmente.

Optimizar la gestión de recursos al descargar la responsabilidad de acceso a datos desde la red hacia una base de datos SQLite gestionada por Room.

La incorporación de Room no solo mejora la experiencia de usuario en condiciones de conectividad limitada, sino que también distribuye la carga de trabajo de forma más equilibrada entre CPU, memoria y almacenamiento. El uso de DAOs permite un acceso estructurado, eficiente y seguro a la base de datos, reduciendo errores y mejorando el mantenimiento del código.

Estas optimizaciones, aunque pequeñas en su implementación individual, tienen un impacto acumulativo significativo en el desempeño general de la aplicación. En conjunto, fortalecen la escalabilidad del sistema y sientan las bases para un comportamiento más fluido, confiable y adaptable a futuros cambios.


# Motorola moto g84 5G

### Track Memory Consumption - Antes de micro-optimizaciones(rutina crear Album)

![image](https://github.com/user-attachments/assets/b711e581-54ba-4b9b-ac56-8353d48fe19a)

### Track Memory Consumption - Después de micro-optimizaciones(rutina crear Album)

![image](https://github.com/user-attachments/assets/02c46eb1-ce4c-47fb-b616-5ce757224edc)

### Track Memory Consumption - Antes de micro-optimizaciones( resto de la app)

![image](https://github.com/user-attachments/assets/eaf02759-b5ad-4fc4-af97-dde7f7b25bff)

### Track Memory Consumption - Después de micro-optimizaciones( resto de la app)

![image](https://github.com/user-attachments/assets/a18e20a9-9275-4f87-9289-91ff91a88b61)



### Find CPU Hotspots - Antes de micro-optimizaciones(rutina crear album)

![image](https://github.com/user-attachments/assets/94541c39-6367-423d-8b52-bc39711e09e6)

### Find CPU Hotspots - Después de micro-optimizaciones(rutina crear album)

![image](https://github.com/user-attachments/assets/aa90afbb-c75c-41db-8581-0c6c5049d007)

### Find CPU Hotspots - Antes de micro-optimizaciones(resto de la app)

![image](https://github.com/user-attachments/assets/eb4f1f11-2bc6-4965-88a5-1a26e2ed6712)

### Find CPU Hotspots - Después de micro-optimizaciones(resto de la app)

![image](https://github.com/user-attachments/assets/8da7d23b-6d0c-4436-9936-d822c3c6cbc1)


### Network - antes de micro-optimizaciones (api desplegada en nube)(rutina crear album)

![image](https://github.com/user-attachments/assets/8f7e9dd0-322a-405a-8091-2095f411dbea)

### Network - Después de micro-optimizaciones (api desplegada en nube)(rutina crear album)

![image](https://github.com/user-attachments/assets/fc99b6cf-45da-45de-8533-5e8097743c0f)


### Network - antes de micro-optimizaciones (api desplegada en nube)(resto de la app)

![image](https://github.com/user-attachments/assets/db9d29a0-01ff-4800-b399-9e2e83b35e49)

### Network - Despues de micro-optimizaciones (api desplegada en nube)(resto de la app)

![image](https://github.com/user-attachments/assets/b2ee914f-22c3-40d4-9a83-5879767ed894)




# Samsung SM-A057M

### Track Memory Consumption - Antes de micro-optimizaciones(rutina crear Album)

![image](https://github.com/user-attachments/assets/64a23b8a-5e93-4d16-a11e-d7c0e1a39474)

### Track Memory Consumption - Después de micro-optimizaciones(rutina crear Album)

![image](https://github.com/user-attachments/assets/28b77642-fd1b-47e8-87c9-9aa59b75526e)

### Track Memory Consumption - Antes de micro-optimizaciones( resto de la app)

![image](https://github.com/user-attachments/assets/5eb006dd-04f4-4755-9c52-304bf02203c6)

### Track Memory Consumption - Después de micro-optimizaciones( resto de la app)

![image](https://github.com/user-attachments/assets/f4c6cd81-de0a-4c14-9622-db5429067ab2)

### Find CPU Hotspots - Antes de micro-optimizaciones(rutina crear album)

![image](https://github.com/user-attachments/assets/cda3fead-b091-4e36-94c4-703a8d7d31c8)

### Find CPU Hotspots - Después de micro-optimizaciones(rutina crear album)

![image](https://github.com/user-attachments/assets/dc5f12a0-6820-405d-8b15-d0f88fe8aab7)

### Find CPU Hotspots - Antes de micro-optimizaciones(resto de la app)

![image](https://github.com/user-attachments/assets/4d192fb8-f61a-4e5d-9c66-1f8adaf3175f)

### Find CPU Hotspots - Después de micro-optimizaciones(resto de la app)

![image](https://github.com/user-attachments/assets/8f2d4acd-076f-467f-be64-2c170dc6455f)



### Network - antes de micro-optimizaciones (api desplegada en nube)(rutina crear album)

![image](https://github.com/user-attachments/assets/619851d8-9d83-4462-b38c-3f21baf6cedd)

### Network - Después de micro-optimizaciones (api desplegada en nube)(rutina crear album)

![image](https://github.com/user-attachments/assets/add6e795-e1b1-4fa9-8b8c-b9dacfd13fc1)

### Network - antes de micro-optimizaciones (api desplegada en nube)(resto de la app)

![image](https://github.com/user-attachments/assets/ae4c7ca7-0865-4279-9d76-87ae297dedd2)

### Network - Después de micro-optimizaciones (api desplegada en nube)(resto de la app)

![image](https://github.com/user-attachments/assets/f6a0ea8e-0b14-4382-b5c8-ee642cb7042b)


# Xiaomi 23090RA98G

### Track Memory Consumption - Antes de micro-optimizaciones

![image](https://github.com/user-attachments/assets/cc65aac6-2bc6-4893-8927-8cbb94e38412)

### Track Memory Consumption - Después de micro-optimizaciones(rutina crear Album)

![image](https://github.com/user-attachments/assets/1ee07e95-eeae-4f24-91a6-9bc7cabf1cff)


### Track Memory Consumption - Después de micro-optimizaciones( resto de la app)

![image](https://github.com/user-attachments/assets/dd9a541d-22b5-481c-9c09-429d9ccff66f)


### Find CPU Hotspots - Antes de micro-optimizaciones(rutina crear album)

![image](https://github.com/user-attachments/assets/d3411450-f74d-4248-acde-359d2590197a)

### Find CPU Hotspots - Después de micro-optimizaciones(rutina crear album)

![image](https://github.com/user-attachments/assets/7c73e593-9395-4886-99c5-b2dc95d79dca)

### Find CPU Hotspots - Antes de micro-optimizaciones(resto de la app)

![image](https://github.com/user-attachments/assets/5cd8655c-6ca4-43b9-95e4-84de4f64544f)

### Find CPU Hotspots - Después de micro-optimizaciones(resto de la app)

![image](https://github.com/user-attachments/assets/8bb7e946-0ee5-46bb-91f1-1ea360030007)

### Network - antes de micro-optimizaciones (api desplegada en nube)(rutina crear album)

![image](https://github.com/user-attachments/assets/03c9341b-07c8-4bde-9076-6b0de1cbf074)

### Network - Después de micro-optimizaciones (api desplegada en nube)(rutina crear album)

![image](https://github.com/user-attachments/assets/611e5d41-b4c9-43a2-bb89-dbeb24e323d9)

### Network - antes de micro-optimizaciones (api desplegada en nube)(resto de la app)

![image](https://github.com/user-attachments/assets/de923238-49ca-4afd-81bf-2a3a3d8e826a)

### Network - Después de micro-optimizaciones (api desplegada en nube)(resto de la app)

![image](https://github.com/user-attachments/assets/5fca7e7f-5dbf-44cc-a89b-8e176d2f1f96)
