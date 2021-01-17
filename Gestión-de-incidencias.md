En nuestro subsistema de posprocesado, habrá una gestión de incidencias que se realizará en la herramienta GitHub, haciendo uso además, de la extensión ZenHub. Esta gestión de incidencias se puede dividir en: **incidencias internas**, relativas a nuestro propio trabajo e **incidencias externas**, relativas a la integración con otros grupos de desarrollo. Explicaremos las diferencias entre ellas y la metodología que llevamos a cabo para identificar las incidencias ocurridas.

### Incidencias internas

En nuestro propio grupo, las incidencias pueden ser creadas por cualquier miembro del equipo que lo vea oportuno. En cada inicio de sprint, habrá incidencias creadas por defecto que se habrán decidido en la reunión de planificación del sprint. Sin embargo, a medida que se avanza en la iteración, existe la posibilidad de agregar nuevas incidencias que puedan surgir en la realización del proyecto. 

En las incidencias tendrá que figurar obligatoriamente las siguientes características:

* **Milestone**: sprint en el que debe resolverse/realizarse la incidencia. 
  * M1: Sistema funcional con incremento. 
  * M2: Seguimiento.
  * M3: Entrega y defensas de proyectos. 
  * M4: Mejoras.
* **Label**: etiqueta en la que se podrá diferenciar qué tipo de incidencia es.
* **Assignees**: miembros del equipo a los que se les han asignado o han solicitado realizar esa incidencia.
* **Estimate**: estimación de esfuerzo de la resolución de la incidencia teniendo en cuenta su complejidad.

Cada incidencia tendrá obligatoriamente estas etiquetas (label), que podemos dividir en dos categorías: 

* **Tipo de incidencia:** 
  * config: hace referencia a un incidencia de configuración del sistema.
  * documentation: se trata de una incidencia de documentación del proyecto.
  * enhancement: se trata de añadir una nueva característica al sistema.
  * bug: incidencia debido a que algo no funciona correctamente o falla directamente del sistema.
  * conflict: incidencia que se crea tras existir problemas con pull-request o merge en GitHub.
  * test: hace referencia a una incidencia relacionada con pruebas de software.

* **Prioridad de incidencia:**
  * high priority: la incidencia es crítica y debe resolverse lo antes posible. 
  * medium priority: la incidencia es importante y se tiene que resolver con rapidez. 
  * low priority: la incidencia no es importante, aunque se tiene que resolver antes de que termine el sprint (milestone) a la que está asignada. 

Una incidencia pasará por diferentes etapas que marcarán su progreso, las cuales se representan en GitHub con un tablero KanBan. Las etapas son las siguientes: 

* **To Do**: la incidencia ha sido creada y todavía no se ha comenzado a trabajar con ella. Antes de pasar a la siguiente etapa, debe haber sido asignada. 
* **In progress**: se comienza a trabajar con la incidencia.
* **Done**: la incidencia ya ha sido realizada/solucionada y se tendrá que revisar.
* **Review/QA***: no es un paso obligatorio en el ciclo de vida de una incidencia. Esta etapa está reservada para las incidencias de documentación.
* **Closed**: la incidencia ha sido revisada y queda cerrada.
  
Para la gestión de incidencias, se debe asignar ciertos roles a los miembros del equipo por cada incidencia que se genere. Los roles serán los siguientes: 

* **Problem-Solver**: se encargará de realizar o resolver la incidencia. Además, tendrán la responsabilidad de cambiar la etapa en la que se encuentra la incidencia excepto la etapa Closed.
* **Checker**: tendrá la responsabilidad de revisar y cerrar la incidencia para pasarla a la etapa Closed, sólo si esta es de tipo documentation. Las restantes de distinto tipo se cierran directamente.

Ambos roles deben estar asignados a al menos un miembro del equipo, pudiéndose asignar incluso a varios miembros en una misma incidencia.

Dependiendo del tipo de incidencia, se seguirán ciertos pasos para su tratamiento: 

* Incidencia de tipo bug o conflict de mucha gravedad y complejidad: se creará una rama hotfix y a partir de ella se trabaja hasta que se solucione la incidencia.
* Resto de incidencias: se trabaja en la rama develop hasta que se solucione la incidencia. 

