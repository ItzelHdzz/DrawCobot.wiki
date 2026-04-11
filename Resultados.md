## Resultados

### Dibujo de color

En la primera parte de la actividad se seleccionó una imagen base,posteriormente procesada para que el robot pudiera reproducirla mediante un dibujo en papel.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ec3b41cb-f2be-48f7-9e84-f0647ddc202d" width="350">
</p>
<p align="center">
  <b>Figura 1.</b> Imagen original.
</p>

---

### Generación de la trayectoria

Para generar la trayectoria, se utilizó el software _Inkscape_, realizando una detección de bordes de la imagen, Posteriormente, se definieron los puntos necesarios para formar la trayectoria continua del dibujo. Esta trayectoria fue exportada en formato `.ngc`, el cual contiene instrucciones en código G que representan las coordenadas que el robot debe seguir.

<p align="center">
  <img src="https://github.com/user-attachments/assets/42d6ff46-aea7-4825-b4c1-df694db3b336" width="350">
</p>
<p align="center">
  <b>Figura 2.</b> Imagen con la detección de bordes en Inkscape.
</p>

<p align="center">
  <a href="https://github.com/ItzelHdzz/DrawCobot/blob/e85867fba7b07b150ab5dec199bc46250db2f749/mike_0001.ngc">
    <img src="https://img.shields.io/badge/Archivo.ngc-blue?style=for-the-badge">
  </a>
</p>

---

### Implementación del código

Para ejecutar la trayectoria, se desarrolló un programa en Python utilizando la librería `XArmAPI`, la cual permite controlar el robot Lite 6 mediante coordenadas cartesianas.

En primer lugar, se define un sistema de referencia que establece el punto base del dibujo:

```python
BASE_X = 150
BASE_Y = 320
BASE_Z = 150
````

Estas coordenadas representan la posición inicial desde la cual se transforma toda la trayectoria.Continuando con el se posicionamiento del robot en una altura segura antes de iniciar el movimiento, evitando posibles colisiones:

```python
arm.set_position(x=BASE_X, y=BASE_Y, z=BASE_Z + 50,
                 roll=180, pitch=0, yaw=0, speed=100, wait=True)
```

Para asegurar que el lápiz llegue correctamente a la hoja, se implementó un ajuste manual de altura mediante el teclado, permitiendo controlar la presión del lápiz sobre la superficie:

```python
while x != "q":
    if x == "a":
        arm.set_position(
            x=BASE_X,
            y=BASE_Y,
            z=BASE_Z - altura,
            roll=180, pitch=0, yaw=0,
            speed=100, wait=True
        )
        altura += 1
    x = input()
