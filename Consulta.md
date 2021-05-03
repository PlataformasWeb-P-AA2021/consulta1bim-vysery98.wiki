### Base de Datos NoSQL

* Son bases de datos no relacionales que se distinguen por ser fáciles de desarrollar, su funcionalidad, alto rendimiento y un modelo de datos flexibles para aplicaciones modernas.

* Emplean una variedad de modelos de datos para acceder y administrar grandes volúmenes de datos.

<p align="center">
  <img width="400" height="200" src="https://www.pngkey.com/png/full/231-2317101_neo-icon-neo4j-logo.png">
</p>

Neo4j es una base de datos NoSQL orientada a grafos cuyo _lenguaje de consulta y manipulación_ es _**Cypher**_, además al ser orientada a grafos está compuesta por Nodos (entidades) y Relaciones (conexiones). Provee servicios de seguridad, monitorización y facilita el backup. Emplea dos **arquitecturas** para el despliegue de una base de datos como son:

| High Available Cluster | Casual Cluster |
| -- | -- |
| Compuesta por una instancia principal y cero o varias instancias secundarias que se comunican constantemente para coordinarse u obtener actualizaciones. Las acciones de escritura normalmente se hacen directamente sobre la instancia principal que conlleva a la propagación de estas acciones sobre ciertas instancias secundarias; en caso que la escritura se de sobre una secundaria (debe estar actualizada), ésta se propaga a la instancia principal, pero la escritura no será exitosa hasta que se escriba directamente sobre la instancia principal. En caso de que la principal deje de ser operativa las otra instancias votan de entre las secundarias por la nueva instancia principal. | A diferencia de las instancias empleadas en High Available Cluster aquí sus componentes son Core Servers que salvaguardan los datos y Read replicas que sirven para escalar la carga de trabajo de las operaciones de lectura. Es decir, dentro de los Core Servers se pueden realizar acciones de lectura y escritura mientras que en Read replicas son solo de lectura. |

El uso de Neo4j trae consigo ciertas desventajas como desventajas. Entre las ventajas estan: 

* Fácil comprensión del modelo
* Emplea algoritmos basados en grafos facilitando las consultas
* Mapeo simple del grafo
* Altamente disponible
* Tolerante a partición

Por otro lado entre sus desventajas están:

* Modelo de datos y lenguaje no estandarizados
* Escasez de herramientas
* Replicación de grafos completos mas no de subgrafos

<p align="center">
  <img width="400" height="200" src="https://www.mssqltips.com/tipimages2/5007_Graph.jpg">
</p>

Permite distintas operaciones como:

* Crear: Nodos, relaciones, propiedades a un nodo, etiquetas a un nodo
* Eliminar: Nodos, Propiedades a un nodo, Etiquetas de un nodo
* Definir: constraints (restricciones), índices
* Consultas

### Tipos de datos

| Básicos | De estructura |
| -- | -- |
| Boolean: V o F | Node: Almacena un nodo del grafo con sus propiedades|
| Integer: Enteros - 64bits | Relationship: Almacena una relación del grafo con sus propiedades |
| Float: Flotante - 64 bits | Path: Almacena una ruta en el grafo |
| String: Cadena |
| List: Lista de elementos ordenados |
| Map: Mapas de pares clave/valor |

