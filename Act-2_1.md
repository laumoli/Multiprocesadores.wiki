# **Laura Patricia Carrasco Molina**
# **A01731531**
# **Actividad 2.1**

## **Introducción**
Desarrollar un programa en c que a través de threads permita cambiar una imagen a color en escala de grises además de a) invertir con respecto a la horizontal y b) vertical de la imagen. Como evidencia de la actividad deberá entregar un reporte de los detalles de su experimento para una imagen .bmp normal (700x700) y gran formato (más de 2000 pixeles en ancho o alto). Use malloc para mejorar el tiempo de ejecución de su programa
## **Desarrollo**

Para desarrollar esta actividad, se elaboró un programa con dos funciones. Una de estas para realizar el punto a de la actividad y la otra para el punto b. Se aplicó paralelización usando las directivas:

#pragma omp parallel
#pragma omp for schedule(dynamic)

El primer paso fue determinar la imagen de entrada y la de salida. Para esta actividad, se utilizó una imagen pequeña y una grande. 

![f7](https://user-images.githubusercontent.com/84928665/200097156-60579b1d-871a-407b-b110-a37900035c91.jpg)
![sodapdf-converted](https://user-images.githubusercontent.com/84928665/200097158-86540e25-4251-4dd0-917d-6315055d1531.jpg)

Posteriormente, se copió el header de la imagen original en la nueva imagen. Esto se hizo mediante un ciclo for y un arreglo.
 
A continuación, se determinó el ancho y alto de la imagen de entrada y se obtuvo un valor n. El valor n equivale a la multiplicación de ancho x alto.

Mediante un nuevo ciclo for se obtuvo los datos de cada píxel de la imagen original y se almacenaron en un arreglo. Estos valores se multiplicaron por constantes para poder tener una imagen en escala de grises.
 
Finalmente, con dos ciclos for se hizo un recorrido a lo largo del alto de la imagen y empezando desde el ancho de esta para copiar sus valores en la nueva imagen de salida. De esta manera, la imagen queda invertida horizontalmente. 
 
El procedimiento para invertir verticalmente fue similar; sin embargo, al momento de almacenar la imagen original en un arreglo, se empezó por la última posición de este.

Los resultados fueron favorables y estos se pueden ver en la sección de código
















Resultados
A continuación, se presentan los resultados obtenidos con una imagen pequeña y una grande
 
Imagen original pequeña
 
Imagen invertida horizontalmente
 
 
Imagen invertida verticalmente
 
Imagen original grande
 


