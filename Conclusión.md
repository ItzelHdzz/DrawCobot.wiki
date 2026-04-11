## Conclusión

Durante la ejecución de esta actividad, se logró comprender el funcionamiento de la API `XArmAPI` para el control del robot Lite 6. Observando que el robot puede ser controlado mediante coordenadas cartesianas, las cuales le permiten realizar movimientos precisos a través de la función `set_position`.

De igual manera, se comprendió la importancia de definir correctamente un sistema de referencia, así como la calibración manual para adaptar trayectorias generadas externamente al espacio de trabajo real del robot.

Por otro lado, el uso de archivos G-code me permitió traducir imágenes en trayectorias que el robot puede ejecutar, facilitando la automatización del proceso de dibujo.

Finalmente, los gemelos digitales representan una herramienta clave en este tipo de aplicaciones, ya que permiten simular el comportamiento del robot antes de su ejecución física. Esto ayuda a prevenir colisiones, optimizar trayectorias y reducir errores, especialmente en procesos de manufactura y ensamblaje.

En conclusión, este experimento demuestra la versatilidad de los robots colaborativos y la importancia de combinar software, simulación y control para lograr tareas precisas en entornos reales.