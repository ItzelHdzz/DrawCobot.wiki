# Dibujo con un color 

En la primera parte de la actividad se selecciona una imagen para que el robot pueda reproducirla mediante un dibujo, como se observa en la Figura 1.

<!-- Figura 3 -->
<p align="center">
  <img src="https://github.com/user-attachments/assets/ec3b41cb-f2be-48f7-9e84-f0647ddc202d" width="350">
</p>

### Generación de la trayectoria 

Para la generación de la trayectoria se utiliza _Inkscape_. A la imagen seleccionada se le aplica una detección de bordes, como se muestra en la Figura 3. Posteriormente, se añaden los puntos de orientación necesarios para definir el recorrido del robot. Finalmente, se genera el archivo en formato `.ngc`, el cual contiene la trayectoria en código G.


Una vez obtenido el archivo `.ngc`, este se ejecuta en el robot Lite 6. El robot interpreta las coordenadas X y Y del archivo y las transforma en movimientos reales en el plano de trabajo. Para asegurar un trazo adecuado, se realiza una calibración manual de la altura del lápiz mediante el teclado, ajustando la variable `altura` hasta que el marcador haga contacto correcto con la superficie.

Durante la ejecución, el robot sigue la trayectoria punto por punto, generando el dibujo de manera continua. El resultado final se muestra en la Figura 4, donde se observa que el robot logra reproducir la imagen original con buena precisión.

<!-- Figura 3 -->
<p align="center">
  <img src="https://github.com/user-attachments/assets/42d6ff46-aea7-4825-b4c1-df694db3b336" width="350">
</p>

<p align="center">
  <a href="https://github.com/ItzelHdzz/DrawCobot/blob/e85867fba7b07b150ab5dec199bc46250db2f749/mike_0001.ngc">
    <img src="https://img.shields.io/badge/Archivo.ngc-blue?style=for-the-badge">
  </a>
</p>


# Dibujo con tres colores 

Para la generación de dibujos con tres colores, se dividió la imagen en tres trayectorias independientes, donde cada una fue exportada como un archivo `.ngc` diferente, los cuales se ejecutan de manera secuencial. Entre cada ejecución, se realiza un cambio manual de plumon.

El código permite introducir el nombre de cada archivo y recalibrar la altura antes de dibujar, garantizando la correcta presión del lápiz en cada color.

<!-- Figura 5 -->
<p align="center">
  <img src="https://github.com/user-attachments/assets/ef65305b-3a4c-460b-87d9-15e4da4be904" width="350">
</p>

### Generación de las trayectorias 

<!-- Figura 6 -->
<p align="center">
  <img src="https://github.com/user-attachments/assets/095473a0-fb5d-4a18-a54e-a08dad46184f" width="350">
</p>
<p align="center">
  <a href="https://github.com/ItzelHdzz/DrawCobot/blob/e85867fba7b07b150ab5dec199bc46250db2f749/si_0001.ngc">
    <img src="https://img.shields.io/badge/Archivo.ngc-blue?style=for-the-badge">
  </a>
</p>


<!-- Figura 7 -->
<p align="center">
  <img src="https://github.com/user-attachments/assets/2e76cd8b-39f8-4429-a955-af55aeff90f8" width="350">
</p>
<p align="center">
  <a href="https://github.com/ItzelHdzz/DrawCobot/blob/e85867fba7b07b150ab5dec199bc46250db2f749/si_0002.ngc">
    <img src="https://img.shields.io/badge/Archivo.ngc-blue?style=for-the-badge">
  </a>
</p>

<!-- Figura 8 -->
<p align="center">
  <img src="https://github.com/user-attachments/assets/a911dd51-dc1e-4f9a-bd45-e7a91b0c8afd" width="350">
</p>
<p align="center">
  <a href="https://github.com/ItzelHdzz/DrawCobot/blob/e85867fba7b07b150ab5dec199bc46250db2f749/si_0003.ngc">
    <img src="https://img.shields.io/badge/Archivo.ngc-blue?style=for-the-badge">
  </a>
</p>


### Código 
Con la trayectoria en código G podemos continuar con el código desglosado en las siguientes secciones:

**Configuración IP**
Donde realizamos una si..

**Sistema de referencia**
```python
   BASE_X = 150
   BASE_Y = 320
   BASE_Z = 150
```

