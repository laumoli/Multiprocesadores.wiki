# Introducción 

Para poder desarrollar este proyecto, se siguieron las siguientes instrucciones:

Usar algun servicio de cómputo en la nube que permita usar como sistema operativo linux. En el servidor creado desarrolle todas las actividades que se realizaron durante el curso en las que está involucrado OpenMP  (actividades 1.3, 1.4, 1.5, 2.1 y 2.2) y ejecutelas. Compare los resultados de su equipo, con respecto al servidor que tiene en operación.

Desarrolle un reporte en github con cada paso en la configuración del servicio solicitado, así como en la ejecución y descarga de archivos de los programas empleados.

## Desarrollo

Para poder realizar esta actividad primero fue necesario crear una computadora en la nube, esto se hizo mediante Google Cloud siguiendo las instrucciones que se encuentran en las diapositivas en Canvas.

La máquina virtual que se creó tiene como sistema operativo Ubuntu 20.04 LTS. Con 10 gb de almacenamiento. La cual se ve de la siguiente manera:

![Captura de pantalla_20221121_102920](https://user-images.githubusercontent.com/84928665/203221743-5245326c-5220-4eef-9420-acdac7b94630.png)

Posteriormente, se instaló gcc mediante la siguiente línea:

`sudo apt-get install gcc`

A continuación, se abrió una terminal con SSH y se enviaron los archivos mediante la siguiente opción:

![Captura de pantalla_20221121_105355](https://user-images.githubusercontent.com/84928665/203225272-4dfc2f25-9a55-4b77-8585-a1ae7b2ca1ba.png)

En el siguiente paso, se ejecutaron todos los códigos y se obtuvieron los tiempos que tomó cada aplicación en correr. Los cuales fueron los siguientes:

![Captura de pantalla_20221121_092232](https://user-images.githubusercontent.com/84928665/203225688-c134a8b5-d1a2-474b-bad4-bb7432bf51ff.png)

![Captura de pantalla_20221121_093751](https://user-images.githubusercontent.com/84928665/203225903-d00f658f-7573-4d3f-852c-53036b193116.png)

## Resultados

A continuación, se muestra la comparación de resultados entre la máquina virtual y mi equipo de cómputo (Laptop Lenovo), el cual tiene las siguientes características:

* AMD Ryzen 7 5700U with Radeon Graphics 1.80 GHz
* RAM: 12 GB
* Sistema Operativo: Windows 11 Home

![laptop](https://user-images.githubusercontent.com/84928665/203229529-d62c59a9-6b31-4d2e-9fb2-a7c0f7a476b4.jpg)

Los tiempos obtenidos por la máquina virtual y el equipo físico se presentan en la siguiente tabla:

| # Actividad  | Virtual Machine     | Laptop Lenovo |
|    :----:    |     :----:          |     :----:    |
| Actividad 1.3| 0.000859 s          | 0.006 s       |
| Actividad 1.4| 0.003697 s          | 0.007 s      |
| Actividad 1.5| 0.017502 / 0.004457 s| 0.03 / 0.008 s      |
| Actividad 2.1| 0.320356 s          | 1.67 s      |
| Actividad 2.2| 3.546720 s          | 5.488 s      |

De igual manera, se compararon los resultados de las actividades 1.4 y 1.5 con el compañero Manuel Amadeo Villarreal González y estos fueron los tiempos obtenidos por cada quien.

| # Actividad  | Virtual Machine (Mío)    | Laptop Lenovo (Mío) |Virtual Machine   (Amadeo)  | Laptop Lenovo (Amadeo) |
|    :----:                |     :----:          |     :----:    | :----:     |  :----:   |
| Actividad 1.4 (6 threads)| 0.000859 s          | 0.006 s       |    26.46 s        |     19.84 s       |
| Actividad 1.5 (1,000,000 pasos)| 0.003697 s          | 0.007 s      |0.540605 s              | 0.50992             |

## Resultados por actividad

En esta sección se presentan los resultados de cada actividad, así como las imágenes obtenidas en las últimas dos.

### Actividad 1.3

Para esta actividad se ejecutó el código con 3,6,9,12,15 y 18 threads y se realizaron gráficas mostrando la manera en que se ejecutó la aplicación para cada cantidad de threads.

![Captura de pantalla_20221122_110036](https://user-images.githubusercontent.com/84928665/203376379-cd293265-0118-4d7a-a334-006ad017ce9e.png)
![Captura de pantalla_20221122_110048](https://user-images.githubusercontent.com/84928665/203376399-490b4971-3594-4c94-9dea-f7cc88d47d04.png)

### Actividad 1.4

Para el desarrollo de esta actividad se ejecutó un programa que permite calcular el área bajo la curva de una función en específico, desde x = 0 a x = 1, dividido en 100,000,000,000 pasos. De igual manera, se realizaron varias ejecuciones utilizando un número diferente de threads en cada caso con el objetivo de determinar la cantidad de threads óptima para esta aplicación. Una vez obtenidos los resultados, se realizó una gráfica para representar visualmente el desempeño del programa.

![Captura de pantalla_20221122_110128](https://user-images.githubusercontent.com/84928665/203376419-63783040-cdc3-4cc0-9b96-bdfa366ac371.png)

### Actividad 1.5

Para esta actividad se desarrollaron los siguientes programas:

1) Velocidad de lecto-escritura de la memoria RAM de su equipo mediante threads en comparación con la caché
![Captura de pantalla_20221122_111552](https://user-images.githubusercontent.com/84928665/203379135-39b3a2f4-5fcf-45d2-b21a-2dc75d1f729b.png)

2) Velocidad de lecto-escritura del disco duro de su equipo mediante threads en comparación con la caché
![Captura de pantalla_20221122_111601](https://user-images.githubusercontent.com/84928665/203379153-b142aa73-e857-438f-8965-f914ba8aca61.png)

3) La operación matemática (exponencial, potencia, trigonométrica, etc.) más lenta en comparación con la suma
![Captura de pantalla_20221122_110210](https://user-images.githubusercontent.com/84928665/203376444-59486aeb-f687-4b65-9ccb-86ec466e7638.png)

### Actividad 2.1

Para esta actividad, se aplicó un efecto de mirroring e inverting a dos imágenes de diferente tamaño, asi como la conversión de color a escala de grises. El primer paso fue determinar la imagen de entrada y la de salida. Para esta actividad, se utilizó una imagen pequeña y una grande. Posteriormente, se copió el header de la imagen original en la nueva imagen. Esto se hizo mediante un ciclo for y un arreglo.

A continuación, se determinó el ancho y alto de la imagen de entrada y se obtuvo un valor n. El valor n equivale a la multiplicación de ancho x alto.

Mediante un nuevo ciclo for se obtuvo los datos de cada píxel de la imagen original y se almacenaron en un arreglo. Estos valores se multiplicaron por constantes para poder tener una imagen en escala de grises.

Finalmente, con dos ciclos for se hizo un recorrido a lo largo del alto de la imagen y empezando desde el ancho de esta para copiar sus valores en la nueva imagen de salida. De esta manera, la imagen queda invertida horizontalmente.

El procedimiento para invertir verticalmente fue similar; sin embargo, al momento de almacenar la imagen original en un arreglo, se empezó por la última posición de este. Los resultados fueron favorables y estos se pueden ver en la sección de código, ya que en esta sección no se pueden incluir archivos .bmp

![f7](https://user-images.githubusercontent.com/84928665/203373348-0267fec8-86dd-4c3e-aec2-acdefeec3f6c.jpg)

![sodapdf-converted (1)](https://user-images.githubusercontent.com/84928665/203374894-efdf1f94-cf34-4bfd-bad5-95394ca2246c.jpg)

![lena_color](https://user-images.githubusercontent.com/84928665/203373473-a8d9d0e9-36c4-4488-a60b-271a8a708181.jpg)

![lena_mirror](https://user-images.githubusercontent.com/84928665/203373551-4adc1f08-ed80-4dd9-a728-caf0c69bd648.jpg)

![sodapdf-converted (1)](https://user-images.githubusercontent.com/84928665/203380291-0c103fe3-4a40-45f6-99ac-bbd004e90822.jpg)


### Actividad 2.2

Para esta actividad se realizaron diferentes funciones: kernel3(), kernel9(), kernel15(), kernel23(), kernel29() y kernel35(). En cada una de estas se aplicó un diferente nivel de blurring, dependiendo del kernel que se aplicó en cada caso. Siendo el kernel de 35 el que logró un mayor efecto.

El primer paso para cada función fue determinar la imagen de entrada y la de salida. Para los resultados presentados en esta actividad se utilizó una imagen de tamaño mediano. Posteriormente, se copió el header de la imagen original en la nueva imagen. Esto se hizo mediante un ciclo for y un arreglo. A continuación, se determinó el ancho y alto de la imagen de entrada y se obtuvo un valor n. El valor n equivale a la multiplicación de ancho x alto. Mediante un nuevo ciclo for se obtuvo los datos de cada píxel de la imagen original y se almacenaron en un arreglo. Estos valores se multiplicaron por constantes para poder tener una imagen en escala de grises. Posteriormente, se creó el kernel a utilizar en cada caso. Cada espacio de este se llenó con el equivalente a 1/(nxn) donde n es el tamaño del kernel. Con estos kernel, se hizo un recorrido a lo largo de la imagen y se multiplicó el valor almacenado en el arreglo de entrada por el promedio obtenido con el kernel. Finalmente, con dos ciclos for se hizo un recorrido a lo largo del alto de la imagen y del ancho de esta para modificar sus valores en la nueva imagen de salida y poder rotarla 90º y 180ª, creando dos nuevas imágenes con estos ciclos. De esta manera, la imagen queda borrosa en la salida y con dos tipos de rotaciones. Cabe destacar que todas estas funciones se realizaron en paralelo gracias a las directivas:

#pragma omp parallel #pragma omp sections

Esto permitió correr el programa una sola vez y generar todas las imágenes.

Finalmente se creó un gif con todas las imágenes obtenidas y en este se puede observar como, poco a poco, el efecto blurring es mayor.

Para esta actividad, se aplicó un efecto de blur a una imagen y se aplicó rotación a 90º y 180º. Posteriormente, con varias imágenes se creó un gif y quedó de la siguiente manera:

![blur_rotation_gif](https://user-images.githubusercontent.com/84928665/203373996-dda6fdf4-b9bc-4ce0-9020-eea01d99cd2e.gif)

## Conclusión

Después de ejecutar todas los códigos aquí presentados en la máquina virtual, pude darme cuenta que la velocidad de ejecución fue más rápida en la máquina virtual que en mi equipo físico. Esto puede deberse a las características de la máquina virtual que facilitaron desarrollarlos en menor tiempo.
