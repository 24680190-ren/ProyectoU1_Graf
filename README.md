# ProyectoU1_Graf

En esta práctica se trabajó con Blender utilizando su interfaz de programación en Python, la librería bpy, con el propósito de aprender a crear y manipular escenas 3D de forma automática mediante código. En lugar de modelar manualmente cada objeto desde la interfaz gráfica, se desarrolló un script que genera todo el entorno de manera procedural, es decir, a partir de instrucciones programadas.

El objetivo principal fue construir un escenario compuesto por un pasillo en forma de zigzag, formado por paredes y un suelo, y posteriormente animar una cámara para que recorra dicho pasillo simulando el movimiento de una persona caminando. Para lograrlo, se aplicaron conceptos básicos de modelado 3D, creación de materiales, posicionamiento de objetos, uso de ciclos repetitivos para generar múltiples elementos y animación mediante keyframes.

A lo largo de la práctica se automatizó la creación de cubos que funcionan como paredes, se asignaron colores para diferenciar secciones del entorno, se agregó un plano que actúa como suelo y se programó el desplazamiento de la cámara utilizando funciones matemáticas como el seno para producir movimientos suaves y naturales, tales como curvas, rebotes y balanceos. Esto permitió obtener una animación más realista sin necesidad de ajustar cada fotograma manualmente.

En general, esta actividad permitió comprender cómo combinar programación y gráficos 3D para generar escenas completas de forma eficiente, demostrando que mediante scripts es posible ahorrar tiempo, repetir estructuras fácilmente y crear animaciones complejas con mayor control y precisión.

## 1. Librerías
Al inico de  todos los códigos debemos importar las librerias nesecarias para la ejecución del programa.

```python
import bpy
import math
```

## 2. Preparar la pintura (crear_material)
Antes de construir, necesitamos botes de pintura. Esta función simplemente crea un color y le pone un nombre (como "Pared Rosa" o "Pared Negra"). Así, cuando hagamos las paredes, solo tenemos que decir: "usa el bote de pintura A".

```python
def crear_material(nombre, color_rgb):
    mat = bpy.data.materials.new(name=nombre)
    mat.diffuse_color = (*color_rgb, 1.0)
    return mat
```

## 3. Función de la cámara 
Esta es la parte más importante del proyecto, porque aquí se define cómo se moverá la cámara durante toda la animación.

Se podría decir que esta función es la que le da vida a la escena.

Primero se verifica si ya existe una cámara con el nombre "CamaraPasillo". Esto es una buena práctica porque evita duplicar cámaras cada vez que se ejecuta el script. Si ya existe, simplemente la reutiliza. Si no, crea una nueva.

Después se configuran los tiempos de la animación. Blender funciona por frames, así que se define un frame inicial y uno final. El número total de frames depende del largo del pasillo. Entre más largo, más tiempo debe durar la animación.

Luego comienza un ciclo que recorre cada frame de la animación. Este ciclo es clave, porque en cada iteración se calcula la posición y rotación de la cámara.

Primero se calcula el avance hacia adelante. Esto hace que la cámara se desplace progresivamente por el eje Y, como si estuviera caminando.

Después se usa la función seno para generar un desplazamiento lateral en el eje X. Esto provoca que la cámara no avance en línea recta, sino que siga una trayectoria curva en forma de zigzag.

Posteriormente se añade un pequeño rebote vertical. Este detalle es muy importante, ya que simula el movimiento natural de la cabeza al caminar. Sin este rebote, el movimiento se vería demasiado robótico.

También se agrega un ligero balanceo lateral, que inclina la cámara un poco hacia los lados. Esto imita cómo el cuerpo humano se balancea al caminar y aporta mayor realismo.

Finalmente, para que la cámara mire hacia donde se dirige, se calcula el ángulo de rotación usando tangentes. Así, la cámara siempre apunta hacia adelante siguiendo la curva del camino.

Cada posición y rotación se guarda mediante keyframes. Estos keyframes son los que Blender usa para interpolar el movimiento entre un frame y otro, generando la animación fluida

