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

| # Actividad  | Virtual Machine (Mío)    | Laptop Lenovo (Mío) |Virtual Machine   ()  | Laptop Lenovo () |
|    :----:                |     :----:          |     :----:    | :----:     |  :----:   |
| Actividad 1.4 (6 threads)| 0.000859 s          | 0.006 s       |    26.46 s        |     19.84 s       |
| Actividad 1.5 (1,000,000 pasos)| 0.003697 s          | 0.007 s      |0.540605 s              | 0.50992             |

## Resultados por actividad

En esta sección se presentan los resultados de cada actividad, así como las imágenes obtenidas en las últimas dos.

### Actividad 1.3

![Captura de pantalla_20221122_110036](https://user-images.githubusercontent.com/84928665/203376379-cd293265-0118-4d7a-a334-006ad017ce9e.png)
![Captura de pantalla_20221122_110048](https://user-images.githubusercontent.com/84928665/203376399-490b4971-3594-4c94-9dea-f7cc88d47d04.png)

### Actividad 1.4
![Captura de pantalla_20221122_110128](https://user-images.githubusercontent.com/84928665/203376419-63783040-cdc3-4cc0-9b96-bdfa366ac371.png)

### Actividad 1.5

![Captura de pantalla_20221122_110210](https://user-images.githubusercontent.com/84928665/203376444-59486aeb-f687-4b65-9ccb-86ec466e7638.png)

### Actividad 2.1
![f7](https://user-images.githubusercontent.com/84928665/203373348-0267fec8-86dd-4c3e-aec2-acdefeec3f6c.jpg)

![sodapdf-converted (1)](https://user-images.githubusercontent.com/84928665/203374894-efdf1f94-cf34-4bfd-bad5-95394ca2246c.jpg)

![lena_color](https://user-images.githubusercontent.com/84928665/203373473-a8d9d0e9-36c4-4488-a60b-271a8a708181.jpg)

![lena_mirror](https://user-images.githubusercontent.com/84928665/203373551-4adc1f08-ed80-4dd9-a728-caf0c69bd648.jpg)

### Actividad 2.2

![blur_rotation_gif](https://user-images.githubusercontent.com/84928665/203373996-dda6fdf4-b9bc-4ce0-9020-eea01d99cd2e.gif)


