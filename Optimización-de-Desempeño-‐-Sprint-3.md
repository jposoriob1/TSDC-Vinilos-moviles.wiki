# Optimización de Desempeño - Sprint 3

Este documento resume las acciones realizadas por el equipo para mejorar el desempeño de la aplicación móvil **Vinilos**, enfocándose en evitar ANRs, reducir el consumo de memoria, aplicar caché inteligente para minimizar llamadas a red innecesarias, e implementar persistencia local con Room.

---

## 1. Corrutinas para evitar ANRs

- Todos los `ViewModel` fueron ajustados para usar `viewModelScope.launch`.
- Las operaciones pesadas (llamadas a red, acceso a base de datos) se ejecutan en `Dispatchers.IO` mediante `withContext`.
- Se emplearon bloques `try/catch` para el manejo seguro de errores asincrónicos.

### Archivos modificados:
- `AlbumsViewModel.kt`
- `AlbumDetailViewModel.kt`
- `ArtistasViewModel.kt`
- `ArtistaDetailViewModel.kt`
- `CollectorsViewModel.kt`

---

## 2. Refactor de Repositorios y Servicios

- Todos los `Repository` y `Service` usan funciones `suspend` para ser compatibles con corrutinas.
- Se mantuvo la estructura MVVM, con responsabilidades bien separadas.
- Se reorganizaron los repositorios para delegar la lógica de carga en 3 capas:
  - Caché en memoria
  - Room (SQLite)
  - API REST

---

## 3. Implementación de Caché en Memoria

- Se creó la clase `CacheManager.kt` como singleton.
- Se utilizó `SparseArray` y estructuras listas en memoria para almacenar recursos ya consultados.
- Se evitó el acceso redundante a red para:
  - Álbumes
  - Artistas (músicos y bandas)
  - Coleccionistas

### Archivos modificados:
- `CacheManager.kt` (nuevo)
- `AlbumsRepository.kt`
- `ArtistasRepository.kt`
- `CollectorsRepository.kt`

---

## 4. Persistencia local con Room + SQLite

- Se implementó Room para `Album`, `Musico`, `Banda` y `Collector`.
- Cada entidad cuenta con su `Dao`, y los datos son consultados localmente si ya están disponibles.
- Se asegura experiencia offline y se minimiza el consumo de red.
- Los datos complejos (listas anidadas) fueron ignorados en persistencia local para optimizar espacio.

### Archivos nuevos o modificados:
- `MusicosDao.kt`, `BandasDao.kt`, `CollectorsDao.kt`, `AlbumsDao.kt`
- `Musico.kt`, `Banda.kt`, `Collector.kt`, `Album.kt`
- `VinylRoomDatabase.kt`
- Ajustes a Activities (`ArtistasActivity`, `ArtistaDetailActivity`, `ColeccionistasActivity`, `CollectorDetailActivity`) para pasar DAOs al `Repository`.

---

## 5. Micro-optimizaciones

| Categoría               | Acción                                                                    | Archivos afectados                          |
|-------------------------|----------------------------------------------------------------------------|---------------------------------------------|
| Corrutinas              | Migración de llamadas fuera del hilo principal                            | Todos los `ViewModel`                       |
| Asincronía              | Servicios y Repositorios usan funciones `suspend`                         | Todos los repositorios y servicios          |
| Estructuras optimizadas | Uso de `SparseArray` para menor uso de memoria en cache                   | `CacheManager.kt`                           |
| Evitar recomputación    | Cache de listas y objetos por ID para no repetir conversiones ni requests | Repositorios principales                    |
| Persistencia local      | Room como fallback de datos en caso de falta de red                       | Todos los DAOs y entidades                  |
| Inyección manual        | Uso explícito de DAOs en `Activity` para evitar inyección automática      | Activities de artistas y coleccionistas     |

---

## 6. Accesibilidad

- Se mejoraron los contrastes en formularios y componentes UI.
- Se eliminó el fondo gris en cajas de texto para mejorar visibilidad.
- Se usaron `contentDescription` en imágenes (detalle de artista/álbum).
- Se aseguraron etiquetas accesibles y consistentes en todos los botones y campos interactivos.

---

## 📎 Documento con evidencias visuales

[Documento](https://docs.google.com/document/d/1QUBi3i2FirraHziaFwWj1RnP-s1G9C9__TwRf5zyMMU/edit?usp=sharing)

---

## ✅ Beneficios obtenidos

- Reducción significativa del consumo de red y memoria.
- Fluidez en la experiencia de usuario al eliminar bloqueos (ANRs).
- Preparación para funcionamiento offline.
- Arquitectura limpia, modular y escalable.