```python
def animar_camara(largo, separacion_y, amplitud, frecuencia):
    # 1. Crear o seleccionar la cámara
    if "CamaraPasillo" in bpy.data.objects:
        cam = bpy.data.objects["CamaraPasillo"]
    else:
        bpy.ops.object.camera_add()
        cam = bpy.context.active_object
        cam.name = "CamaraPasillo"

    # 2. Configuración de tiempos
    pasos_por_bloque = 10 
    bpy.context.scene.frame_start = 1
    bpy.context.scene.frame_end = largo * pasos_por_bloque

```
### 3.1 For de la cámara
Dentro de la función que se encarga de mover la cámara aparece un ciclo *_for_* que comienza con la instrucción **_for i in range((largo * pasos_por_bloque) + 1):_** . Esta línea indica que el bloque de código que sigue se va a repetir muchas veces, específicamente una vez por cada frame de la animación. En Blender, las animaciones funcionan por fotogramas, es decir, cada pequeño instante de movimiento corresponde a un frame diferente. Por eso, este ciclo no está repitiendo objetos, sino momentos en el tiempo.

La variable i funciona como un contador que representa el número de frame actual. Conforme el ciclo avanza, **_i_** va tomando valores consecutivos como 0, 1, 2, 3 y así sucesivamente hasta llegar al total de frames definidos. Gracias a este contador, el programa puede calcular dónde debe estar la cámara exactamente en cada instante del recorrido.

Dentro del ciclo se realizan varios cálculos matemáticos. Por ejemplo, se calcula **_ pos_y_** para mover la cámara hacia adelante, simulando el avance por el pasillo. Luego se usa la función seno para obtener **_offset_x_** , que desplaza la cámara de izquierda a derecha creando un movimiento en zigzag. Después se añade **_rebote_z_**, que hace que la cámara suba y baje ligeramente, imitando el movimiento natural de la cabeza al caminar. También se calcula una pequeña rotación lateral llamada **_balanceo_roll_**, que genera un efecto de balanceo más realista.

Una vez obtenidas todas estas posiciones y rotaciones, el código asigna estos valores directamente a la cámara y utiliza **__cam.keyframe_insert_** para guardar un **_keyframe_**. Esto significa que en cada repetición del for se almacena una “foto” del estado de la cámara. Al final, Blender une todos esos estados y genera la animación fluida automáticamente. En otras palabras, este **_for_** es el que construye todo el movimiento de la cámara paso a paso; sin él, la cámara se quedaría estática.

```python
    # 3. Ciclo de keyframes con balanceo (Head Bobbing)
    for i in range((largo * pasos_por_bloque) + 1):
        frame_actual = i
        # Progreso normalizado para la posición en el pasillo
        progreso = i / pasos_por_bloque
        
        pos_y = progreso * separacion_y
        offset_x = math.sin(progreso * frecuencia) * amplitud
        
        # --- EFECTO CAMINATA ---
        # Oscilación vertical (Z): Simula el rebote de la cabeza
        rebote_z = math.sin(i * 0.5) * 0.05 
        # Balanceo lateral (Roll): Pequeña rotación en el eje Y local
        balanceo_roll = math.sin(i * 0.25) * 0.02 
        
        # Aplicar posición
        cam.location = (offset_x, pos_y, 1.2 + rebote_z)
        
        # --- ROTACIÓN (Dirección + Balanceo) ---
        # Calculamos dirección hacia adelante (Look Ahead)
        siguiente_x = math.sin((progreso + 0.1) * frecuencia) * amplitud
        tangente = (siguiente_x - offset_x) / 0.1
        angulo_z = -math.atan(tangente)
        
        # Rotación Euler: (X: Inclinación frente, Y: Balanceo lateral, Z: Dirección curva)
        cam.rotation_euler = (math.radians(90), balanceo_roll, angulo_z)
        
        # Insertar Keyframes
        cam.keyframe_insert(data_path="location", frame=frame_actual)
        cam.keyframe_insert(data_path="rotation_euler", frame=frame_actual)
```

## 4. Construir el pasillo (generar_escenario_zigzag)
Aquí el código se pone a trabajar como un albañil muy rápido.

El camino: En lugar de hacer un pasillo recto y aburrido, usa una onda (como las del mar) para que el pasillo vaya haciendo curvas a la izquierda y derecha.

Las paredes: Va poniendo cubos a los dos lados de ese camino curvo.

El detalle: Para que no sea monótono, le dice al albañil: "Si el cubo es un número par, píntalo oscuro; si es impar, píntalo de color brillante". ¡Por eso se ve ese patrón de colores!

```python
def generar_escenario_zigzag():
    bpy.ops.object.select_all(action='SELECT')
    bpy.ops.object.delete()

    mat_pared_a = crear_material("ParedOscura", (0.05, 0.05, 0.05))
    mat_pared_b = crear_material("ParedDetalle", (1.0, 0.0, 0.5))

    largo_pasillo = 30
    ancho_pasillo = 3
    amplitud = 2.5
    frecuencia = 0.4
    separacion_y = 2
```

