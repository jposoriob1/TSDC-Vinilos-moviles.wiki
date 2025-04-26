# Inception

## Retrospectiva

link miro: [MIRO](https://miro.com/app/board/uXjVIFY0T7I=/?share_link_id=761202396513)

link documento: [DOCUMENTO](https://docs.google.com/presentation/d/1aYWaUFVxUAN-nGJT79eyu7he8rZzGida34AVPROwBz8/edit#slide=id.p)


-----------------------------------------
### Descripción del Backlog de Producto 🗂️ 

El backlog de producto de la aplicación TSDC Vinyls está compuesto por un conjunto de historias de usuario que representan las funcionalidades necesarias para cumplir con los objetivos de la app, estas historias de usuario se encuentran detalladas en los ****link de la tabla inferior.**** Este backlog se construye y organiza de manera incremental, permitiendo priorizar aquellas funcionalidades que aportan mayor valor al usuario final.

En cuanto al diseño UI de la aplicación contamos con un _**wireframe**_ inicial para una primera aproximación del producto a entregar en el siguiebte link: [_**WIREFRAME**_](https://www.figma.com/proto/Q4VvTXIiKZ1Piq3TwHOGq1/TSDC?page-id=0%3A1&node-id=7-3073&p=f&viewport=422%2C101%2C0.47&t=vCNQBK6PGwKBiDia-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=7%3A3073&show-proto-sidebar=1)

Durante el **_Sprint 1_**, el enfoque principal está en implementar las funcionalidades básicas de exploración de contenido, permitiendo a los usuarios visualizar el catálogo de álbumes y acceder a los detalles de cada uno. También se incluye la pantalla principal como punto de entrada a las diferentes secciones de la aplicación.

### Historias de usuario incluidas en el Sprint 1 🧩: 

HU01: Consultar catálogo de álbumes.

HU02: Consultar la información detallada de un álbum.

Pantalla principal: Acceso a las secciones de álbumes, artistas y coleccionistas.

Estas historias se desarrollarán utilizando la arquitectura MVVM (Model-View-ViewModel), con separación clara entre lógica de negocio, presentación y datos. Además, se incluyen tareas específicas para pruebas automatizadas utilizando Espresso, con el fin de garantizar la calidad de la experiencia de usuario.

Cada historia está desglosada en tareas de desarrollo y pruebas, estimadas en puntos de historia con base en su complejidad y esfuerzo. Esta planificación permite mantener un seguimiento claro del avance del equipo y facilita la adaptación continua del producto.

Como parte del trabajo tambien podemos encotrar el backlog y las tareas asocidas a este en el proyecto con el siguiente link:
[_**BACKLOG**_](https://github.com/users/jposoriob1/projects/3/views/8)

Dado que aun no tenemos claro la dinamica del equipo solo se asignaron las tareas para el primer sprint para ver el comportamiento del equipo.





| Id   | Nombre                                         | Resumen                 | Puntos de historia de usuario |
|------|------------------------------------------------|-------------------------|-------------|
| [HU01](HU01) | Consultar catálogo de álbumes| Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan |  5
| [HU02](HU02) | Consultar la información detallada de un álbum| Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él | 5
| [HU03](HU03) | Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesan | 8
| [HU04](HU04) | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él | 5
| [HU05](HU05) | Consultar listado de coleccionistas| Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese | 5
| [HU06](HU06) | Consultar la información detallada de coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales | 5
| [HU07](HU07) | Crear un álbum| Como coleccionista quiero agregar un álbum al listado| 8
| [HU08](HU08) | Asociar tracks con un álbum| Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo| 8
