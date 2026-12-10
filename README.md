# Mi cuarto en Blender

Este es mi proyecto final para la clase **IS-314: Fundamentos de Informática Gráfica**. Estoy recreando en Blender el rincón de mi cuarto donde estudio y uso la computadora. Elegí ese espacio porque es parte de mi rutina y tiene objetos que uso de verdad; quería modelar algo propio, no inventar una habitación sin relación conmigo.

Me guié por una fotografía de mi cuarto y por un boceto de la composición. Tomé de esas referencias la mesa de madera oscura, las paredes grises, la cortina estampada, la silla clara y la distribución de los objetos. El cuadro de Tony Stark con la frase “Proof That Tony Stark Has a Heart” también forma parte del ambiente.

## Qué contiene la escena

En el proyecto trabajé **16 objetos individuales** y después los reuní en una escena completa. Estos son:

1. Manzana.
2. Libro con portada de *Fantastic Four*.
3. Silla.
4. Mesa de madera con cajones.
5. Taza.
6. Audífonos.
7. Frasco de gel.
8. Peine.
9. Pizarra.
10. Marcador.
11. Teclado.
12. Mouse.
13. Laptop.
14. Monitor.
15. Apple Watch.
16. Cuadro de Tony Stark.

Además, la escena incluye elementos para representar el cuarto y ubicar los objetos juntos, como las paredes, el piso, la cortina, la base del diorama y la iluminación. La carpeta `objetos/` conserva cada modelo por separado, mientras que `proyecto_final/cuarto_completo.blend` contiene la composición reunida.

## Estructura del repositorio

```text
blender_project/
├── README.md
├── .gitignore
├── objetos/                         Los 16 modelos individuales en archivos .blend
│   ├── 01_manzana.blend
│   ├── 02_libro.blend
│   ├── 03_silla.blend
│   ├── 04_mesa.blend
│   ├── 05_taza.blend
│   ├── 06_audifonos.blend
│   ├── 07_gel.blend
│   ├── 08_peine.blend
│   ├── 09_pizarra.blend
│   ├── 10_marcador.blend
│   ├── 11_teclado.blend
│   ├── 12_mouse.blend
│   ├── 13_laptop.blend
│   ├── 14_monitor.blend
│   ├── 15_apple_watch.blend
│   └── 16_cuadro_tony_stark.blend
├── referencias/                     Material que usé para planear la escena
│   ├── cuarto.jpeg                  Fotografía de mi cuarto
│   ├── imagen1.jpeg                 Boceto de la composición
│   └── Proyecto_Final_Blender_IS314.pptx
├── respaldos/                       Versiones anteriores de los archivos .blend
│   ├── 01_manzana/
│   ├── 02_libro/
│   ├── ...                          Una carpeta de respaldo por objeto
│   └── proyecto_final/              Versiones anteriores de la escena completa
├── vistas/                          PNG para revisar cada objeto individual
│   ├── 01_manzana_v002.png
│   ├── 02_libro_v001.png
│   ├── ...                          Vistas del resto de los modelos
│   └── 16_cuadro_tony_stark.png
└── proyecto_final/                  Escena reunida y archivos de entrega
    ├── cuarto_completo.blend
    ├── render_cuarto.png
    ├── Informe_Proyecto_Final_Blender_IS314.pdf
    ├── renders/
    │   ├── 01_frontal.png
    │   ├── 02_superior.png
    │   └── 03_lateral_derecho.png
    └── video/
        └── recorrido_cuarto.mp4
```

## Para qué sirve cada carpeta

- **`objetos/`**: guardo cada modelo como un archivo `.blend` independiente. Así puedo abrirlo sin cargar toda la habitación y revisar sus piezas y materiales.
- **`referencias/`**: están la foto real, el boceto y la presentación con las indicaciones del proyecto.
- **`respaldos/`**: conservo versiones anteriores mientras hago cambios. Me sirven para comparar el avance o recuperar un modelo si una modificación no queda bien. El historial de Git también deja registro de los avances que subo.
- **`vistas/`**: reúno imágenes PNG de los modelos individuales para ver rápidamente cómo quedó cada uno.
- **`proyecto_final/`**: contiene la habitación completa y los archivos preparados para presentar el resultado.

## Entregables finales

- **`cuarto_completo.blend`**: archivo editable de la escena completa.
- **`renders/`**: tres imágenes PNG de la habitación desde ángulos diferentes: frontal, superior y lateral derecho.
- **`render_cuarto.png`**: vista renderizada de la composición completa.
- **`recorrido_cuarto.mp4`**: video de 50 segundos, con vistas generales al comienzo y acercamientos a los objetos de la mesa al final. El recorrido se armó con paneos y acercamientos sobre los renders existentes.
- **`Informe_Proyecto_Final_Blender_IS314.pdf`**: informe con portada, introducción, conceptos, explicación del proyecto, imágenes del proceso y conclusión.

Los renders y el video sirven para mostrar la escena; el archivo `.blend` es el que permite abrirla y editarla en Blender. Preparé el proyecto con Blender 5.2.3 LTS.

## Cómo descargar y abrir el proyecto

Se pueden obtener todos los archivos desde el repositorio siguiendo estos pasos:

1. Abrir [el repositorio del proyecto](https://github.com/kevinhndz/blender_project).
2. Presionar el botón **Code** y elegir **Download ZIP** para descargar el proyecto completo, o clonar el repositorio con Git:

   ```bash
   git clone https://github.com/kevinhndz/blender_project.git
   ```

3. Si descargó el ZIP, extraerlo en su computadora.
4. Abrir la carpeta `proyecto_final` y abrir `cuarto_completo.blend` con Blender. También puede abrir los modelos individuales desde `objetos/`.

Las imágenes, el informe y el video están en `proyecto_final/`; las fotos, el boceto y la presentación de referencia están en `referencias/`. Así puede consultar tanto la escena editable como los materiales del proyecto.

## Avance y control de versiones

Fui guardando los objetos y avances en commits separados para que se pueda seguir el trabajo en GitHub. En los commits recientes primero subí la escena completa, sus renders y los respaldos; después agregué el informe y el video. Así queda claro qué archivos corresponden al modelado de la habitación y cuáles a la presentación final.
