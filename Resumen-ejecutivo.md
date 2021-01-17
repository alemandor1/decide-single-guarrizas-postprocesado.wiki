Nuestra labor consiste en ofrecer nuevas funcionalidades al postprocesado de una votación. El procedimiento de postprocesado consiste en evaluar los resultados de una votación y asignarle una puntuación a los resultados finales, según el tipo de postprocesado que se haya elegido. Nos hemos dividido el proyecto en seis propuestas de cambio principales, una por cada miembro del grupo, para que el trabajo fuera equitativo. Cada propuesta consiste en un tipo de postprocesado, que hará que, se traten de diferente forma las puntuaciones asociadas a las votaciones, pudiendo dar lugar a distintas puntuaciones según el método que se elija. Las nuevas implementaciones consisten en lo siguiente:

* **Método Huntington-Hill**: Primero, dividir los votos totales entre el número de escaños para sacar un cociente límite. Aquellos partidos que sobrepasen sus votos de ese cociente límite podrán optar a escaños. En caso contrario, no podrán optar a ningún escaño en la votación. Se recorre cada uno de los partidos que sí han sobrepasado el límite, sacando los escaños con la división de sus votos entre el cociente límite (cuota). En caso de que no sea un número entero la cuota, se hará función suelo sobre ella y eso será la cuota inferior (lQ). La cuota superior será lQ+1 y la media geométrica será raíz de (lQ*(lQ+1)). Si la cuota es mayor que la media geométrica, los escaños será la cuota superior (lQ+1) y si es menor o igual, los escaños será la cuota inferior (lQ). Si siguen quedando escaños por asignar habiendo recorrido todos los partidos, se hará un recálculo del límite con el método Rounding Rule de Huntington-Hill y se hará el mismo procedimiento hasta que no quede ningún escaño por asignar. 

* **Ley d’Hont**: este método consiste en dividir los resultados obtenidos en cada una de las opciones y el número de escaños asignados a esa opción más uno. Para cada escaño a asignar, se calcula el cociente de cada opción, asignando así el escaño a la de mayor cociente. Este sistema es el utilizado en las elecciones políticas en España para contar los escaños de cada partido. 

* **Método Sainte-Laguë**: este método está dirigido a las votaciones dedicadas a repartir escaños. Consiste en que la distribución de los escaños se repartan entre las opciones más votadas, pero que una vez que una de las opciones consiga un escaño su número de votos se divide por un número impar. Es decir, se comienza dividiendo por 3 el primer partido que consiga un escaño, y así sucesivamente entre números impares cada vez que se le asigne un escaño. Este sistema es el utilizado en las elecciones políticas para contar los escaños de cada partido. 

* **Múltiples preguntas**: nos hemos propuesto a su vez, ofrecer un sistema de recuento a más de una pregunta distinta por votación. En un principio, el trabajo solo soportaba una votación para una pregunta de la que se realizaba el postprocesado tras el recuento. Con este método, será posible realizar votaciones con más de una pregunta y posteriormente postprocesar los resultados y ordenarlos de mayor a menor.

* **Método Preguntas con peso**: en este método las opciones de las preguntas de la votación están relacionadas a un peso directamente, los cuales a la hora de procesarlos se tendrán en cuenta para obtener el resultado final. Para llevar a cabo el postprocesado, por cada opción se multiplicará el valor del peso asociado por el número de votos obtenidos, posteriormente se ordenarán los resultados de mayor a menor.

* **Método Danish**: Consiste en dividir el total de votos válidos que hayan obtenido cada una de las opciones para la serie 1, 4, 7, 10, 13, 16, etc.. según el número de escaños a elegirse, para luego ordenar los cocientes de mayor a menor, adjudicándose en ese orden los cargos de representación que haya que elegir.

* **Método Imperiali**: Método de postprocesado de una votación que se utilizó en Italia, entre los años 1956 y 1991. Este método consiste en aplicar una fórmula con el fin de representar el número de votos requeridos para obtener un escaño. Si se elige un número “n” de escaños y se recogen “m” votos válidos, se establece un cociente ‘q’ que servirá para repartir los votos. Este cociente se calcula de la siguiente manera: “q = m / (n+2)”, aproximando el resultado al entero más próximo. Por lo que de esta manera se hará un reparto de escaños en cuanto a la cantidad de votos recibidos por cada candidato, siendo el número de escaños el cociente de dividir el número de votos entre ‘q’. Además, si al hacer el reparto de escaños todavía queda alguno que no se le haya asignado a ningún partido, este se asignará por el método del resto mayor; en este método se le asigna el escaño al partido que más votos residuo tenga, siendo votos residuo el resto de dividir el número de votos entre ‘q’.


## Indicadores del proyecto


| Miembro del equipo| Horas | Commits | LoC | Tests | Indidencias | Incremento |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |------------- |
| Calvo Durán, Fernando | 48:27  | [16](https://github.com/alemandor1/decide-single-guarrizas-postprocesado/commits?author=fercaldur)  | 519  | ZZ  | 25 | Desarrollo de la funcionalidad del método Huntington-Hill, testing y despliegue. |
| Cubero Cruz, Pablo | 48:37  | [22](https://github.com/alemandor1/decide-single-guarrizas-postprocesado/commits?author=pabcubcru)  | 611  | ZZ  | 31 | Desarrollo de la funcionalidad Ley d’Hont, testing y despliegue. |
| García Cerrejón, Pablo | 44:24  | [15](https://github.com/alemandor1/decide-single-guarrizas-postprocesado/commits?author=pabgarcer)  | 447  | 6 | 24 | Desarrollo de la funcionalidad Ley Sainte-Laguë, testing y despliegue. |
| Manzano Dorado, Alejandro | 46:42  | [23](https://github.com/alemandor1/decide-single-guarrizas-postprocesado/commits?author=alemandor1)  | 401 | ZZ  | 31 | Desarrollo de la funcionalidad múltiples preguntas y método preguntas con peso, testing y despliegue. |
| Márquez Redondo, Concepción | 47:24  | [17](https://github.com/alemandor1/decide-single-guarrizas-postprocesado/commits?author=conmarred)  | 694  | ZZ  | 29 | Desarrollo de la funcionalidad del método Danish, testing y despliegue. |
| Rodríguez Santiago, Javier | 47:53  | [13](https://github.com/alemandor1/decide-single-guarrizas-postprocesado/commits?author=javrodsan5)  | 411  | ZZ  | 22 | Desarrollo de la funcionalidad método Imperiali, testing y despliegue. |


La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:
* **Commits**: commits hechos por cada miembro del equipo.
* **LoC (líneas de código)**: las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros.
* **Test**: test nuevos realizados por cada miembro del equipo.
* **Incidencias**: incidencias gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo.
* **Incremento**: incremento funcional del que se ha hecho cargo cada miembro del equipo de proyecto.