**Inicialización**

Posición inicial segura 

```python
arm.set_position(x=BASE_X, y=BASE_Y, z=BASE_Z + 50,
                 roll=180, pitch=0, yaw=0, speed=100, wait=True)

print(arm.get_position(), arm.get_position(is_radian=True))
```

**Inicio manual**

Ajuste manual de altura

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
***Lectura del gcode y movimiento**
```python
SCALE = 1.0  # puedes bajarlo a 0.5 si quieres evitar choques

with open('mike_0001.ngc') as gcode:
    for line in gcode:
        line = line.strip()
        coord = re.findall(r'[XY].?\d+.\d+', line)

        if coord:
            xx = float(coord[0].split('X')[1])
            yy = float(coord[1].split('Y')[1])

            # Transformación a tu nuevo sistema
            x_pos = BASE_X - (xx * SCALE)
            y_pos = BASE_Y - (yy * SCALE)

            # SIN desnivel (mesa plana)
            z_pos = BASE_Z - altura

            arm.set_position(
                x=x_pos,
                y=y_pos,
                z=z_pos,
                roll=180, pitch=0, yaw=0,
                speed=100, wait=True
            )

            cont += 1

            if cont % 100 == 0:
                print(str(cont) + " lines. Lines to finish " + str(lines - cont) + "\r")
```
**Finalización segura**

sube herramienta 
movimiento lateral seguro 
y regresa a Home 

### Evidencias 

**Foto del resultado del robot**
<!-- Figura 4 -->
<p align="center">
  <img src="https://github.com/user-attachments/assets/20d51d4e-2d7c-47b0-ba84-ff02de562302" width="350">
</p>
<!-- Video xd -->
<!-- Video de un color -->

### Código 

**Configuración IP**

**Sistema de referencia**
```python
BASE_X = 130
BASE_Y = 320
BASE_Z = 115
```
**Inicialización**

Posición inicial segura
```python 
arm.set_position(x=BASE_X, y=BASE_Y, z=BASE_Z + 50,
                 roll=180, pitch=0, yaw=0, speed=100, wait=True)

print(arm.get_position(), arm.get_position(is_radian=True))
```

**Ejecución de la trayectoria y calibración**
```python
for rep in range(3):
    print(f"\n--- Archivo {rep+1}/3 ---")

    archivo = input("Ingresa el nombre del archivo .ngc: ")

    cont = 0

    with open(archivo, 'r') as fp:
        lines = sum(1 for line in fp)
        print('Total Number of lines:', lines)

    # Posición inicial antes de calibrar
    arm.set_position(x=BASE_X, y=BASE_Y, z=BASE_Z,
                     roll=180, pitch=0, yaw=0, speed=100, wait=True)

    # CALIBRACIÓN DE ALTURA
    altura = 1
    x = 's'

    print("Presiona 'a' para bajar el lápiz, 'q' para continuar")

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

    # Ejecutar G-code
    with open(archivo) as gcode:
        for line in gcode:
            line = line.strip()
            coord = re.findall(r'[XY].?\d+.\d+', line)

            if coord:
                xx = float(coord[0].split('X')[1])
                yy = float(coord[1].split('Y')[1])

                x_pos = BASE_X - (xx * SCALE)
                y_pos = BASE_Y - (yy * SCALE)

                z_pos = BASE_Z - altura

                arm.set_position(
                    x=x_pos,
                    y=y_pos,
                    z=z_pos,
                    roll=180, pitch=0, yaw=0,
                    speed=100, wait=True
                )

                cont += 1

                if cont % 100 == 0:
                    print(str(cont) + " lines. Lines to finish " + str(lines - cont) + "\r")

    # Subir herramienta al terminar cada archivo
    arm.set_position(
        x=BASE_X,
        y=BASE_Y,
        z=BASE_Z + 50,
        roll=180, pitch=0, yaw=0,
        speed=100, wait=True
    )

    time.sleep(1)
```
**Finalización segura**
Sube herramienta 
y regresa a home

### Evidencia 
si
<!-- Figura 8 -->
<p align="center">
  <img src="https://github.com/user-attachments/assets/9e126246-514d-49e3-a396-127ab5d1c8ed" width="350">
</p>


<!-- Video de tres colores -->