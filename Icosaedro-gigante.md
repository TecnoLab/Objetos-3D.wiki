![](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-02.png)

# Icosaedro gigante

Diseños 3D y documentación del icosaedro gigante construido en los cursos del programa [#Breakers](http://www.fundacionorange.es/fablabs/breakers/) de la **Fundación Orange**

![](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/Logo-breakers.jpg)

[Acceso al repositorio con los ficheros](https://github.com/TecnoLab/Objetos-3D/tree/master/2016-12-23-Icosaedro-gigante)

## Introducción

El [icosaedro](https://es.wikipedia.org/wiki/Icosaedro) es un poliedro regular de 20 caras, y uno de los 5 [sólidos platónicos](https://es.wikipedia.org/wiki/S%C3%B3lidos_plat%C3%B3nicos)

En los [cursos de Breakers](https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/wiki), construimos un **icosaedro gigante**, de casi 2m de diámetro, formado a partir de listones de madera de 10mm de diámetro y 1m de longitud

Utilizamos el [mismo tipo de piezas que las del domo](https://github.com/TecnoLab/domocraft/wiki), para la unión entre los listones

## Modelo 3D del icosaedro

Modelos 3D en FreeCAD del icosaedro, para entender sus **propiedades geométricas y constructivas**. Como ejemplo, se ha usado un icosaedro de aristas de 1m. Para construir icosaedors de otros diámetros sólo hay que **modificar la longitud de las aristas**

### Modelo alámbrico o geométrico

El **modelo geométrico** está formado por líneas unidas. Permite realizar mediciones fácilmente, y comprender las propiedades geométricas del icosaedro. Todas las aristas son de la misma longitud.

![](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-03.png)

### Modelo de superficies

En este modelo se muestran las caras que componen el icosaedro. Permite ver muy rápidamente las construcciones geométricas: **Triángulos** y **Pentágonos**

![](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-04.png)

### Modelo de construcción

En este modelo se muestra el icosaedro construido con las **piezas imprimibles en 3D** y **listones cilíndricos**. Todas los elementos tienen espesor, a diferencia de los anteriores

![](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-05.jpg)

Se utilizan **Nodos pentagonales** para las uniones de las varillas en cada vértice, aunque también se pueden utilizar los hexagonales del domo, dejando sin conectar el sexto. Al ser uniones articuladas funcionan igual las de 5 que las de 6.

| [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-06.png|width=300px]] | [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-07.png|width=300px]]
|------------------|-----------------

En el nodo pentagonal se encajan unos **tetones con cabeza esférica**:

![](https://github.com/TecnoLab/domocraft/raw/master/images/domo-11.png)

Como aristas del icosaedro, se usan **listones cilíncricos** de madera de Haya de **10mm de diámetro**. En cada extremo se acopla un tetón. Se unen mediante un **tornillo M3x10** que hace de prisionero. Cada tetón lleva empotrada una **tuerca M3** para atornillar el prisionero:

| [[https://github.com/TecnoLab/domocraft/raw/master/images/domo-14.png|width=300px]] | [[https://github.com/TecnoLab/domocraft/raw/master/images/domo-15.png|width=300px]]
|-------|-------

La unión teton-nodo es un **sistema de rótula**, que permite que las varillas se muevan con dos grados de libertad. De esta forma se absorben las tolerancias, y el montaje es más fácil

Los tetones se introducen en los nodos ejerciendo presión

## Listado de materiales

Todo el **listado de materiales** se encuentra en el propio archivo de FreeCAD:

![](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-8.png)

Los **elementos necesarios** son:
* **Piezas impresas en 3D**:
 * Nodos pentagonales: 12
 * Tetones: 60

* **Tornillería**:
 * Tornillos M3 x 10mm: 60
 * Tuercas M3: 60

* **Varillas de madera** de Haya de 10mm, y 1m de largo: 30

Estas varillas se pueden encontrar en **Leroy Merlin** y **CMB bricolaje**

## Montaje del icosaedro

Esta es la **planta** (vista superior) del icosaedro:

![](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-09.jpg)

A partir de ella obtenemos el **plano de refencia** para su montaje:

![](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-plano-01.png)

La estructura se descompone en *2 pentágonos de referencia*, el superior y el inferior, que se usen mediente 10 varillas laterales inclinadas. Luego se pone la tapa superior, y finalmente la inferior

**Para montar el icosaedro seguimos los siguientes pasos**:

|  Imagen  |  Descripción |
|----------|--------------|
| [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-plano-02.png|width=300px]] | **Paso 1**: Montaje del pentágono inferior, apoyado en el suelo  |
| [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-plano-03.png|width=300px]] | **Paso 2**: Sobre el inferior, hacemos otro pentágono, pero rotado con respecto al inferior, de forma que sus vértices sobresalgan por el punto medio de las aristas del inferior  |
| [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-plano-04.png|width=300px]] | **Paso 3**: Colocar las varillas laterales. Por cada vértice del pentágono inferior salen 2 varillas hacia dos vértices del pentágono superior. El pentágono superior quedará levantado a una altura del suelo |
| [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-plano-05.png|width=300px]] | **Paso 4**: Sobre el suelo, crear una estrella con 5 varillas y un conector pentagonal en el centro  |
| [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-plano-06.png|width=300px]] | **Paso 5**: Colocar la estrella sobre el pentágono superior, formando un tejado  |
| [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-plano-07.png|width=300px]] | **Paso 6**: Crear otra estrella con las últimas 5 varillas y el conector pentagonal, sobre el suelo   |
| [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-plano-08.png|width=300px]] | **Paso 7**: Colocar la estrella en el pentágono inferior. Para ello inclinar el icosaedro de forma que apoyo sobre una de las caras laterales. Ya tenemos nuestro icosaedro montado :-)  |


