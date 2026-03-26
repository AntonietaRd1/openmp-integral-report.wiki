# Tiempos de Ejecución con OpenMP

## Introducción

El tiempo de ejecución es una métrica fundamental en programación que permite medir cuánto tarda un programa en completar una tarea específica. Este indicador es clave para evaluar el desempeño de un algoritmo, ya que no solo refleja la rapidez con la que se obtiene un resultado, sino también la eficiencia en el uso de los recursos del sistema. En aplicaciones de alto rendimiento, como simulaciones científicas o procesamiento de grandes volúmenes de datos, incluso pequeñas mejoras en el tiempo de ejecución pueden traducirse en importantes ahorros de tiempo, energía y costos computacionales.

En el contexto de la **programación paralela**, como la que se implementa con OpenMP, medir el tiempo de ejecución cobra aún mayor relevancia. Esto se debe a que el objetivo principal del paralelismo es dividir un problema en múltiples partes que puedan ejecutarse simultáneamente mediante el uso de varios hilos (*threads*). Analizar el tiempo de ejecución permite determinar qué tan efectiva es esta división del trabajo, evaluar si realmente se está aprovechando el hardware disponible (como múltiples núcleos del procesador) y observar cómo escala el rendimiento al incrementar el número de hilos. Además, este análisis facilita la detección de cuellos de botella, como secciones de código que no se paralelizan correctamente o generan sobrecarga, y permite comparar el desempeño entre implementaciones secuenciales y paralelas.

Para llevar a cabo estas mediciones de manera precisa, se utilizan funciones especializadas como `omp_get_wtime()`, proporcionada por OpenMP. Esta función devuelve el tiempo actual en segundos con alta resolución, lo que permite registrar el instante antes y después de ejecutar una sección del código. Al calcular la diferencia entre estos dos valores, se obtiene el tiempo total de ejecución del bloque analizado. Este método es ampliamente utilizado debido a su simplicidad y precisión, lo que lo convierte en una herramienta esencial para el análisis y optimización del rendimiento en programas paralelos.

## Codigo

```#include <stdio.h>
#include <omp.h>
static long num_pasos=1.9e9;
double paso;
#define NUM_THREADS 500
void main(){
 int i, nthreads;
 double pi, sum[NUM_THREADS]; 
 paso=1.0/(double) num_pasos;
 omp_set_num_threads(NUM_THREADS);
 const double ST = omp_get_wtime();
#pragma omp parallel
 {
  int i, id, nthrds;
  double x;
  id = omp_get_thread_num();
  nthrds = omp_get_num_threads();
  if (id==0) nthreads=nthrds;
  
  for (i=id, sum[id]=0.0;i<num_pasos;i=i+nthrds)
  {
    x=(i+0.5)*paso;
    sum[id]+=4.0/(1.0+x*x);
  }
 }
 
 for (i=0,pi=0.0;i<nthreads;i++)
 {
   pi+=sum[i]*paso;
 }
   printf("pi = (%lf)\n",pi); 
   const double STOP = omp_get_wtime();
   printf("Tiempo = %lf \n", (STOP - ST));
}
```

Este programa en C utiliza OpenMP para calcular una aproximación del valor de π mediante integración numérica, dividiendo el trabajo entre múltiples hilos para mejorar el rendimiento. Primero, define un número muy grande de pasos (`num_pasos`) para aumentar la precisión del cálculo y establece el número de *threads* a utilizar. Luego, calcula el tamaño de cada paso y mide el tiempo de inicio con `omp_get_wtime()`. Dentro de la región paralela (`#pragma omp parallel`), cada hilo obtiene su identificador (`id`) y el total de hilos (`nthrds`), y se encarga de procesar una parte del total de iteraciones distribuyendo el trabajo de forma intercalada. En cada iteración, se evalúa una función matemática que corresponde a la integral de \(4/(1+x^2)\), acumulando resultados parciales en un arreglo compartido (`sum`). Una vez finalizada la ejecución paralela, el programa combina los resultados de todos los hilos para obtener el valor final de π, imprime el resultado y calcula el tiempo total de ejecución restando el tiempo inicial al final, lo que permite evaluar el rendimiento del programa al utilizar paralelismo.

## Resultados
Los resultados obtenidos al realizar las distintas pruebas en tres equipos diferentes se presentan a continuación. 
<img width="737" height="437" alt="grafica_estadisticas" src="https://github.com/user-attachments/assets/2f67617b-66b8-4c78-9647-91d86223d1c5" />
Para este análisis, se utilizaron un total de 12 configuraciones distintas de threads, las cuales sirvieron como base de comparación para evaluar el rendimiento del programa durante su ejecución. Cada una de estas configuraciones permitió observar cómo varía el tiempo de ejecución en función del número de hilos utilizados, lo cual es fundamental para analizar la eficiencia del paralelismo implementado.

El procedimiento fue replicado en los tres equipos con el objetivo de obtener resultados más completos, consistentes y representativos, considerando posibles diferencias en el hardware, como el número de núcleos, la capacidad de procesamiento y la gestión de hilos. Esto permitió identificar patrones de comportamiento y validar los resultados obtenidos.

A partir de estas ejecuciones, los datos recopilados fueron organizados de manera estructurada en la tabla mostrada, facilitando su análisis, comparación e interpretación. De esta forma, se logra una mejor comprensión del impacto que tiene el número de *threads* en el rendimiento del programa y se sientan las bases para determinar una configuración óptima.

Los resultados obtenidos en los distintos equipos es con al siguientes especificaciones en los distintos sistemas:
<img width="1346" height="150" alt="tabla_tiempos" src="https://github.com/user-attachments/assets/e9ce4ed1-8bd1-40ad-a759-47867ff8275b" />

Esto se respalda además con la imagen que muestra el rendimiento del equipo, en la cual se puede observar claramente el comportamiento de los hilos durante la ejecución. Dicha visualización evidencia una verdadera ejecución en paralelo, ya que múltiples núcleos trabajan simultáneamente, confirmando el aprovechamiento eficiente de los recursos del sistema.

<img width="992" height="178" alt="imagen_2026-03-26_120459328" src="https://github.com/user-attachments/assets/0f430cf5-15cd-4db3-8fed-5e92d0e8207c" />

 ## 📈 Análisis y conclusión

Con base en todos los datos recopilados y en la comparación de los resultados obtenidos en los tres equipos donde se realizaron las pruebas, se determinó que el número óptimo de threads para la ejecución de la integral numérica es de 440. Este valor representa el mejor equilibrio entre el aprovechamiento del paralelismo y el tiempo de ejecución, ya que permite maximizar el rendimiento del programa sin incurrir en una sobrecarga innecesaria de hilos.

A medida que se incrementa el número de threads, el tiempo de ejecución tiende a disminuir debido a la distribución del trabajo entre múltiples núcleos; sin embargo, a partir de cierto punto, el rendimiento deja de mejorar significativamente e incluso puede degradarse. Esto se debe a factores como la sobrecarga en la gestión de hilos, la competencia por recursos compartidos y las limitaciones del hardware.

En este caso, se observó que utilizar 440 threads proporciona el mejor desempeño general entre todas las configuraciones probadas, logrando una ejecución eficiente y estable en los diferentes equipos analizados. Este resultado confirma la importancia de encontrar un punto óptimo en la paralelización, en lugar de simplemente aumentar el número de hilos sin un análisis previo.