Descripción del sistema
El subsistema mejorado por nuestro equipo de trabajo es el módulo de postprocesado, que es el último módulo del sistema Decide y de gran importancia ya que la funcionalidad del sistema termina en este. Este sistema mantiene una relación directa con los subsistemas de votación y visualización, ya que, procesa la información obtenida del módulo voting que posteriormente pasará al módulo de visualización. En este módulo, se le asigna una puntuación a las votaciones según el tipo de postprocesado que se elija. Nuestro incremento ha consistido en crear 6 nuevos tipos de postprocesado, uno por cada miembro del equipo.
Este subsistema contiene múltiples componentes, pero hemos enfocado principalmente nuestro desarrollo en dos de ellos, views.py y test.py. En views.py es donde hemos implementado los distintos métodos para procesar las votaciones, y en test.py es donde comprobamos el correcto funcionamiento de los algoritmos implementados, mediante las pruebas unitarias asociadas a cada incremento.
En el framework de Django los views.py llevan a cabo el procesamiento de datos y la lógica de negocio, comunicándose a su vez con los archivos models.py encargados de funcionar como interfaz entre la aplicación y la base de datos.
Cambios en el proyecto:
Implementar la función de múltiples preguntas.
Implementar función preguntas con peso.
Implementar el algoritmo de Sainte-Laguë.
Implementar el algoritmo Ley D’Hont.
Implementar el algoritmo Imperiali.
Implementar el algoritmo Huntington-Hill.
Implementar el algoritmo Danish.
Implementar selección de tipo de votación.
Implementar introducción del número de escaños a repartir en la votación.
En este apartado se explica los métodos implementados por cada uno de los miembros del equipo tanto desde el punto de vista funcional como arquitectónico. Se procederá a detallar de manera técnica y funcional los métodos para postprocesar las votaciones y sus respectivos test para probar el funcionamiento.
 
Método de Preguntas múltiples
El método siguiente define la funcionalidad de postprocesado para votaciones que contengan múltiples preguntas. Principalmente al método le pasamos por parámetros una lista de preguntas.
En primer lugar comenzamos recorriendo cada una de las preguntas de la lista que le pasamos por parámetros, y de cada pregunta recorremos sus opciones, posteriormente por cada opción guardamos en la variable ‘postproc’ los votos que haya obtenido.
Para finalizar, ordenamos los resultados de mayor a menor y devolvemos la solución.
def multiPreguntas(self, questions):
        for question in questions:
            for opt in question:
                opt['postproc'] = opt['votes']
            question.sort(key=lambda x: -x['postproc'])
        return Response(questions)
 
Este método es llamado, cuando el atributo “type”, elegido en la vista del módulo voting, adquiere el valor “MULTIPREGUNTAS” pasándole por parámetro la lista de preguntas.
elif t == 'MULTIPREGUNTAS':
            questions = request.data.get('questions', [])
            return self.multiPreguntas(questions)
 
Test método de Preguntas múltiples
Para probar el correcto funcionamiento del incremento funcional detallado anteriormente se realiza la siguiente prueba unitaria. En primer lugar, definimos el tipo de votación en el atributo “type”, en este caso ‘MULTIPREGUNTAS’ y a continuación creamos cuatro preguntas con sus respectivos campos “option”, “number” y “votes” que serán los votos obtenidos. En segundo lugar, definimos el resultado esperado en el campo “expected_result” de manera ordenada según el procesado. 
Para finalizar, se comprueba que la respuesta sea 200 OK y que el resultado final sea el esperado.
def test_multi_preguntas6(self):
        data = {
            'type': 'MULTIPREGUNTAS',
            'questions': [
                [
                    { 'option': 'ALEJANDRO', 'number': 1, 'votes': 40 },
                    { 'option': 'PABLO', 'number': 2, 'votes': 10 }
                ],
                [
                    { 'option': 'CONCHA', 'number': 1, 'votes': 25 },
                    { 'option': 'CUBERO', 'number': 2, 'votes': 25}
                ],
                [
                    { 'option': 'JAVI', 'number': 1, 'votes': 24 },
                    { 'option': 'FERNANDO', 'number': 2, 'votes': 26 }
                ],
                [
                    { 'option': 'MANUEL', 'number': 1, 'votes': 50 },
                    { 'option': 'IKER', 'number': 2, 'votes': 0 }
                ],
            ]
        }
        expected_result = [
            [
                    { 'option': 'ALEJANDRO', 'number': 1, 'votes': 40, 'postproc': 40 },
                    { 'option': 'PABLO', 'number': 2, 'votes': 10, 'postproc': 10 }
                ],
                [
                    { 'option': 'CONCHA', 'number': 1, 'votes': 25, 'postproc': 25 },
                    { 'option': 'CUBERO', 'number': 2, 'votes': 25, 'postproc': 25 }
                ],
                [
                    { 'option': 'FERNANDO', 'number': 2, 'votes': 26, 'postproc': 26 },
                    { 'option': 'JAVI', 'number': 1, 'votes': 24, 'postproc': 24}
                ],
                [
                    { 'option': 'MANUEL', 'number': 1, 'votes': 50, 'postproc': 50 },
                    { 'option': 'IKER', 'number': 2, 'votes': 0, 'postproc': 0 }
                ],
        ]
        
        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)
 
        values = response.json()
        self.assertEqual(values, expected_result)