### 4.1 For del pasillo 

Más adelante, dentro de la función que genera el escenario, aparece otro ciclo que comienza con **_for i in range(largo_pasillo):_**. A diferencia del anterior, este **_for_** no trabaja con tiempo ni con animación, sino con espacio. Aquí la intención es repetir la creación de objetos varias veces para formar el pasillo completo.

En este caso, la variable **_i_** representa la posición de cada segmento del pasillo. Cada vez que el ciclo se repite, el programa crea un nuevo tramo de paredes. Es como si estuviera construyendo el escenario bloque por bloque.

Dentro del ciclo primero se calcula **_offset_x_** usando una función seno. Este cálculo desplaza lateralmente las paredes para que no queden alineadas en línea recta. Gracias a esto, el pasillo toma una forma ondulada o en **_zigzag_**. Después se usa la instrucción **_bpy.ops.mesh.primitive_cube_add_** para crear un cubo que actúa como pared izquierda, y luego se repite la misma operación para la pared derecha. De esta manera, en cada iteración se agregan dos cubos que delimitan el camino.

Además, se asignan materiales diferentes a las paredes, alternando colores dependiendo de si el índice **_i_** es par o impar. Esto se logra con la expresión **_i % 2_**, lo que añade variedad visual al entorno y evita que todo se vea uniforme.

Si lo pensamos visualmente, este for funciona como una máquina que va colocando piezas una tras otra. Cada repetición agrega un nuevo segmento, y cuando el ciclo termina, el pasillo completo ya está construido. Sin este bucle solo existiría una pared, pero gracias a la repetición se forma toda la estructura del escenario.

```python

    for i in range(largo_pasillo):
        offset_x = math.sin(i * frecuencia) * amplitud
        pos_y = i * separacion_y
        
        bpy.ops.mesh.primitive_cube_add(location=(-ancho_pasillo + offset_x, pos_y, 1))
        p_izq = bpy.context.active_object
        p_izq.data.materials.append(mat_pared_a if i % 2 == 0 else mat_pared_b)
        
        bpy.ops.mesh.primitive_cube_add(location=(ancho_pasillo + offset_x, pos_y, 1))
        p_der = bpy.context.active_object
        p_der.data.materials.append(mat_pared_a)

```
## 5. Creación del suelo

Se usa la instrucción bpy.ops.mesh.primitive_plane_add(size=1, location=(0, (largo_pasillo * separacion_y) / 2, 0)). Esta línea le indica a Blender que cree una malla básica del tipo plano. Un plano es una figura plana de cuatro vértices, algo así como un cuadrado 2D, que normalmente se usa como suelo, techo o pared. El parámetro size=1 define el tamaño inicial del plano; en este caso es pequeño, porque luego se va a escalar. El parámetro location especifica dónde aparecerá el objeto dentro del espacio 3D.

La posición es importante. El eje X se deja en 0 para que el piso quede centrado horizontalmente. El eje Z también es 0 para que esté al nivel del suelo. En cambio, el eje Y se coloca en (largo_pasillo * separacion_y) / 2. Esto significa que el plano se posiciona justo a la mitad del recorrido del pasillo. Se hace así porque las paredes se generan desde el inicio hasta el final del eje Y; si el plano se colocara en el origen, solo cubriría una parte. Al centrarlo, se asegura que cubra todo el trayecto.

Luego aparece suelo = bpy.context.active_object. Cada vez que Blender crea un objeto nuevo, este se convierte automáticamente en el objeto activo. Con esta línea se guarda una referencia a ese objeto recién creado dentro de la variable suelo. Esto es necesario porque a partir de ahora queremos modificarlo, y necesitamos tenerlo identificado.

Después se ajusta su tamaño usando escalado. Con suelo.scale.x = 20 se hace el plano mucho más ancho en el eje X, es decir, hacia los lados. Esto permite que el piso sobresalga más allá de las paredes y no se vea estrecho. Posteriormente, con suelo.scale.y = largo_pasillo * separacion_y, se alarga el plano en el eje Y para que tenga exactamente la misma longitud que el pasillo. De esta forma el suelo cubre todo el recorrido desde el inicio hasta el final sin dejar huecos.

En conjunto, estas líneas crean un plano pequeño, lo colocan centrado en la escena y luego lo estiran hasta convertirlo en un piso grande que sostiene todo el escenario. Sin este bloque de código, las paredes y la cámara existirían, pero parecería que flotan en el aire. Gracias a este plano, la escena se ve más completa y realista, ya que proporciona una superficie sólida sobre la cual se desarrolla el recorrido.

