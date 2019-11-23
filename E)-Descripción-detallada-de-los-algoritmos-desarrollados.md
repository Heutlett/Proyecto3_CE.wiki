# Dijkstra

El Algoritmo de Dijkstra consiste en la determinacion del camino más corto dado un vértice origen al resto de vértices en un grafo, el cual debe poseer pesos en cada arista para lograr la resolución del algoritmo.

# ParseCSV

Para realizar el parseo del documento csv se realiza los siguientes pasos:

1. Se incluye una etiqueta input file para realizar seleccionar el archivo del escritorio
2. Se convierte el archivo en un array donde cada fila se convierte en un array con el comando map y un split cada salto de linea
3. Se realiza un split de cada fila por cada punto y coma ;
4. Se crea un array con cada primer y segundo elemento de cada fila
5. Se elimina los elementos repetidos en el array
6. Se crea un nodo por cada elemento

Para añadir las aristas se realiza las siguiente acciones

1. Se toma la primera fila del documento csv
2. Se compara el primero nombre con los nodos existentes del grafo para obtener el id del primero nodo
3. Se realiza la misma acción con el segundo nombre
4. Al tener el nombre de los nodos, se obtiene la duración y se envia los tres datos al api para realizar la arista
5. Se repite los pasos con cada fila del documento csv