Método de Preguntas con peso
El método siguiente define la funcionalidad de postprocesado para votaciones que contengan preguntas cuyas opciones tengan un peso asociado. Principalmente al método le pasamos por parámetros una lista de opciones.
En primer lugar creamos una lista vacía “out” la cual devolveremos con la solución final, el siguiente paso será recorrer la lista de opciones de la pregunta y vamos añadiendo a la lista “out” creada previamente los resultados procesados por cada opción obtenidos de la multiplicación entre sus votos conseguidos y el peso asociado a dicha opción.
Para finalizar, ordenamos de mayor a menor la lista “out” con las soluciones procesadas y la devolvemos.
def pesoPorPreguntas(self, options):
        out = []
        for opt in options:
            out.append({
                **opt,
                'postproc': opt['votes'] * opt['peso'],
            })
        out.sort(key=lambda x: -x['postproc'])
        return Response(out)
 
Este método es llamado, cuando el atributo “type”, elegido en la vista del módulo voting, adquiere el valor “PREGUNTASPESO”.
 elif t == 'PREGUNTASPESO':
            return self.pesoPorPreguntas(opts)
 
Test método de Preguntas con peso
Para probar el correcto funcionamiento del incremento funcional detallado anteriormente se realiza la siguiente prueba unitaria. En primer lugar, definimos el tipo de votación en el atributo “type”, en este caso ‘PREGUNTASPESO’ y a continuación creamos una pregunta con sus cuatro opciones con campos “option”, “number” , “votes” que serán los votos obtenidos y por último “peso”.   En segundo lugar, definimos el resultado esperado en el campo “expected_result” de manera ordenada según el procesado. 
Para finalizar, se comprueba que la respuesta sea 200 OK y que el resultado final sea el esperado.
def test_weight1(self):
        data = {
            'type': 'PREGUNTASPESO',
            'options': [
                    {'option': 'Option 1', 'number': 1, 'votes': 6, 'peso': 2},
                    {'option': 'Option 2', 'number': 2, 'votes': 15, 'peso': 2},
                    {'option': 'Option 3', 'number': 3, 'votes': 0, 'peso': 2}
                    ],
        }
 
        expected_result = [
                    {'option': 'Option 2', 'number': 2, 'votes': 15, 'peso': 2, 'postproc': 30},
                    {'option': 'Option 1', 'number': 1, 'votes': 6, 'peso': 2, 'postproc': 12},
                    {'option': 'Option 3', 'number': 3, 'votes': 0, 'peso': 2, 'postproc': 0}
        ]
 
        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)
 
        values = response.json()
        self.assertEqual(values, expected_result)
 
Método de Sainte-Laguë
El siguiente método define la funcionalidad del algoritmo de Saint-Laguë que se aplica a una votación en la fase de postprocesado. El método, toma por parámetros la lista de opciones que tiene que procesar (opciones, votos y número de la opción) y el número de escaños que debe distribuir entre las opciones.
El primer paso consiste en atribuir una nueva categoría a las opciones, el atributo ‘postproc’, que guardará el registro de los escaños de cada opción. En un comienzo se iniciará a 0 para todas las opciones. 
El siguiente paso será crear una copia de la lista original de opciones. El objetivo de esto es que vamos a modificar el número de votos (el cociente) por cada iteración y nosotros queremos que el método nos devuelva el procesado de votos mostrando el número de votos original. Por lo tanto, el número de votos se irá actualizando de la siguiente forma Nº de votos/(2 Nº de escaños + 1). Esta ecuación se repite cada vez que el algoritmo añade un escaño a una de las opciones. Toda esta actualización se añade a la copia de la lista que habíamos nombrado anteriormente.
Ahora procesamos los votos de las opciones para hacer el reparto de escaños. Directamente descartamos realizar el procedimiento para las opciones sin votos ya que no se llevarán ningún escaño. Buscamos de la lista copiada el mayor atributo ordenado por número de votos, esa será la opción elegida que ganará un escaño. La acción de añadir un escaño a la opción si la realizamos en la lista original así que para ello necesitamos la posición que tiene dicha opción en la copia de la lista pues será la misma posición que ocupe en nuestra lista original.
Una vez repartidos todos los escaños disponibles, procedemos a ordenar la lista resultante de mayor a menor según el número de escaños y devolvemos el resultado.
def saintelague(self,options,numEscanos):
        for opt in options:
            opt['postproc'] = 0
 
        for i in range(0, numEscanos):
            options_copy = []
            for opt in options:
                o = opt['votes'] / (2*opt['postproc']+1)
                options_copy.append(o)
 
            if opt['votes'] != 0:
                maximo = max(options_copy)
                pos_maximo = options_copy.index(maximo)
                options[pos_maximo]['postproc'] += 1
        
        options.sort(key=lambda x: -x['postproc'])
        return Response(options)
 
