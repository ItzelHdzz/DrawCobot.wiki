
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


<!-- imagen de tres colores -->
![WhatsApp Image 2026-04-09 at 15 42 32](https://github.com/user-attachments/assets/c571159c-8e13-4108-b9e1-1070c632f822)

<!-- Video de tres colores -->