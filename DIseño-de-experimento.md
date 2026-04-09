Para la realización de este experimento se utiliza un robot Lite 6, el cual se conecta mediante un cable Ethernet. Además, se le coloca un porta lápiz, como se muestra en la Figura 1.

<!-- Figura 1 -->

# Dibujo con un color 

En la primera parte de la actividad se selecciona una imagen para que el robot pueda reproducirla mediante un dibujo, como se observa en la Figura 2.

![mike](https://github.com/user-attachments/assets/ec3b41cb-f2be-48f7-9e84-f0647ddc202d)

### Generación de la trayectoria 

Para la generación de la trayectoria se utiliza _Inkscape_. A la imagen seleccionada se le aplica una detección de bordes, como se muestra en la Figura 3. Posteriormente, se añaden los puntos de orientación necesarios para definir el recorrido del robot. Finalmente, se genera el archivo en formato `.ngc`, el cual contiene la trayectoria en código G.

<p align="center">
  <a href="https://github.com/ItzelHdzz/DrawCobot/blob/e85867fba7b07b150ab5dec199bc46250db2f749/demo_gcode.py">
    <img src="https://img.shields.io/badge/Visualizar-Trayectoria-blue?style=for-the-badge">
  </a>
</p>

<!-- Figura 3 -->
<p align="center">
  <img src="https://github.com/user-attachments/assets/42d6ff46-aea7-4825-b4c1-df694db3b336" width="350">
</p>