Para llamar al método, se pregunta el type y si corresponde con SAINTELAGUE se ejecuta el método correspondiente.
elif t == 'SAINTELAGUE':
            return self.saintelague(opts,numEscanos)
 
Test de Sainte-Laguë
Un ejemplo de uno de los tests unitarios para comprobar que el resultado logrado es el buscado. En este caso se señala el type de nuestro test, el número de escaños y la lista de opciones presentes en la votación. Justo debajo se muestra la lista expected_result, que debe coincidir con la salida de nuestro método. Se comprueba que la respuesta http devuelva el código de estado 200 OK. Por último, se comprueba que coincida el valor devuelto por el método con la lista definida en expected_result.
def test_saintelague(self):
        data = {
            'type': 'SAINTELAGUE',
            'numEscanos': 7,
            'options': [
                { 'option': 'Option 1', 'number': 1, 'votes': 340000 },
                { 'option': 'Option 2', 'number': 2, 'votes': 280000 },
                { 'option': 'Option 3', 'number': 3, 'votes': 160000 },
                { 'option': 'Option 4', 'number': 4, 'votes': 60000 },
            ]
        }
 
        expected_result = [
            { 'option': 'Option 1', 'number': 1, 'votes': 340000, 'postproc': 3 },
            { 'option': 'Option 2', 'number': 2, 'votes': 280000, 'postproc': 2 },
            { 'option': 'Option 3', 'number': 3, 'votes': 160000, 'postproc': 1 },
            { 'option': 'Option 4', 'number': 4, 'votes': 60000, 'postproc': 1 }
        ]
        
        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)
 
        values = response.json()
        self.assertEqual(values, expected_result)
 
Ley d’Hont
El siguiente método define la funcionalidad de la ley d’Hont implementada para el módulo de postprocesado. Este recibe por parámetros, las opciones, que contienen el número de votos asignados para cada una, también el número de escaños a asignar entre todas las opciones. [3]
El primer paso es inicializar un parámetro postproc a 0, el cual, será llamado en la vista del módulo visualizer para mostrar los resultados.
Seguido de esto, para cada escaño, recorremos todas las opciones y calculamos el cociente para cada una de ellas, el cociente se calcula de la siguiente forma: número de votos / (número de escaños asignados a esa opción + 1), cada cociente es añadido a una lista previamente iniciada. Definidos todos los cocientes, obtenemos el índice del mayor valor de la lista que los contiene, ya que lo añadimos en el mismo orden que se encuentran las opciones. Por último, a la opción ganadora, se le suma 1 en el atributo postproc.
Para finalizar, devolvemos la lista de opciones recibida por parámetro, pero con el atributo postproc definido para cada una de ellas, conteniendo el número de escaños asignado.
 def dHont(self, options, numEscanos):
        #Añadimos un campo para el contador de escaños asignados a cada opción.
        for option in options:
            option['postproc'] = 0  
        #Para cada escaño, vamos a recorrer todas las opciones, usando la fórmula de d'Hont: número de votos a esa opción / (número de escaños asignados a esa opción + 1)
        for escano in range(0, numEscanos):
             #Lista de tamaño igual al número de opciones. Representa el recuento al aplicar la fórmula de cada opción, ordenados en la misma forma.
            recuento = []
            for option in options:
                r = option['votes'] / (option['postproc']+1)
                recuento.append(r)
            #Obtenemos el índice del máximo valor en la lista de recuento de votos, es decir, el índice del ganador del escaño
            ganador = recuento.index(max(recuento))
            #Al estar ordenadas de la misma forma, en la posicion del ganador le sumamos 1 escaño
            options[ganador]['postproc'] += 1
        return Response(options)
 
Este método es llamado, cuando el atributo type, elegido en la vista del módulo voting, adquiere el valor DHONT.
elif t == 'DHONT':
            return self.dHont(options=opts, numEscanos=numEscanos)
 
