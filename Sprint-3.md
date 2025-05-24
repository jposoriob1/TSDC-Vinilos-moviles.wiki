Link al Milestone del [Sprint 3](https://github.com/jposoriob1/TSDC-Vinilos-moviles/milestone/3)

Historias de usuario a trabajar dentro de las Historias de Usuario se puede ver UX/UI:

| Historia de Usuario | Fecha de Inicio | Fecha Fin |
|--|--|--|
|[HU06](HU06)|12/MAY/2025|24/MAY/2025|
|[HU07](HU07)|12/MAY/2025|24/MAY/2025|
|[HU08](HU08)|12/MAY/2025|24/MAY/2025|


## 1. Retrospectiva de la sprint 2

[Retorspectiva sprint 2](https://docs.google.com/presentation/d/1MPSmbVw-LT5gxMm2z7VoqT9erzLgMdzplTNkUJgJWuE/edit?slide=id.p#slide=id.p)

## 2. Burndown Chart Sprint 1

![image](https://github.com/user-attachments/assets/8e25dd4f-bf7a-4083-8851-fb8d867d34b1)

Explicación:  
La velocidad de trabajo se mantuvo estable con respecto al sprint anterior, con un pico de avance en los días 10-11 de mayo, ya que hasta que no tuvimos listas la pruebas y las micro-optimizaciones no le dimos "Done" a nuestras tareas este gráfico nos muestra cuando fueron cerradas las tareas por lo que en los días previos al 9 de mayo que ya habia comenzado el print, las tareas ya estaban creadas y en desarrollo. 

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

[Link a documento](https://docs.google.com/document/d/1pdzYfKIY8FTyekyrXiG10zhioKeQXLMJKtptgce54d8/edit?tab=t.0) En construcción. 


---

## 5. Optimización de Desempeño

✅ [Ver archivo](https://github.com/jposoriob1/TSDC-Vinilos-moviles/wiki/Optimizaci%C3%B3n-de-Desempe%C3%B1o-%E2%80%90-Sprint-3)

- Corrutinas para evitar ANRs
- `suspend` en repositorios y servicios
- Uso de `SparseArray` para cachear listas y objetos por ID
- Reducción de llamadas a red innecesarias
- Persistencia local Room como fallback de datos en caso de falta de red
- Inyección manual uso explícito de DAOs en Activity para evitar inyección automática



---

## 6. Perfilamiento en dispositivos reales

- 📱 Dispositivos utilizados:
   
   -Huawei LYA L09

   -Motorola moto g84 5G

   -Xiaomi 23090RA98G


- 📊 Herramientas: Android Profiler

- 🧠 Resultados: [Anáisis Perfilamiento](https://github.com/jposoriob1/TSDC-Vinilos-moviles/wiki/Analisis-perfilamiento-de-la-app-%E2%80%90-sprint-3)





---

## 7. Analsis Code inspector Lint

[Documento Analsis Code inspector Lint ](https://github.com/jposoriob1/TSDC-Vinilos-moviles/wiki/Analsis-Code-inspector-Lint)

## 8. Reporte del análisis de accesibilidad de la app 

[Reporte accesibilidad](https://github.com/jposoriob1/TSDC-Vinilos-moviles/wiki/Reporte-del-an%C3%A1lisis-de-accesibilidad-de-la-app)

## 9. Estado de las historias de usuario

- HU01: ✅ Finalizada
- HU02: ✅ Finalizada
- HU03: ✅ Finalizada
- HU04: ✅ Finalizada
- HU05: ✅ Finalizada
- HU06: EN DESARROLLO
- HU07: EN DESARROLLO
- HU08: EN DESARROLLO

---

## 10. Bitácora y evidencia de reuniones

[Reuniones](https://github.com/jposoriob1/TSDC-Vinilos-moviles/wiki/Reuniones)

---

