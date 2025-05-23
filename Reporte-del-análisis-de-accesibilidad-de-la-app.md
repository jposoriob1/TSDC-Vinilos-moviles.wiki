# 📝 Informe de Accesibilidad – TSDC - Vinyls

Este informe documenta las mejoras aplicadas a la aplicación **TSDC - Vinyls** para cumplir con los lineamientos de accesibilidad establecidos por Android..

---

## ✅ Objetivo

Garantizar que la app sea accesible para usuarios en diversos contextos, incluyendo personas con discapacidades visuales, cognitivas o motrices, así como usuarios en entornos con limitaciones técnicas.

---

## 🔍 Hallazgos Identificados

A continuación, encontrarás una lista de oportunidades para mejorar la accesibilidad de TSDC - Vinyls. Cada elemento corresponde a un área descrita en la captura de pantalla adjunta.


### 1. Vista de Álbumes (`AlbumesScreen.kt`)

![image](https://github.com/user-attachments/assets/8aa1b1bd-bda1-4620-8cff-7b9b82331a9e)


- **Texto no expuesto**: Las imágenes de carátulas (miniaturas) contenían texto embebido como “Rubén”, “KNANDO” o “AMERDC” que no era legible para lectores de pantalla.
- **Contenido no disponible en formato accesible**: La información del artista no se encontraba visible ni en el `contentDescription`.

### 2. Formulario de Creación de Álbum (`CreateAlbumScreen.kt`)

![image](https://github.com/user-attachments/assets/2937f1c0-7ffc-4249-ba35-7f9c60d3826f)


- **Contraste insuficiente**: El texto preseleccionado de los campos `Género` y `Sello discográfico` tenía un contraste de 2.73:1 respecto al fondo púrpura, por debajo del mínimo recomendado.
- **Inconsistencia visual**: Los campos del formulario usaban distintos tonos de gris, dificultando su lectura y generando una experiencia poco uniforme.

---

## 🛠️ Mejoras Implementadas

### 🖼️ En `AlbumesScreen.kt`

- Se agregó un campo `Text("Artista: ...")` visible al usuario, justo al lado de la miniatura, con el nombre del artista (cuando está disponible) o con un mensaje predeterminado.
- Se configuró el `contentDescription` de la imagen de carátula para reflejar el contenido del álbum:  
  Ejemplo: `"Portada del álbum Poeta del pueblo de Rubén Blades"`.
- Se justificó que las imágenes que contienen texto decorativo o ilegible no requieren descripción adicional, ya que la información se encuentra expuesta en texto.

### 📝 En `CreateAlbumScreen.kt`

- Se centralizó la configuración de accesibilidad con la función `accesibleTextFieldColors()`, que establece:
  - Texto negro (`#000000`) para todos los estados (`focused`, `unfocused`).
  - Fondo transparente (`Color.Transparent`) para evitar zonas grises con bajo contraste.
- Todos los campos del formulario (`OutlinedTextField`) fueron actualizados para utilizar esta configuración accesible, incluyendo los desplegables (`ExposedDropdownMenuBox`).

---

## 🧪 Validación

- Las pruebas con la app **Prueba de Accesibilidad** ya no reportan advertencias en ninguna de las dos vistas.
- La navegación por voz con **TalkBack** permite recorrer correctamente todos los elementos, describiendo su propósito y contenido.
- Los flujos completos se pueden completar con una sola mano o sin visión.

---

## ✅ Conclusión

Gracias a las mejoras aplicadas, la app TSDC - Vinyls:

- Cumple con los estándares mínimos de accesibilidad en Android.
- Asegura contraste adecuado, navegación por lector de pantalla y consistencia visual.
- Proporciona una experiencia más incluyente para todas las personas usuarias, sin sacrificar la estética visual ni la funcionalidad.

Estas acciones refuerzan el compromiso del equipo con la creación de software accesible y de calidad.