Test de Ley d’Hont
def testDHont1(self): #Número de votos para facilitar la comprobación manual.
        data = {
            'type': 'DHONT',
            'options': [
                {'option':'OPT1','number':1,'votes': 12000},
                {'option':'OPT2','number':2,'votes': 140000},
                {'option':'OPT3','number':3,'votes': 110000},
                {'option':'OPT4','number':4,'votes': 205000},
                {'option':'OPT5','number':5,'votes': 150000},
                {'option':'OPT6','number':6,'votes': 16000}
            ],
            'numEscanos': 10
        }
        expected_result = [
            {'option':'OPT1','number':1,'votes': 12000, 'postproc': 0},
            {'option':'OPT2','number':2,'votes': 140000, 'postproc': 2},
            {'option':'OPT3','number':3,'votes': 110000, 'postproc': 2},
            {'option':'OPT4','number':4,'votes': 205000, 'postproc': 4},
            {'option':'OPT5','number':5,'votes': 150000, 'postproc': 2},
            {'option':'OPT6','number':6,'votes': 16000, 'postproc': 0}
        ]
 
        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)
 
        values = response.json()
        self.assertEqual(values, expected_result)
 
En este test, se crea un tipo data, que contiene el tipo de votación, las opciones con el recuento de votos y el número de escaños.
Para los resultados esperados, se ha consultado una página web externa que te realiza el cálculo según el número de votos y el número de escaños a asignar, siguiendo la ley d’Hont. [5]
Vamos a explicar la asignación de escaños mediante una tabla:


OPT 1
OPT 2
OPT 3
OPT 4
OPT 5
OPT 6
Votos
12000
140000
110000
205000
150000
16000
Escaño 1
(12000/1) = 12000
(140000/1) = 140000
(110000/1) = 110000
(205000/1) = 205000
(150000/1) = 150000
(16000/1) = 16000
Escaño 2
(12000/1) = 12000
(140000/1) = 140000
(110000/1) = 110000
(205000/2) = 102500
(150000/1) = 150000
(16000/1) = 16000
Escaño 3
(12000/1) = 12000
(140000/1) = 140000
(110000/1) = 110000
(205000/2) = 102500
(150000/2) = 75000
(16000/1) = 16000
Escaño 4
(12000/1) = 12000
(140000/2) = 60000
(110000/1) = 110000
(205000/2) = 102500
(150000/2) = 75000
(16000/1) = 16000
Escaño 5
(12000/1) = 12000
(140000/2) = 60000
(110000/2) = 55000
(205000/2) = 102500
(150000/2) = 75000
(16000/1) = 16000
Escaño 6
(12000/1) = 12000
(140000/2) = 60000
(110000/2) = 55000
(205000/3) = 68333
(150000/2) = 75000
(16000/1) = 16000
Escaño 7
(12000/1) = 12000
(140000/2) = 60000
(110000/2) = 55000
(205000/3) = 68333
(150000/3) = 50000
(16000/1) = 16000
Escaño 8
(12000/1) = 12000
(140000/2) = 60000
(110000/2) = 55000
(205000/4) = 51250
(150000/3) = 50000
(16000/1) = 16000
Escaño 9
(12000/1) = 12000
(140000/3) = 46666
(110000/2) = 55000
(205000/4) = 51250
(150000/3) = 50000
(16000/1) = 16000
Escaño 10
(12000/1) = 12000
(140000/3) = 46666
(110000/3) = 36666
(205000/4) = 51250
(150000/3) = 50000
(16000/1) = 16000
Escaños asignados
0
2
2
4
2
0
 
En conclusión, comprobamos manualmente que la asignación de escaños es correcta con respecto al tipo de votación usado, que en este caso es DHONT.
[3] Documentación y ejemplos Ley d’Hont: Sistema D'Hondt
[5] Cálculo reparto escaños: http://cadpea.ugr.es/Calculo_simulaSimple.aspx
Método de Danish
El siguiente método define la funcionalidad del método de Danish implementado para el módulo de postprocesado. El método recibe por parámetro options, que es el número de votos que ha obtenido cada opción, y escañosTotales, que es el número de escaños que se van a adjudicar.
En primer lugar, creamos una lista de tamaño igual al número de escaños la cual tiene una secuencia que comienza en 1 y continua sumándole 3 al anterior. Por ejemplo: para 4 escaños la secuencia sería: 1, 4, 7, 10.
La secuencia es usada para dividir el número de votos entre cada uno de los valores de la lista calculando así los cocientes. Le asignamos un campo para el recuento de escaños a cada opción inicializando a 0.
En una matriz, la cual tiene el número de opciones como filas, y el número de escaños totales como columnas, guardamos los valores de cada cociente obtenido en la posición que le corresponde.
Para cada posible escaño a asignar, obtenemos la posición del mayor valor de la matriz e incrementamos en 1 el número de escaños de la opción a la que corresponde el máximo valor. Modificamos el mayor valor por 0 para que deje de ser la máxima y así seguir buscando el siguiente hasta completar el número de escaños a asignar.
def danish(self, options, escañosTotales):
 
        serie=[]
        serie.append(1)
        for i in range(1, escañosTotales):
            serie.append(serie[i-1]+3)
        
        for option in options:
            option['postproc']=0
 
        matriz=np.zeros((len(options), escañosTotales))
    
      
        for i in range(0, len(options)):
            option = options[i]
            for j in range(0, escañosTotales):
                s = serie[j]
                cociente = option['votes']/s
                matriz[i][j]= cociente
 
        for escanyo in range(0, escañosTotales):
            maximo = np.amax(matriz)
            posicion = np.where(matriz==maximo)
            opt=options[posicion[0][0]]
            opt['postproc']+=1
            matriz[posicion[0][0]][posicion[1][0]] = 0
            
        
        return Response(options)
 
