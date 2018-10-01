### Tareas según historias de usuario
---
**1. Yo como usuario me gustaría acceder al juego por medio de una pantalla de inicio.**

Tareas:
* Crear una pantalla de inicio.
* Comunicación entre pantalla de inicio y el servidor.
* Manejo de pantallas por el servidor.
---
**2. Yo como usuario quiero registrarme con mi nombre de jugador para poder guardar puntajes.**

Tareas:
* Vincular un nombre de jugador con cada usuario del juego.
---
**3. Yo como usuario quiero guardar mi puntaje asociándolo a mi nombre para ver mi desempeño.**

Tareas:
* Almacenar el puntaje de un jugador con su nombre asociado.
* Mostrar el puntaje de cada jugador.
---
**4. Yo como usuario quisiera tener un juego multiplayer online para mayor entretenimiento.**

Tareas:
* Manejar, mediante un sistema de turnos, el flujo de jugadas.
* Crear un servidor que administre la ejecución y la lógica del juego.
* Creación de programa cliente que conecte la pantalla de juego y el servidor.
* Establecer comunicación entre el programa cliente y el servidor.
* Crear una pantalla de juego muestre el desarrollo de la partida.
---
**5. Yo como usuario quisiera poder unir puntos en un tablero para hacer figuras geométricas cerradas.**

Tareas:
* Crear un tablero, mediante una malla de puntos, en la pantalla de juego.
* Habilitar la unión de puntos en el tablero.
* Identificar figuras geométricas cerradas. 
---
**6. Yo como usuario me gustaría poder tener puntajes diferentes por cada figura, de tal forma que sean proporcionales a los segmentos utilizados.**

Tareas:
* Identificar la cantidad de segmentos que forman una figura.
* Establecer un sistema de puntaje que varíe según la cantidad de segmentos de cada figura formada.
* Agregar los puntos obtenidos al puntaje del jugador correspondiente.
---
**7. Yo como usuario me gustaría que el juego bloquee los puntos encerrados por figuras para que nadie pueda hacer segmentos dentro de las figuras realizadas.**

Tareas:
* Identificar puntos encerrados por figuras.
* Bloquear las conexiones de segmentos que involucren puntos encerrados por figuras.
---
**8. Yo como usuario quiero que el juego coloree las figuras para visualizarlas.**

Tareas:
* Colorear las figuras geométricas identificadas.
* Utilizar un color distinto para cada jugador.
---
**9. Yo como usuario quisiera esperar mi turno si hay gente jugando para que el orden de juego sea justo.**

Tareas:
* Crear una cola de jugadores.
* Administrar el flujo de jugadores.
---