Una vez se resuelve la incidencia, se realizará un pull-request y se hará merge a la rama correspondiente. Pueden existir dos casos: 

* Existe algún conflicto que no se puede resolver de forma inmediata: se creará una nueva incidencia de tipo conflict y se procederá a intentar resolverla con prioridad alta. 
* No exista ningún problema con el pull-request y merge: se pasará la incidencia al estado Closed del tablero KanBan. 

**Ejemplo de incidencia:**

**Título**: Implementación de cambio “Algoritmo Danish”

**Descripción**: (opcional) Implementar cambio funcional del Algoritmo Danish. Para implementar este cambio es necesario modificar también el subsistema 
Voting además del subsistema Postprocesado.

**Milestone**: M2

**Estimación**: 5

**Etiquetas**: enhancement, high priority

[Ejemplo real de incidencia interna](https://github.com/alemandor1/decide-single-guarrizas-postprocesado/issues/95)

El título será obligatorio mientras que la descripción será opcional. La descripción será obligatoria en caso de que el título de la incidencia no sea lo suficientemente claro o se necesite mayor explicación de la incidencia para poder realizarla.

### Incidencias externas

En nuestro caso, al ser un equipo de tipo single no interactuamos con otros subequipos por lo que no gestionamos incidencias externas. Sin embargo, tendremos una gestión de incidencias externas. Además de los tipos de etiquetas anteriormente mencionados en la gestión de incidencias internas, existirá un nuevo tipo de etiqueta obligatorio. El nuevo tipo de etiqueta es el siguiente: 

* **Subsistema de incidencia**: 
  * auth: la incidencia pertenece al subsistema Autenticación. 
  * booth: la incidencia pertenece al subsistema Cabina.
  * census: la incidencia pertenece al subsistema Censo.
  * mixnet: la incidencia pertenece al subsistema Recuento. 
  * postproc: la incidencia pertenece al subsistema Postprocesado. 
  * store: la incidencia pertenece al subsistema Almacenamiento de votos. 
  * visual: la incidencia pertenece al subsistema Visualización. 
  * voting: la incidencia pertenece al subsistema Votación. 

Esta nueva etiqueta hará mención al subsistema que tiene relación con la incidencia, para informar al equipo de dónde se están realizando cambios.
Debido a que no ha sido necesario la gestión de incidencias externas, estas etiquetas no son de carácter obligatorio, ya que nos hemos encargado únicamente del postprocesado, y sería redundante asignarle la etiqueta postprocesado a todas las incidencias, aunque sí están creadas en el repositorio por si en un futuro se ampliase el proyecto.

En el caso de que nuestro proyecto consistiera en la integración de distintos equipos debería haber comunicación y estar sincronizados para resolver las incidencias de forma uniforme. Para ello lo más adecuado sería adaptarse a una plantilla que sirviera para todos los grupos involucrados y que nos ayudara a todos a entender la incidencia descrita.

Un ejemplo de una posible plantilla sería esta:

**Título**: Nombre de la incidencia y subgrupo al que afecta.

**Descripción**: Describir la incidencia y nombrar a los módulos que afecta.

**Milestone**: Milestone al que pertenece.

**Estimación**: Puntos de historia estimados.

**Etiquetas**: tipo de incidencia, prioridad de la incidencia, subsistema de incidencia.

**Asignados**: Grupo responsable.

**Instrucciones**: Explicar los pasos a seguir para reproducir la incidencia.

**Resultado deseado**: Explicar cuál es el resultado esperado.


El procedimiento a seguir para crear una incidencia externa es el siguiente:
1. Creamos la incidencia desde nuestro repositorio siguiendo el modelo de plantilla descrito anteriormente.
2. Se le notificará la incidencia al grupo o grupos afectados mediante mensajería instantánea.
3. Los grupos afectados solucionarán la incidencia y serán comunicados los grupos que crearon la incidencia para revisarla.
4. En caso de no encontrar una solución, se tratará de resolver con la ayuda de los demás grupos.
5. Tras solucionar la issue, se cierra la incidencia pasándola a Closed. 
6. El grupo encargado de trabajar en la incidencia avisará al grupo que la creó para comunicar la resolución con éxito de la misma.