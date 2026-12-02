# Mi cuarto en Blender

Este es mi proyecto final de IS-314, Fundamentos de Informática Gráfica. La idea es
crear un pequeño diorama en Blender basado en mi propio cuarto, especialmente en
el espacio donde tengo la computadora y mis cosas de uso diario.

Elegí este lugar porque es parte de mi vida cotidiana y quería representar algo
personal. Mi referencia principal es una foto que tomé de mi cuarto. También tengo
un boceto de esa misma vista para guiar la distribución de los objetos y los colores.

## La idea de la escena

El centro de la composición será la mesa de madera con cajones. Encima estarán la
computadora portátil, el monitor y los accesorios, colocados de forma parecida a la
foto. La silla irá al frente; la pizarra, a la izquierda; y el cuadro de Tony Stark,
en la pared, junto a la cortina.

Quiero conservar los colores que identifican este espacio: la madera oscura del
mueble, las paredes grises, la silla beige y los tonos azules, turquesas y crema de
la cortina. Las paredes, el piso y una base completarán el diorama.

Los objetos que tengo previstos son:

1. Computadora.
2. Monitor.
3. Teclado 
4. Mouse.
5. Audífonos.
6. Apple Watch.
7. Taza.
8. Marcador.
9. Cuadro de Tony Stark: “Proof That Tony Stark Has a Heart”.
10. Pizarra.
11. Mesa de madera con cajones.
12. Silla.
13. Frasco de gel.
14. Peine.
15. Manzana.
16. Libro con portada de cómic.

Así tengo previstos dieciséis objetos diferentes, además de los elementos que
formarán el escenario. Los iré preparando por separado antes de reunirlos.

## Cómo organizo el proyecto

```text
blender_project/
├── README.md
├── .gitignore
├── objetos/                         Modelos individuales y editables en Blender
│   ├── 01_manzana.blend
│   └── 02_libro.blend
├── referencias/                     Foto, boceto y presentación de la asignación
│   ├── cuarto.jpeg
│   ├── imagen1.jpeg
│   └── Proyecto_Final_Blender_IS314.pptx
├── respaldos/                       Versiones guardadas de cada modelo
│   ├── 01_manzana/
│   │   └── v001.blend
│   └── 02_libro/
│       ├── v001.blend
│       └── v002.blend
├── vistas/                          Imágenes PNG para revisar los modelos
│   ├── 01_manzana_v002.png
│   ├── 02_libro_v001.png
│   └── 02_libro_comic_book.png
└── proyecto_final/                  Carpeta prevista para reunir la escena al final
```

En **objetos** guardo un archivo `.blend` por cada modelo. Esto permite abrirlo por
separado, identificar sus piezas y revisar cómo está construido, sus materiales y
sus modificadores.

En **referencias** guardo la foto real de mi cuarto (`cuarto.jpeg`), el boceto de la
composición (`imagen1.jpeg`).

En **respaldos** conservo versiones de los modelos. Es importante tenerlas para
recuperar una versión anterior si un cambio no funciona o si necesito comparar el
avance. Los nombres `v001`, `v002` y los siguientes permiten distinguirlas. El
historial de Git también registra los cambios que voy guardando en commits.

En **vistas** guardo los renders en formato PNG. Me ayudan a revisar la forma, los
colores y la apariencia de cada objeto sin tener que abrir Blender. Son vistas de
avance; todavía no son los renders de la escena completa.

Al final reuniré todos los objetos en **proyecto_final**, donde guardaré el archivo
`.blend` de la habitación completa y los entregables finales: las tres vistas, el
video y el informe PDF. Por ahora esa carpeta está reservada localmente y todavía
no contiene archivos; Git la mostrará cuando agregue su contenido.



