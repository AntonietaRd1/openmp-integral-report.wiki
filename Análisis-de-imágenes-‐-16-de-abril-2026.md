## Introducción
La paralelización es una técnica utilizada en programación para ejecutar múltiples tareas de manera simultánea, aprovechando mejor los recursos del procesador. En lugar de realizar las operaciones de forma secuencial, donde cada proceso espera a que el anterior termine, la paralelización permite dividir el trabajo en varias partes que se ejecutan al mismo tiempo.

En esta actividad se implementa paralelización con el objetivo de optimizar el procesamiento de imágenes. Debido a que las operaciones sobre imágenes (como filtros, inversiones o desenfoques) suelen ser independientes entre sí, se pueden ejecutar en paralelo, reduciendo significativamente el tiempo total de ejecución del programa.


## Codigo Main

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <omp.h>
#include "lib_image.h"

#define NUM_THREADS 6

int main(){
    const double ST = omp_get_wtime();
    #pragma omp parallel
    {
        #pragma omp sections
        {
            #pragma omp section
            inv_img("inv_byn11", "./img/Arte.bmp"); // inv a blanco y negro
            #pragma omp section
            inv_img_color("inv_color1", "./img/Arte.bmp"); // inv a color
            #pragma omp section
            desenfoque("./img/Arte.bmp", "desenfoque", 151); // desenfoque a color 
            #pragma omp section            
            desenfoque_byn("./img/Arte.bmp", "desenfoque_byn", 151); // desenfoque a blanco y negro
            #pragma omp section
            inv_img_espejo("inv_colorE", "./img/Arte.bmp"); // inv horizontal a color
            #pragma omp section
            inv_img_espejo_byn("inv_bynE", "./img/Arte.bmp"); // inv horizontal a blanco y negro
        }    
    }
    const double STOP = omp_get_wtime();
    printf("Tiempo = %lf \n", (STOP - ST));
    return 0;
}
```


Este programa está desarrollado en lenguaje C y utiliza la librería OpenMP para implementar paralelización. A partir de distintas librerías creadas durante el curso, se aplican múltiples transformaciones a una imagen de entrada.

- Inversión de imagen horizontal en escala de grises  
- Inversión de imagen vertical en escala de grises  
- Desenfoque con un kernel definido en escala de grises  
- Inversión de imagen horizontal a color  
- Inversión de imagen vertical a color  
- Desenfoque con un kernel definido a color

Cada una de estas funciones modifica la imagen según el procesamiento requerido. Gracias al uso de la directiva #pragma omp sections, cada operación se ejecuta en paralelo como una sección independiente. Esto permite que múltiples transformaciones se realicen simultáneamente, reduciendo el tiempo total de ejecución en comparación con una implementación secuencial.

De las imagen las que utilizaron son las siguientes con sus especificaciones:

- Imágenes 1: prueba1, 46mb, 4928x3264
- Imágenes 2: Test, 48mb, 4096x4096
- Imágenes 3: Arte, 24mb, 2480x3508

y las especificaciones de los equipos en los que se ejecutan son las siguientes
<img width="993" height="273" alt="image" src="https://github.com/user-attachments/assets/660e9bb0-cb2e-4244-9c01-6d7a20c6f42f" />


## Resultados
La gráfica obtenida a partir de los resultados experimentales muestra el rendimiento del programa en distintos equipos.

<img width="970" height="585" alt="image" src="https://github.com/user-attachments/assets/842a33f8-4c23-4f58-8956-bf45162b9c28" />


En el eje horizontal se representan las imágenes procesadas junto con el número de hilos (threads) utilizados en cada ejecución, mientras que en el eje vertical se muestran los tiempos de ejecución obtenidos.

A cada integrante se le asigna un color distinto para facilitar la visualización de los resultados. A partir de la gráfica, se puede observar que al incrementar el número de hilos, el tiempo de ejecución disminuye, evidenciando el beneficio de la paralelización.

Esto demuestra que el uso de múltiples threads permite ejecutar el programa de manera más eficiente, especialmente cuando se procesan varias imágenes o se aplican múltiples transformaciones, como en este caso donde se trabajó con tres imágenes diferentes.


 ## Análisis y conclusión

El análisis del rendimiento obtenido revela puntos críticos sobre la eficiencia del paralelismo a nivel de tareas (Task-Level Parallelism) utilizando la directiva #pragma omp sections:

- Eficiencia según la Carga de Trabajo: Se observa una correlación directa entre el tamaño de la imagen (medido en MB y resolución) y el beneficio de la paralelización. En imágenes de mayor peso como Test (48MB), la reducción de tiempo es más drástica al pasar de una ejecución secuencial a una paralela con 6 hilos, ya que la latencia de creación de hilos (overhead) es despreciable frente al tiempo de procesamiento de los píxeles.

- Escalabilidad y Limitantes de Hardware: La gráfica muestra que, aunque el tiempo disminuye en todos los casos, la tasa de mejora no es infinita. Esto se debe a dos factores:

   - Cuello de botella de Memoria (RAM): Al procesar imágenes de gran formato simultáneamente, el ancho de banda de la memoria se convierte en un recurso compartido.

   - Arquitectura del CPU: La diferencia de rendimiento entre los equipos de los integrantes radica en la frecuencia de reloj y el número de núcleos físicos versus lógicos. Un equipo con más núcleos reales podrá ejecutar las 6 secciones de código de forma verdaderamente independiente, mientras que uno con menos núcleos recurrirá al multithreading por tiempo compartido.

- Independencia de Tareas: La naturaleza de las funciones empleadas (inv_img, desenfoque, etc.) es ideal para #pragma omp sections. Dado que ninguna función depende del resultado de la otra (son transformaciones aisladas sobre el mismo archivo de origen o archivos de salida distintos), se evita la necesidad de mecanismos de sincronización como mutex o critical sections, maximizando el "Speedup".

La implementación de paralelismo mediante OpenMP en el procesamiento de imágenes digitales demuestra ser una estrategia altamente efectiva para reducir los tiempos de respuesta en sistemas computacionales. A partir de esta actividad, se concluye que:

- Optimización Tangible: La paralelización no solo es una mejora teórica, sino una necesidad práctica al manejar volúmenes de datos considerables (como imágenes de 4928x3264). La capacidad de ejecutar 6 transformaciones distintas en el tiempo que normalmente tomaría la más pesada de ellas representa un salto cualitativo en la eficiencia del software.

- Relación Software-Hardware: El rendimiento final está intrínsecamente ligado a la infraestructura. La variabilidad observada en los resultados de los distintos equipos subraya que el desarrollo de software de alto rendimiento debe considerar las capacidades de cómputo del usuario final para definir el número óptimo de hilos (NUM_THREADS).

- Viabilidad del Modelo de Secciones: El uso de #pragma omp sections es una solución robusta y de baja complejidad para algoritmos donde las tareas son heterogéneas pero independientes. Para este proyecto, permitió una organización limpia del código y una explotación inmediata de los recursos multi-core del procesador.

En resumen, la transición de un paradigma secuencial a uno paralelo permitió transformar un proceso intensivo en cómputo en una operación ágil, validando la importancia de las técnicas de computación paralela en el procesamiento de señales y datos visuales.

