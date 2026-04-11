### Comunicación con el robot

El robot Lite 6 se controla mediante la librería `XArmAPI` en Python, estableciendo conexión a través de una dirección IP usando Ethernet. Esta API permite enviar comandos de movimiento en coordenadas cartesianas.

### Control del robot

El control se realiza mediante la función:

`set_position(x, y, z, roll, pitch, yaw)`

la cual permite mover el efector final a una posición específica en el espacio. En este experimento se utilizó un sistema de referencia definido por:

- BASE_X
- BASE_Y
- BASE_Z

Estas coordenadas representan el punto inicial desde el cual se genera todo el dibujo.

### Conversión de G-code

El archivo `.ngc` contiene coordenadas en X y Y, las cuales se transforman al sistema del robot mediante:

- Escalado (`SCALE`)
- Traslación respecto a la base

### Comentarios personales

Durante el desarrollo del experimento se presentaron diversos problemas, como:

- Desnivel en la superficie de trabajo, lo que provocaba variaciones en la altura del lápiz.
- Riesgo de colisión debido al tamaño de las trayectorias.
- Diferencias entre archivos `.ngc` en cuanto a dimensiones.

Para solucionarlos, se implementaron:

- Ajuste manual de altura mediante la variable `altura`
- Eliminación de compensaciones de desnivel
- Uso de un factor de escala (`SCALE`) para adaptar el dibujo al área de trabajo

Estas soluciones permitieron mejorar la precisión del dibujo y evitar errores durante la ejecución.
