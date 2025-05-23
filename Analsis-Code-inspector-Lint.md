## Analsis Code inspector Lint


Se ejecutó un análisis de código utilizando la herramienta **Lint** de Android Studio (`Code > Inspect Code`) sobre todo el proyecto, con los siguientes resultados globales:

![image](https://github.com/user-attachments/assets/845c8a8f-265d-4266-8c39-2bb306846cfd)
- **83 advertencias** (warnings)
- **56 advertencias leves** (weak warnings)
- **0 errores críticos**
- **0 advertencias directamente relacionadas con accesibilidad no resueltas**

Las categorías revisadas fueron:

- `Android Lint: Usability` (7 advertencias)
- `Android Lint: Correctness` (9 advertencias)
- `Android Lint: Performance` y `Productivity` (para garantizar buenas prácticas)
![image](https://github.com/user-attachments/assets/ca6fa386-a80c-47be-8f66-4909d8b43c37)



🧾 Análisis
Se eliminaron advertencias directamente asociadas a prácticas de accesibilidad, como posibles problemas de tamaño de toque, etiquetas o visibilidad de contenido.

La categoría Correctness, que suele reportar contentDescription faltantes, ya no aparece, lo que sugiere que todo fue corregido o silenciado de forma válida.

Usability bajó de 7 a 4 advertencias, indicando mejora en aspectos relacionados con interacción y experiencia de usuario.
## 📉 Comparación de resultados de Lint antes y después de aplicar correcciones

| Categoría                  | Antes  | Después | Cambio            |
|---------------------------|--------|---------|-------------------|
| Lint total warnings       | 83     | 46      | ✅ -37 advertencias |
| Lint weak warnings        | 56     | 51      | ✅ -5 debilidades  |
| Usability warnings        | 7      | 4       | ✅ -3 accesibilidad UX |
| Productivity warnings     | 9      | 3       | ✅ -6 prácticas innecesarias |
| Correctness (accessibility) | 9      | 0       | ✅ Eliminadas     |
