Sprint #4 centrado en la historia de usuario 2 ["Prohibir enrutamiento de nodos"](https://github.com/INF225-2023-2-P201/01-caturros/issues/2)
## Tareas
### Parte 1: Conexión Python y Cisco
* Conectar Python con Cisco para poder ejecutar comandos

### Parte 2: Implementación de la funcionalidad de prohibición de rutas
* Desarrollar el código necesario para el bloqueo de las rutas que circulan por los nodos seleccionados

## Resultados
* Creamos la siguiente api web que funciona como interfaz para que el usuario de la capa empresarial interactúe con la red:
![image](https://github.com/INF225-2023-2-P201/01-caturros/assets/119144460/093667bf-b4a7-45e9-9332-19efaa3605e3)

*No pudimos conectar Python con Cisco, por lo que hicimos una simulación de una ["red"](https://github.com/INF225-2023-2-P201/01-caturros/blob/main/red.py) que por mientras tiene tres dispositivos, un router y un firewall, quedando el siguiente ["grafo"](https://github.com/INF225-2023-2-P201/01-caturros/blob/main/network_graph.png). Además de una función que hace un ping, una que desactiva el servicio del dispositivo y otra que activa ese servicio.
*Para la implementación de la funcionalidad de prohibición de rutas se usa la función de desactivar el servicio del dispositivo.
