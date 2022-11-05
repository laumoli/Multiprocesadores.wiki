**# Laura Molina A01731531**
**# Laura Patricia Carrasco Molina**
**# A01731531**
**# Actividad 2.2**
## **Introducción **

Usando dos diferentes imágenes (<700 pixeles por lado y >2000 pixeles por lado) realizar el efecto de desenfoque y rotación de la imagen. Debe de paralelizar la tarea y compara el tiempo de ejecución con respecto a la tarea realizada sin el uso de threads. Como resultado de su proceso, debe generar 2 archivos .gif (usando algún servicio en la red), con los archivos generados. Al menos 20 imágenes dentro de cada .gif. Deberá entregar un reporte con los resultados obtenidos y el código empleado para las pruebas

## **Desarrollo**

Para esta actividad se realizaron diferentes funciones: kernel3(), kernel9(), kernel15(), kernel23(), kernel29() y kernel35(). En cada una de estas se aplicó un diferente nivel de blurring, dependiendo del kernel que se aplicó en cada caso. Siendo el kernel de 35 el que logró un mayor efecto.

El primer paso para cada función fue determinar la imagen de entrada y la de salida. Para los resultados presentados en esta actividad se utilizó una imagen de tamaño mediano.
Posteriormente, se copió el header de la imagen original en la nueva imagen. Esto se hizo mediante un ciclo for y un arreglo.
A continuación, se determinó el ancho y alto de la imagen de entrada y se obtuvo un valor n. El valor n equivale a la multiplicación de ancho x alto.
Mediante un nuevo ciclo for se obtuvo los datos de cada píxel de la imagen original y se almacenaron en un arreglo. Estos valores se multiplicaron por constantes para poder tener una imagen en escala de grises.
Posteriormente, se creó el kernel a utilizar en cada caso. Cada espacio de este se llenó con el equivalente a 1/(nxn) donde n es el tamaño del kernel.
Con estos kernel, se hizo un recorrido a lo largo de la imagen y se multiplicó el valor almacenado en el arreglo de entrada por el promedio obtenido con el kernel.
Finalmente, con dos ciclos for se hizo un recorrido a lo largo del alto de la imagen y del ancho de esta para modificar sus valores en la nueva imagen de salida y poder rotarla 90º y 180ª, creando dos nuevas imágenes con estos ciclos.
De esta manera, la imagen queda borrosa en la salida y con dos tipos de rotaciones.
Cabe destacar que todas estas funciones se realizaron en paralelo gracias a las directivas:

#pragma omp parallel
#pragma omp sections

Esto permitió correr el programa una sola vez y generar todas las imágenes.

Finalmente se creó un gif con todas las imágenes obtenidas y en este se puede observar como, poco a poco, el efecto blurring es mayor.

**## Resultados**

Las imágenes que resultaron de este programa se encuentran en la sección de código, así como el gif creado.