```python
# Suelo simple
    bpy.ops.mesh.primitive_plane_add(size=1, location=(0, (largo_pasillo * separacion_y) / 2, 0))
    suelo = bpy.context.active_object
    suelo.scale.x = 20
    suelo.scale.y = largo_pasillo * separacion_y

```

# Codigo completo

```python
import bpy
import math

def crear_material(nombre, color_rgb):
    mat = bpy.data.materials.new(name=nombre)
    mat.diffuse_color = (*color_rgb, 1.0)
    return mat

def animar_camara(largo, separacion_y, amplitud, frecuencia):
    # 1. Crear o seleccionar la cámara
    if "CamaraPasillo" in bpy.data.objects:
        cam = bpy.data.objects["CamaraPasillo"]
    else:
        bpy.ops.object.camera_add()
        cam = bpy.context.active_object
        cam.name = "CamaraPasillo"

    # 2. Configuración de tiempos
    pasos_por_bloque = 10 
    bpy.context.scene.frame_start = 1
    bpy.context.scene.frame_end = largo * pasos_por_bloque
    
    # 3. Ciclo de keyframes con balanceo (Head Bobbing)
    for i in range((largo * pasos_por_bloque) + 1):
        frame_actual = i
        # Progreso normalizado para la posición en el pasillo
        progreso = i / pasos_por_bloque
        
        pos_y = progreso * separacion_y
        offset_x = math.sin(progreso * frecuencia) * amplitud
        
        # --- EFECTO CAMINATA ---
        # Oscilación vertical (Z): Simula el rebote de la cabeza
        rebote_z = math.sin(i * 0.5) * 0.05 
        # Balanceo lateral (Roll): Pequeña rotación en el eje Y local
        balanceo_roll = math.sin(i * 0.25) * 0.02 
        
        # Aplicar posición
        cam.location = (offset_x, pos_y, 1.2 + rebote_z)
        
        # --- ROTACIÓN (Dirección + Balanceo) ---
        # Calculamos dirección hacia adelante (Look Ahead)
        siguiente_x = math.sin((progreso + 0.1) * frecuencia) * amplitud
        tangente = (siguiente_x - offset_x) / 0.1
        angulo_z = -math.atan(tangente)
        
        # Rotación Euler: (X: Inclinación frente, Y: Balanceo lateral, Z: Dirección curva)
        cam.rotation_euler = (math.radians(90), balanceo_roll, angulo_z)
        
        # Insertar Keyframes
        cam.keyframe_insert(data_path="location", frame=frame_actual)
        cam.keyframe_insert(data_path="rotation_euler", frame=frame_actual)

def generar_escenario_zigzag():
    bpy.ops.object.select_all(action='SELECT')
    bpy.ops.object.delete()

    mat_pared_a = crear_material("ParedOscura", (0.05, 0.05, 0.05))
    mat_pared_b = crear_material("ParedDetalle", (1.0, 0.0, 0.5))

    largo_pasillo = 30
    ancho_pasillo = 3
    amplitud = 2.5
    frecuencia = 0.4
    separacion_y = 2

    for i in range(largo_pasillo):
        offset_x = math.sin(i * frecuencia) * amplitud
        pos_y = i * separacion_y
        
        bpy.ops.mesh.primitive_cube_add(location=(-ancho_pasillo + offset_x, pos_y, 1))
        p_izq = bpy.context.active_object
        p_izq.data.materials.append(mat_pared_a if i % 2 == 0 else mat_pared_b)
        
        bpy.ops.mesh.primitive_cube_add(location=(ancho_pasillo + offset_x, pos_y, 1))
        p_der = bpy.context.active_object
        p_der.data.materials.append(mat_pared_a)

    # Suelo simple
    bpy.ops.mesh.primitive_plane_add(size=1, location=(0, (largo_pasillo * separacion_y) / 2, 0))
    suelo = bpy.context.active_object
    suelo.scale.x = 20
    suelo.scale.y = largo_pasillo * separacion_y

    animar_camara(largo_pasillo, separacion_y, amplitud, frecuencia)

generar_escenario_zigzag()

```

# Resultado visuales de la ejecución del código
<img width="218" height="229" alt="image" src="https://github.com/user-attachments/assets/26387b1d-1abb-40ae-8861-d07a6be89e76" />

<img width="299" height="292" alt="image" src="https://github.com/user-attachments/assets/c5ce106d-187b-4765-ad0d-3b9bd7e7c9b7" />
