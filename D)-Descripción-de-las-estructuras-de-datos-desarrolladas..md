# Graph

La implementación del grafo es sencilla, ya que se basa en lo solicitado en el enunciado de proyecto. Esta estructura solo posee los métodos basicos de ingresar nodos y aristas, y un método para agregar los vecinos de los vertices.

El grafo posee, un id unico, una lista de nodos y una lista de aristas.

## Métodos importantes

**agregarEdge:** este metodo agrega una arista en el grafo.

**agregarVecindad:** este metodo recibe un vertice y busca el nodo de inicio y final del vertice y suma uno al grado de salida o entrada segun corresponda (inDegree, outDegree).

# Node (telefono)

Esta clase funciona como los vertices de grafo y tiene como atributos un id unico, un entero para el grado de entrada (inDegree) y otro entero para el grado de salida (outDegree) y un objeto entity.

Esta clase solo contiene métodos getters y setters.

# Edge (llamada)

Esta clase funciona como las aristas (caminos) en el grafo y tiene como atributos un id unico, un id del nodo de inicio y otro id del nodo de salida y un entero que almacena el peso de la arista (duracion de llamada).

# Resources

El API REST del proyecto tiene una lista amplia de clases que manejan las diferentes peticiones que debe responder, estas son:

1. GraphsResource: controla la lista de los grafos.

----(POST) createGraph(): crea un nuevo grafo y lo agrega a la lista de grafos.

----(GET) getGraphs(): devuelve la lista de grafos en un JSON.

----(DELETE) deleteGraphData(): limpia la lista de grafos.

2. GraphResource: funciones relacionadas a un grafo

----(GET) getGraphData(): recibe el id de un grafo y si existe lo devuelve como un JSON.

----(DELETE) deleteGraph(): recibe el id de un grafo y si existe lo borra.

3. NodesResource: funciones relacionadas a los nodos de un grafo.

----(POST) addNode(entity): recibe una entidad, crea un nodo y lo agrega al grafo.

----(GET) getGraphNodes(): devuelve un JSON con la lista de nodos del grafo.

----(DELETE) deleteGraphNodes(): borra todos los nodos del grafo.

4. NodeResource: funciones relacionadas al nodo de un grafo.

----(DELETE) deleteNode(): borra el nodo pasado por id si este existe.

----(PUT) updateEntity(entity): actualiza el entity de un nodo por el entity recibido por parametro.

5. EdgesResource: funciones relacionadas a las aristas de un grafo.

----(POST) addEdge(): agrega una arista al grafo.

----(GET) getGraphEdges(): un JSON con la lista de aristas del grafo.

----(DELETE) deleteGraphEdges(): elimina todas las aristas de un grafo.

6. EdgeResource: funciones relacionadas a un arista de grafo.

----(PUT) updateEdge(edge): recibe un JSON con una arista y actualiza los datos de esta arista del grafo.

----(DELETE) deleteEdge(): elimina una arista del grafo.

7. GraphDegreeResource: funcion que ordena segun el grado de los nodos de un grafo.

----(GET) getNodesByDegree(querystring): ordena los nodos de un grafo segun el orden pasado por parametro (DESC/ASC) y devuelve un JSON con una lista con estos nodos ordenados segun el grado de sus nodos.

8. GraphDijkstraResource(graph): algoritmo de la ruta más corta entre dos vertices.

----(GET) getDijkstra(querystring): devuelve un JSON con el peso minimo y una lista de los nodos que se deben seguir para seguir la ruta más corta entre los vertices pasados por parametro.