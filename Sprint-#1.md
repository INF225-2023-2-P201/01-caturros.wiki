Sprint #1 centrado en la historia de usuario 4 "Descomposición a las intenciones del usuario".
## Tareas
### Parte 1: Recepción de intenciones del usuario:
* Primero, debemos recibir las intenciones del usuario.
* Luego de esto, tenemos que validarlas para asegurarnos que sean coherentes y completas.
### Parte 2: Descomponer las intenciones del usuario:
* Hay que analizar las intenciones, para así identificar las acciones a realizar.
* Estas acciones deben ser traducidas a intenciones ejecutables.
### Parte 3: Enviar instrucciones de la capa de red:
* Tenemos que establecer las instrucciones en un formato legible para el agente de la capa de red.
* Para terminar, hay que enviar las ejecuciones al Agente de la capa de red, para que sean ejecutadas.
## Resultados
* En el Sprint 1 hicimos 2 archivos que se llaman [descripcion.py](https://github.com/INF225-2023-2-P201/01-caturros/blob/main/descripcion.py) e [intenciones.py](https://github.com/INF225-2023-2-P201/01-caturros/blob/main/intenciones.py).
* El archivo [descripcion.py](https://github.com/INF225-2023-2-P201/01-caturros/blob/main/descripcion.py) utiliza la librería nltk, la cual etiqueta las partes del discurso de cada palabra en la frase, y se guardan en un diccionario las Acciones, Objetos y Adjetivos.
* El archivo [intenciones.py](https://github.com/INF225-2023-2-P201/01-caturros/blob/main/intenciones.py) utiliza la librería spacy, la cual también ayuda con el procesamiento de lenguaje natural, además en este archivo pusimos ciertas palabras en la variable intenciones validas (representando una base de datos) y después se analiza si la frase ingresada es válida o no.
* Al probar ambas librerías nos dimos cuenta que ambas tienen problemas con algunas palabras ya que habían unas palabras que no aparecían como verbo aunque si lo eran. Por tanto, al avanzar en el proyecto y haber probado varias frases usuales, vamos a tener la posibilidad de elegir la librería que funcione mejor, osea que analice mejor el lenguaje natural, o también se podrían usar ambas librerías.