```

Finalmente, el archivo `.ngc` es leído línea por línea, extrayendo las coordenadas X y Y, las cuales se transforman al sistema de referencia del robot mediante un proceso de traslación y escalado:

```python
x_pos = BASE_X - (xx * SCALE)
y_pos = BASE_Y - (yy * SCALE)
```

---

### Visualización de resultados 

El robot sigue la trayectoria punto por punto, generando el dibujo de manera continua, donde el resultado final se muestra en la siguiente figura:

<p align="center">
  <img src="https://github.com/user-attachments/assets/20d51d4e-2d7c-47b0-ba84-ff02de562302" width="350">
</p>
<p align="center">
  <b>Figura 3.</b> Resultado final del dibujo con un color.
</p>

Para esta actividad se cuenta con un video de evidencia, con velocidad acelerada.

<p align="center">
  <b>Video 1.</b> Ejecución del robot durante el dibujo.
</p>
<p align="center">
  <a href="https://youtu.be/Xt71Rj8yJAU">
    <img src="https://img.shields.io/badge/Ver%20Video-YouTube-red?style=for-the-badge">
  </a>
</p>

---

### Dibujo con tres colores

En la segunda parte de la actividad se implemento una imagen compuesta por tres colores, con el objetivo de evaluar la capacidad del robot para generar dibujos multicapa.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ef65305b-3a4c-460b-87d9-15e4da4be904" width="350">
</p>
<p align="center">
  <b>Figura 4.</b> Imagen original del dibujo a tres colores.
</p>

---

### Generación de trayectorias por color

La imagen fue separada en tres capas independientes, cada una correspondiente a un color distinto. Para cada capa se generó una trayectoria individual, obteniendo tres archivos `.ngc`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/095473a0-fb5d-4a18-a54e-a08dad46184f" width="350">
</p>
<p align="center">
  <b>Figura 5.</b> Trayectoria correspondiente al primer color, verde.
</p>
<p align="center">
  <a href="https://github.com/ItzelHdzz/DrawCobot/blob/e85867fba7b07b150ab5dec199bc46250db2f749/si_0001.ngc">
    <img src="https://img.shields.io/badge/Archivo.ngc-blue?style=for-the-badge">
  </a>
</p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/2e76cd8b-39f8-4429-a955-af55aeff90f8" width="350">
</p>
<p align="center">
  <b>Figura 6.</b> Trayectoria correspondiente al segundo color, rojo.
</p>
<p align="center">
  <a href="https://github.com/ItzelHdzz/DrawCobot/blob/e85867fba7b07b150ab5dec199bc46250db2f749/si_0002.ngc">
    <img src="https://img.shields.io/badge/Archivo.ngc-blue?style=for-the-badge">
  </a>
</p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/a911dd51-dc1e-4f9a-bd45-e7a91b0c8afd" width="350">
</p>
<p align="center">
  <b>Figura 7.</b> Trayectoria correspondiente al tercer color, negro.
</p>
<p align="center">
  <a href="https://github.com/ItzelHdzz/DrawCobot/blob/e85867fba7b07b150ab5dec199bc46250db2f749/si_0003.ngc">
    <img src="https://img.shields.io/badge/Archivo.ngc-blue?style=for-the-badge">
  </a>
</p>

---

### Implementación del código

Para ejecutar las trayectorias de múltiples colores, el código fue modificado para permitir la selección de diferentes archivos `.ngc` y recalibrar la altura antes de cada ejecución:

```python
for rep in range(3):
    archivo = input("Ingresa el nombre del archivo .ngc")
```

Antes de ejecutar cada trayectoria, se realiza una calibración manual de la altura del lápiz, lo que permite ajustar la presión dependiendo del marcador utilizado. Entre cada ejecución se realiza el cambio manual del color, asegurando que cada capa del dibujo se genere correctamente sobre la misma referencia espacial.

---

### Visualización de resultados 

El resultado final muestra un dibujo compuesto por tres colores, donde cada trayectoria se encuentra alineada.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9e126246-514d-49e3-a396-127ab5d1c8ed" width="350">
</p>
<p align="center">
  <b>Figura 8.</b> Resultado final del dibujo utilizando tres colores.
</p>


Para esta actividad se cuenta con un video de evidencia, con velocidad acelerada.

<p align="center">
  <b>Video 1.</b> Ejecución del robot durante el dibujo.
</p>
<p align="center">
  <a href="https://youtu.be/jYtdnJ1u5Bk">
    <img src="https://img.shields.io/badge/Ver%20Video-YouTube-red?style=for-the-badge">
  </a>
</p>

---

### Análisis de resultados

Los resultados obtenidos demuestran que el robot Lite 6 es capaz de reproducir trayectorias complejas con buena precisión utilizando código G.

Se observó que factores como la calibración de la altura, el escalado de las trayectorias y la correcta definición del sistema de referencia influyen directamente en la calidad del dibujo. La implementación de múltiples archivos `.ngc` permitió generar dibujos multicapa, ampliando las capacidades del sistema para aplicaciones más complejas.

En general, el desempeño del robot fue satisfactorio, logrando reproducir las imágenes con buena fidelidad respecto a las trayectorias generadas.