Para llamar al método, se pregunta el type y si corresponde con DANISH se ejecuta el método correspondiente.
Test de Danish
Este es un ejemplo de test para este método para comprobar que el resultado obtenido es el esperado. En este caso se señala el type de nuestro test, el número de escaños y la lista de opciones presentes en la votación. Justo debajo se muestra la lista expected_result, que debe coincidir con la salida de nuestro método. Se comprueba que la respuesta http devuelva el código de estado 200 OK. Por último, se comprueba que coincida el valor devuelto por el método con la lista definida en expected_result.
A continuación vamos a explicar la asignación de escaños mediante una tabla:
 
OPCIÓN
VOTOS
1
4
7
10
13
16
19
22
OPTION 1
296729
296729
74182
42389
29672
22825
18545
15617
13487
OPTION 2
46573
46573
11643
6653
4657
3582
2910
2451
2116
OPTION 3
44227
44227
11056
6318
4422
3402
2764
2327
2010
OPTION 4
25410


25410
6352
3630
2541
1954
1588
1337
1155
 
Quedando así asignado 5 escaños para la option1 y un escaño para cada uno de las opciones restantes.
def test_danish4(self):
        data = {
            "type": "DANISH",
            "options": [
                { "option": "Option 1", "number": 1, "votes": 296729},
                { "option": "Option 2", "number": 2, "votes": 46573},
                { "option": "Option 3", "number": 3, "votes": 44227},
                { "option": "Option 4", "number": 4, "votes": 25410}
            ], 
            'numEscanos': 8
 
        }
 
        expected_result = [
                { "option": "Option 1", "number": 1, "votes": 296729, "postproc": 5 },
                { "option": "Option 2", "number": 2, "votes": 46573, "postproc": 1 },
                { "option": "Option 3", "number": 3, "votes": 44227, "postproc": 1 },
                { "option": "Option 4", "number": 4, "votes": 25410, "postproc": 1 }
        ]
 
        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)
 
        values = response.json()
        self.assertEqual(values, expected_result)
 
[4] Documentación método de Danish
Método de Imperiali 
El siguiente método define la funcionalidad del método de Imperiali implementado para el módulo de postprocesado. El método recibe por parámetro options, que es el número de votos que ha obtenido cada opción, y escañosTotales, que es el número de escaños que se van a adjudicar.
El primer paso es almacenar los votos totales.
Después, debemos comprobar que tanto el número de votos como el de escaños es mayor que 0, como que el número de votos es mayor que el número de escaños más dos, ya que sino, más adelante, podría producirse una división por cero, y debemos evitarlo. Tras comprobarlo, creamos la variable ‘q’, que es el redondeo a un número entero de la división de los votos totales entre el número de escaños más 2.
El tercer paso es recorrer las opciones, que cómo hemos mencionado antes es el número de votos que ha obtenido cada opción, para asignar el número de escaños que tiene en principio cada partido. Estos, se asignan realizando la función suelo de la división (número de votos de opción/q) (Aquí ocurriría la división por cero anteriormente mencionada).
Si ya se han asignado todos los escaños acaba el método, sino, se corrige utilizando el método del resto mayor. Se cuentan los votos de cada opción que no han sido utilizados para obtener escaños (votos residuo) y se asigna como atributo a cada opción, para luego ordenar de mayor a menor todas las opciones y asignarle el escaño restante a la primera, que será la que más votos restantes tenga.
Después, le quitamos el atributo de votos restantes a cada opción, para luego en el test no tener problemas con el número de atributos y ordenamos el resultado por su puntuación.
En el caso de que  no se cumpla la comprobación inicial de que el número de votos es mayor que el número de escaños más dos (caso totalmente irrealista, pero a tener en cuenta), debemos realizar la asignación de votos de otra forma, ya que si se realizara como antes se produciría una división por cero.
En este caso, asignamos proporcionalmente los escaños al número de opciones realizando la función suelo de (nº de escaños/nº de opciones), y, en el caso de que falte algún escaño por asignar se le asigna a la opción que más votos tenga.
Por último, si NO se hubiera cumplido la primera comprobación de todas (votos totales y nº de escaños es mayor que 0), se asigna la puntuación a 0.
   def imperialiYResiduo(self, numEscanos, options):
        votosTotales = 0
        for x in options:
            votosTotales += x['votes']
        if votosTotales > 0 and numEscanos > 0:
            if votosTotales>(numEscanos+2):
                q = round(votosTotales / (numEscanos+2), 0)        
                escanosAsignados = 0
                for x in options:
                    escanosSuelo = math.trunc(x['votes']/q)
                    x.update({'postproc' : escanosSuelo})
                    escanosAsignados += x['postproc']               
                #Si quedan escaños libres
                while(escanosAsignados < numEscanos):
                    for x in options:
                        x.update({ 
                            'escanosRes' : x['votes'] - (q * x['postproc'])})
                    options.sort(key=lambda x : -x['escanosRes'])
                    opcionMasVotosResiduo = options[0]
                    opcionMasVotosResiduo.update({
                    'postproc' : opcionMasVotosResiduo['postproc'] + 1})
                    escanosAsignados += 1
                    #Lo borramos para que no este como atributo
                    for i in options:
                        i.pop('escanosRes')
                options.sort(key=lambda x : -x['postproc'])
            else:
                escanosAsignadosQ= 0
                for x in options:
                    escanosQ= math.trunc(numEscanos/ len(options))
                    x.update({'postproc' : escanosQ}) 
                    escanosAsignadosQ += x['postproc']        
                if escanosAsignadosQ < numEscanos:
                    for x in options:
                        options.sort(key=lambda x : -x['votes'])
                    options[0].update({'postproc' : options[0]['postproc']+1})
            return Response(options)
        else:
            for x in options:
                x.update({'postproc' : 0})
            return Response(options)
 
