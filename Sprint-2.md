Link al Milestone del [Sprint 2](https://github.com/jposoriob1/TSDC-Vinilos-moviles/milestone/2)

Historias de usuario a trabajar dentro de las Historias de Usuario se puede ver UX/UI:

| Historia de Usuario | Fecha de Inicio | Fecha Fin |
|--|--|--|
|[HU03](HU03)|28/APR/2025|10/MAY/2025|
|[HU04](HU04)|28/APR/2025|10/MAY/2025|
|[HU05](HU05)|28/APR/2025|10/MAY/2025|



## 1. Retrospectiva de la sprint 1

[Retorspectiva sprint 1](https://docs.google.com/presentation/d/11kxX3WeYxBnCkaxOK8rkkWeUahQo600be7PLSNqvSiA/edit#slide=id.g2d99481372d_0_66)

## 2. Burndown Chart

![image](https://github.com/user-attachments/assets/d810e82c-65e0-4d16-83a0-5fc61d97c8e7)

Explicación:  
La velocidad de trabajo se mantuvo estable, con un pico de avance en los días 22-27 de abril, este gráfico nos muestra cuando fueron cerradas las tareas por lo que en los días previos al 22 de abril que ya habia comenzado el print, las tareas ya estaban creadas y en desarrollo. 

---

## 3. Diseño Arquitectónico

- Se mantiene la arquitectura **MVVM + Repository + Service Adapter**

### Diagrama de arquitectura

![image](https://github.com/user-attachments/assets/03ceb643-d1d3-4b65-b38d-5a5f543be18a)

### Diagrama de contexto

![image](https://github.com/user-attachments/assets/715ab792-783b-42dd-94fa-2ccd49694970)

### Modelo de datos

![image](https://github.com/user-attachments/assets/a893592e-8064-43f4-b178-6838b86a5b46)

### GUI

[link a mockup](https://www.figma.com/proto/Q4VvTXIiKZ1Piq3TwHOGq1/TSDC?page-id=0%3A1&node-id=7-3073&p=f&viewport=422%2C101%2C0.47&t=vCNQBK6PGwKBiDia-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=7%3A3073&show-proto-sidebar=1)

![image](https://github.com/user-attachments/assets/1144a6ea-6647-4e1f-bb86-aa96734005e3)


---

## 4. Estrategia de Pruebas

- Tipos de pruebas realizadas:
  - 🧪 Pruebas de UI con Espresso
  - 🧪 Pruebas E2E con Kraken *(si aplica)*
  - 🧪 Pruebas exploratorias en dispositivos físicos

- Criterios de aceptación cubiertos para HU01–HU05
- Cobertura de pruebas: [XX]%
- Herramientas: Android Studio, JUnit, Espresso

Ubicación de artefactos: `docs/pruebas/`

---

## 5. Optimización de Desempeño

✅ [Ver archivo](https://github.com/jposoriob1/TSDC-Vinilos-moviles/wiki/Optimizaci%C3%B3n-de-Desempe%C3%B1o-%E2%80%90-Sprint-2)

- Corrutinas para evitar ANRs
- `suspend` en repositorios y servicios
- Uso de `SparseArray` para cachear listas y objetos por ID
- Reducción de llamadas a red innecesarias

---

## 6. Perfilamiento en dispositivos reales

- 📱 Dispositivos utilizados:
   
   -Huawei LYA L09

   -Motorola moto g84 5G

   -Xiaomi 23090RA98G


- 📊 Herramientas: Android Profiler

- 🧠 Resultados: [Anáisis Perfilamiento](https://github.com/jposoriob1/TSDC-Vinilos-moviles/wiki/Analisis-perfilamiento-de-la-app)




---

## 7. Analsis Code inspector Lint

![image](https://github.com/user-attachments/assets/95d6af1c-887e-449c-8256-a60cb6116518)

Se hace análisis y encontramos un error, se corrige
![image](https://github.com/user-attachments/assets/7cbfbe54-a9c4-4e9c-a491-080fd5b07dca)


---

---

## 8. Estado de las historias de usuario

- HU01: ✅ Finalizada
- HU02: ✅ Finalizada
- HU03: ✅ Finalizada
- HU04: ✅ Finalizada
- HU05: ✅ Finalizada

---

## 8. Bitácora y evidencia de reuniones

[Reuniones](https://github.com/jposoriob1/TSDC-Vinilos-moviles/wiki/Reuniones)

---

