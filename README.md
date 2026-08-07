# Taller4-Unity2-P2

Proyecto realizado en Unity 6 a partir del Karting Microgame.

Qué hice en este taller:

* **Creación del proyecto:** Se trabajó sobre un proyecto de Karting 3D en Unity 6, modificando la escena principal, scripts y prefabs para personalizar la experiencia de juego.
* **Ajustes del kart:** Se ajustaron los parámetros de velocidad, aceleración y giro del kart (`KartClassic_Player_v2`) para mejorar el control del vehículo.
* **Seguimiento de cámara:** Se configuró la cámara principal para seguir correctamente al kart modificado durante todo su recorrido.
* **Edición de la pista:** Se modificó y conectó un tramo de carretera suelto (`AdditionalTrack`) con el circuito principal (`OvalTrack`), uniendo los vértices para cerrar la pista sin dejar huecos ni desniveles.
* **Ajuste de checkpoints:** Se reposicionaron los checkpoints (`StartFinishLine`) cercanos a la zona modificada para que se alineen perfectamente con el nuevo trazado continuo.
* **Power-ups de velocidad:** Se configuró un power-up de velocidad (`Boost_v2`) a partir de un prefab existente que otorga un impulso de aceleración al jugador.
* **Obstáculos:** Se implementó un obstáculo rojo (`Obstaculo_v2`) diseñado para penalizar al jugador reduciendo temporalmente la velocidad del kart al colisionar.
* **Puntos de aparición:** Se establecieron seis puntos de aparición (`SpawnPoint_1` a `6`) como hijos del administrador, distribuidos a lo largo de toda la pista, incluyendo el tramo nuevo.
* **Generación aleatoria de objetos:** Se desarrolló el script `ManagerItems.cs` para instanciar de forma dinámica y aleatoria (50% de probabilidad para cada uno) power-ups u obstáculos cuando el kart entra en el radio de detección de los puntos de aparición.
* **Gestión y limpieza de ítems:** Se implementó la lógica en el administrador para destruir los objetos de la escena una vez que el jugador interactúa con ellos, manteniendo el rendimiento del juego.
* **Ejecución:** Para probar el juego, abre el archivo `Assets/Karting/Scenes/MainScene.unity` dentro del editor de Unity y presiona el botón **Play**.