Test Imperiali
El test que se muestra abajo es un test de ejemplo, para comprobar la correcta funcionalidad del método. En este test, a partir de ‘data’, que contiene el tipo de postprocesado, los votos que tiene cada opción y el número de escaños, se realiza el método Imperiali, esperando como resultado la lista ‘expected_result’.
    #Prueba 1 Imperiali con los datos de la Wikipedia
    def testImperialiFunciona(self):
        #Test de ejemplo
        data = {
            'type': 'IMPERIALI',
            'options': [
                { 'option': 'A', 'number': 1, 'votes': 391000 },
                { 'option': 'B', 'number': 2, 'votes': 311000 },
                { 'option': 'C', 'number': 3, 'votes': 184000 },
                { 'option': 'D', 'number': 4, 'votes': 73000 },
                { 'option': 'E', 'number': 5, 'votes': 27000 },
                { 'option': 'F', 'number': 6, 'votes': 12000 },
                { 'option': 'G', 'number': 7, 'votes': 2000 },
            ],
            'numEscanos': 21,
        }
 
        expected_result = [
            { 'option': 'A', 'number': 1, 'votes': 391000, 'postproc': 9},
            { 'option': 'B', 'number': 2, 'votes': 311000, 'postproc': 7},
            { 'option': 'C', 'number': 3, 'votes': 184000, 'postproc': 4},
            { 'option': 'D', 'number': 4, 'votes': 73000, 'postproc': 1},
            { 'option': 'E', 'number': 5, 'votes': 27000, 'postproc': 0},
            { 'option': 'F', 'number': 6, 'votes': 12000, 'postproc': 0},
            { 'option': 'G', 'number': 7, 'votes': 2000, 'postproc': 0},
        ]
 
        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)
 
        values = response.json()
        self.assertEqual(values, expected_result)
 
A continuación vamos a explicar la asignación de escaños mediante esta tabla:

[1]
Se puede ver el número de votos de cada partido; para asignar los escaños, realizamos el método Imperiali, anteriormente explicado. Como en este caso queda un escaño por asignar todavía, debemos realizar la corrección por el método del resto mayor; en este test, el escaño sobrante se le asigna a la primera opción, ya que es la que más votos residuo tiene.
 
[1]Tabla consultada de Wikipedia: https://es.wikipedia.org/wiki/Imperiali 
 
