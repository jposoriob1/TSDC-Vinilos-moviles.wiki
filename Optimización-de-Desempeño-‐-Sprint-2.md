# Optimización de Desempeño - Sprint 2

Este documento resume las acciones realizadas por el equipo para mejorar el desempeño de la aplicación móvil "Vinilos", enfocándose en evitar ANRs, reducir el consumo de memoria y aplicar caché inteligente para minimizar llamadas a red innecesarias.

---

## 1. Corrutinas para evitar ANRs

- Se modificaron todos los `ViewModel` para usar `viewModelScope.launch`.
- Se empleó `withContext(Dispatchers.IO)` para ejecutar operaciones pesadas fuera del hilo principal.
- Las funciones asincrónicas fueron manejadas con bloques `try/catch` para control de errores.

### Archivos modificados:
- `AlbumsViewModel.kt`
- `AlbumDetailViewModel.kt`
- `ArtistasViewModel.kt`
- `ArtistaDetailViewModel.kt`
- `CollectorsViewModel.kt`

---

## 2. Refactor de Repositorios y Servicios

- La implentacion de todas las funciones de acceso a datos (`Service` y `Repository`) a funciones `suspend` ya se tenia implementado.

---

## 3. Implementación de Caché en Memoria

- Se creó la clase `CacheManager.kt` como singleton.
- Se utilizó `SparseArray` y listas en memoria para almacenar recursos ya consultados.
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

## 4. Micro-optimizaciones

| Categoría              | Acción                                                                 | Archivo(s) afectados                        |
|------------------------|------------------------------------------------------------------------|---------------------------------------------|
| Corrutinas             | Migración de llamadas a red fuera del hilo principal usando `Dispatchers.IO` | Todos los `ViewModel`                       |
| Asincronía             | Repositorios y servicios refactorizados con funciones `suspend`        | Repositorios y servicios( implementado en sprint 1   |
| Estructuras optimizadas | Uso de `SparseArray` para reducir uso de memoria                      | `CacheManager.kt`                           |
| Evitar recomputación   | Implementación de caché de listas y objetos por ID                     | Repositorios principales                    |
| Eliminación de redundancias | Se evitó llamar a servicios de red si el recurso ya estaba en caché | Repositorios principales                    |

---

## Documento evidencias cambios 

[Documento](https://docs.google.com/document/d/1QUBi3i2FirraHziaFwWj1RnP-s1G9C9__TwRf5zyMMU/edit?usp=sharing)