## Descarga de Piezas y ficheros

### Piezas imprimibles

| Fichero       | Descripción |
| ------------- |-------------|
| [hubs.fcstd](https://github.com/TecnoLab/domocraft/raw/master/hubs.fcstd) |  Nodo pentagonal. Fichero fuente, en **FreeCAD**  |
| [strutcap.fcstd](https://github.com/TecnoLab/domocraft/raw/master/strutcap.fcstd) | Tetón. Fichero fuente, en **FreeCAD**  |
| [hub-5.stl](https://github.com/TecnoLab/domocraft/raw/master/stl/hub-5.stl) |  Nodo pentagonal. Fichero para imprimir, **STL**  |
| [strutcap.stl](https://github.com/TecnoLab/domocraft/raw/master/stl/strutcap.stl) |  Tetón. Fichero para imprimir, **STL** |
| [hub-5.step](https://github.com/TecnoLab/domocraft/raw/master/step/hub-5.step) |  Nodo pentagonal. Fichero **STEP**  |
| [strutcap.step](https://github.com/TecnoLab/domocraft/raw/master/step/strutcap.step) |  Tetón. Fichero en **STEP**  |


### Ensamblaje del icosaedro

| Fichero       | Descripción |
| ------------- |-------------|
| [icosaedro-3D.fcstd](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/icosaedro-3D.fcstd) |  Icosaedro en 3D. Modelo geométrico, de superficies y constructivo. Fichero fuente, en **FreeCAD**  |
| [icosaedro-3D.step](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/step/icosaedro-3D.step) |  Icosaedro en 3D. Modelo de montaje. Fichero en **STEP**  |
| [icosaedro-3D.stl](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/stl/icosaedro-3D.stl) |  Icosaedro en 3D. Modelo de montaje. Fichero en **STL** |
| [icosaedro-plano-montaje.svg](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/svg/icosaedro-plano-montaje.svg) | Plano de referencia para el montaje (Planta). Formato SVG
| [icosaedro-plano-montaje.pdf](https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/svg/icosaedro-plano-montaje.pdf) | Plano de referencia para el montaje (Planta). Formato PDF

## Fotos

* [Album de fotos en Google](https://goo.gl/photos/AgWT2RdAjGvqaaWf7)

|  [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-10.jpg|width=400px]]   |  [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-11.jpg|width=400px]]  |
|-----|-----|
| [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-12.jpg|width=400px]]  |   [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-13.jpg|width=400px]]    |
| [[https://github.com/TecnoLab/Objetos-3D/raw/master/2016-12-23-Icosaedro-gigante/image/icosaedro-foto-14.jpg|width=400px]]  |      |

# Autor

![](https://github.com/TecnoLab/Objetos-3D/raw/master/wiki/LogoTecnolab.png)

* [Juan González (Obijuan)](https://github.com/Obijuan) -  [Tecnolab](http://tecnolab.larueca.info/) - La Rueca Asociación

# Licencia

![](https://github.com/TecnoLab/Objetos-3D/raw/master/wiki/attribution-share-alike-creative-commons-license.png)

[Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

# Créditos

Las piezas del icosaedro son un rediseño en **FreeCAD** de las [piezas domekit](http://www.thingiverse.com/thing:8985) creadas por [EFFALO](http://www.thingiverse.com/EFFALO/about)

# Enlaces

* [Icosaedro en Youmagine](https://www.youmagine.com/designs/huge-dodecahedron)
* [Freecad](http://www.freecadweb.org/)