Método de Huntington-Hill
Este método llamado HuntingtonHill implementa la funcionalidad del método de cálculo de escaños Huntington-Hill.
Primero, inicializamos la variable de tipo Integer votosTotales y mediante un bucle for recorremos todos los votos por cada partido y los vamos sumando a esa variable. Tras el bucle, tendremos el número de votos totales de la votación.  
Tras esto, miramos si existen votos o escaños que asignar. En el caso de que existan algún voto y escaño a asignar, creamos una variable llamada límite. Esa variable se calcula con la división de número de votos entre el número de escaños a repartir. Si los escaños y/o votos son iguales a 0, directamente todas las opciones tendrán 0 escaños ya que esa votación no tiene ninguna validez ni utilidad. [1]
Tras eso, es necesario crear variables rounding, lower y upper para el método Rounding Rule. Este método se usará en el caso de que en la primera iteración no se consiga repartir todos los escaños con los partidos que opten a ellos. [2]
Creamos la variable numEscanosAsig que representa el número de escaños que ya han sido asignado a las opciones de la votación. La inicializamos a 0, donde se irá incrementando dentro del bucle while. Estaremos en el bucle while hasta que el número de escaños totales sea igual al número de escaños asignados. Dentro del bucle, se recorren todas opciones de voto y por cada una de ellas se mira si los votos de esa opción superan la variable límite, calculada anteriormente. Si no se supera, esa opción no puede optar a ningún escaño. En caso contrario, se crea una nueva variable llamada cuota que será el número de votos de esa opción entre el límite. Si esa variable cuota es un entero, los escaños de esa opción serán directamente esa cuota. En caso de que no sea un entero esa división, se crearán 2 variables: lQ (cuota baja) que será el valor suelo de la variable cuota y mediaG que será la media geométrica y se calcula mediante la raíz de la cuota baja multiplicado por esta misma más 1. Si la cuota es mayor que la media geométrica, los escaños de esa opción será la cuota baja más 1. En caso contrario, los escaños de esa opción será la cuota baja. Estos escaños se suman a la variable numEscanosAsig para incrementar el número de escaños asignados.[1]
Si numEscanosAsig sigue sin coincidir con el numEscanos (número de escaños totales), se modifican las variables lower y upper creadas antes para el método Rounding Rule ajustando sus parámetros y poder conseguir en la siguiente iteración asignar todos los escaños. En el caso de que el número de escaños asignados sea inferior al número total de escaños, el límite se igualará a la variable lower. En caso contrario, se igualará a upper. [2]
def HuntingtonHill(self,numEscanos,options):
 
        votosTotales = 0
        for x in options:
            votosTotales += x['votes']
        
        if votosTotales > 0 and numEscanos > 0:
 
            limite = votosTotales/numEscanos
 
            #Crear parametros para metodo rounding rule
            rounding = limite*0.001
            lower = limite-rounding
            upper = limite+rounding
 
            numEscanosAsig = 0
 
            while(numEscanosAsig != numEscanos):
 
                #si llegamos a aplicar rounding rule y no llegamos al numero igual de escanos, 
                #reseteamos de nuevo el numero de escanos asig y empezamos de nuevo
                numEscanosAsig = 0
 
                for x in options:
 
                    if(x['votes']<limite):
                        x['postproc']=0
                    else:
                        cuota = x['votes']/limite
                        
                        if(isinstance(cuota,int)):
                            x['postproc']=cuota
                        else:
                            #Calculamos las cotas superior e inferior de la cuota y despues la media geometrica
                            lQ = int(cuota)
                            mediaG = math.sqrt(lQ*(lQ+1))
 
                            if(cuota > mediaG):
                                x['postproc']=(lQ+1)
                            else:
                                x['postproc']=lQ
                
                    numEscanosAsig += x['postproc']
 
                #Huntington-Hill Rounding Rule
                #For a quota q, let L denote its lower quota, U its upper quota, and G the
                #geometric mean of L and U. If then round q down to L, otherwise
                #round q up to U.
 
                if(numEscanosAsig < numEscanos):
                    limite = lower
                    lower = limite-rounding
                    upper = limite+rounding
 
                else:
                    limite = upper
                    lower = limite-rounding
                    upper = limite+rounding
        else:
            for x in options:
                x.update({'postproc' : 0})
            return Response(options)
        
        return Response(options)
 
Test de Huntington-Hill
Este es un ejemplo de test para este método para comprobar que el resultado obtenido es el esperado. Existen otros 9 tests de este método en el que se comprueban otros casos. En este caso se señala el tipo del postprocesado de nuestro test con la variable type, la lista de opciones en la votación con la variable options y el número de escaños con numEscanos. Dentro de la variable options, se encuentran el nombre de cada opción (option), el id o número de esa opción (number) y el número de votos de cada una de las opciones (votes). Justo debajo, se muestra la lista expected_result, que debe coincidir con la salida de nuestro método. Además, se crea la variable values donde se pasa los datos (data) de la votación a formato json. Se comprueba que la respuesta http devuelva el código de estado 200 OK y que el expected_result es lo mismo que values. 
 
#Prueba 1 con datos de ej de Wikipedia
    def testHuntington(self):
        data = {
            'type': 'HUNTINGTONHILL',
            'options': [
                {'option':'Partido A','number':1,'votes': 100000},
                {'option':'Partido B', 'number':2,'votes': 80000},
                {'option':'Partido C', 'number':3,'votes': 30000},
                {'option':'Partido D', 'number':4,'votes': 20000}
            ],
            'numEscanos': 8
        }
 
        expected_result = [
            {'option':'Partido A','number':1,'votes': 100000,'postproc':4},
            {'option':'Partido B', 'number':2,'votes': 80000,'postproc':3},
            {'option':'Partido C', 'number':3,'votes': 30000,'postproc':1},
            {'option':'Partido D', 'number':4,'votes': 20000,'postproc':0}
        ]
 
        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)
 
        values = response.json()
        self.assertEqual(values, expected_result)
 
A continuación vamos a explicar la asignación de escaños mediante estas tablas:
En la primera tabla, se elige los partidos que pueden optar a escaños. El partido D es el único partido en el que el total de sus votos no supera el límite, por lo que no optará a ningún escaño. 
[1]
En esta tabla, se calcula las raíces cuadradas hasta poder conseguir asignar todos los escaños posibles ya que, en este caso, ningún partido tiene la cuota como número entero. [1]

[1] Consultado de Wikipedia: https://es.wikipedia.org/wiki/Método_Huntington-Hill
 
[2] Consultado de este documento: 
https://wps.prenhall.com/wps/media/objects/3290/3369067/0131873814_MEa.pdf 
 
[4] Consultado en este documento: http://dspace.uazuay.edu.ec/handle/datos/864
Tipo de Votación y número de escaños en Voting
Para el módulo voting, se han añadido dos nuevos parámetros a añadir a la hora de ser creada. Uno de ellos, es el tipo de votación, para el cual usamos un CharField, con unas opciones predefinidas (IDENTITY, IMPERIALI, HUNTINGTONHILL, DANISH, DHONT, MULTIPREGUNTAS, SAINTELAGUE y PREGUNTASPESO) que hacen referencia a los métodos creados en el módulo postproc.
tipo_votacion = [("IDENTITY", "IDENTITY"), ("IMPERIALI", "IMPERIALI"), ("HUNTINGTONHILL", "HUNTINGTONHILL"), ("DANISH", "DANISH"), ("DHONT", "DHONT"), ("MULTIPREGUNTAS", "MULTIPREGUNTAS"), ("SAINTELAGUE", "SAINTELAGUE"), ("PREGUNTASPESO", "PREGUNTASPESO")]
    tipo = models.CharField(choices=tipo_votacion, max_length=20, default="IDENTITY", verbose_name='Count method')
    numEscanos = models.PositiveIntegerField(blank=True, null=True, default=0, verbose_name='Seats')
 
Primero, creamos una lista con unas tuplas, el primer valor será devuelto como valor del atributo type de la votación, y el segundo valor será el mostrado en la web.
Seguido creamos el tipo, el cual es un CharField que le pasamos como choices, un valor por defecto, que en este caso será IDENTITY, un valor máximo de caracteres del campo, que será 20, y el nombre mostrado en la vista para referirse al campo, que será Count method.
Por último, se ha creado el campo para el número de escaños, el cual, es un PositiveIntegerField. Este campo, tiene que ser mayor o igual a 0, por defecto toma el valor 0, y el nombre mostrado en la vista para referirse al campo, que será Seats.
data = { 'type': self.tipo, 'options': opts, 'numEscanos': self.numEscanos}
 
Esta línea es la 125 de la clase models.py del módulo voting. En él, se devuelve el atributo type el cual adquiere uno de los valores explicado anteriormente, también las opciones y el atributo numEscanos, el cual adquiere el número de escaños introducido en la vista. Estos valores se obtendrán en el módulo postproc, para realizar los métodos implementados.
        for data in ['name', 'desc', 'question', 'question_opt', 'tipo', 'numEscanos']:
 
Esta línea es la 26 de la clase views.py del módulo voting. Se han añadido los atributos tipo y numEscanos para que sean mostrados en la vista cuando se crea la votación.
Test de tipo de Votación y número de escaños en Voting
def test_create_voting_metodos_votacion(self):
        self.login()
        data = {
            'name': 'Example',
            'desc': 'Description example',
            'tipo': 'IDENTITY',
            'numEscanos': '10',
            'question': 'I want a ',
            'question_opt': ['cat', 'dog', 'horse']
        }
        response = self.client.post('/voting/', data, format='json')
        self.assertEqual(response.status_code, 201)
        data = {
            'name': 'Example',
            'desc': 'Description example',
            'tipo': 'IMPERIALI',
            'numEscanos': '10',
            'question': 'I want a ',
            'question_opt': ['cat', 'dog', 'horse']
        }
        response = self.client.post('/voting/', data, format='json')
        self.assertEqual(response.status_code, 201)
 
En este test, comprobamos que, estando logueado como administrador (self.login()), pasándole los mismos datos a todas las comprobaciones, únicamente cambiando el tipo de votación la respuesta es 200 OK. Lo que se quiere comprobar con este test, es que se comunica correctamente con el módulo postproc y recibe todos los atributos pasados.
En el trozo de código anterior, solo se especifican 2 de ellos, en la clase test.py del módulo voting existe una comprobación para cada tipo de votación.
