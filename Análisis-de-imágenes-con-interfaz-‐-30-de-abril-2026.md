## Introducción 
La paralelización es una técnica utilizada en programación para ejecutar múltiples tareas de manera simultánea, aprovechando mejor los recursos del procesador. En lugar de realizar las operaciones de forma secuencial, donde cada proceso espera a que el anterior termine, la paralelización permite dividir el trabajo en varias partes que se ejecutan al mismo tiempo.

En esta actividad se implementa paralelización con el objetivo de optimizar el procesamiento de imágenes. Debido a que las operaciones sobre imágenes (como filtros, inversiones o desenfoques) suelen ser independientes entre sí, se pueden ejecutar en paralelo, reduciendo significativamente el tiempo total de ejecución del programa.

La segunda parte de esta actividad se basa en implementar una interfaz la cual nos sirva para poder darle una utilidad al código realizado en la primera sección de la actividad 


## Codigo Main

```#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <omp.h>
#include "bmp_headers_v3.h"
#include "bmp_headers_v3_1.h"
#include "desenfoque.h"
#include "desenfoque_g.h"
#include "salec_proc.h"
#include "salec_proc_1.h"
#define NUM_THREADS 18


int main(){
    omp_set_num_threads(NUM_THREADS);

    #pragma omp parallel
    {
        #pragma omp sections
        {
            #pragma omp section
            inv_img("inv_1","Arte.bmp");
            #pragma omp section
            inv_img_color("inv_color_1","Arte.bmp");
            #pragma omp section
            desenfoque("Arte.bmp", "desenfoque", 27);
            #pragma omp section
            desenfoque_g("Arte.bmp", "desenfoque_g", 151);
            #pragma omp section
            espejo("inv_espejo","Arte.bmp");
            #pragma omp section
            espejo_bn("espejo_gris","Arte.bmp");
        }
    }
    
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
- Imágenes 2: Test. 48mb, 4096x4096
- Imágenes 3: Arte, 24mb, 2480x3508

y las especificaciones de los equipos en los que se ejecutan son las siguientes
<img width="993" height="273" alt="image" src="https://github.com/user-attachments/assets/660e9bb0-cb2e-4244-9c01-6d7a20c6f42f" />

## Interfaz
La interfaz realizada cuenta con la siguiente estructura:
<img width="952" height="517" alt="image" src="https://github.com/user-attachments/assets/5e5963fb-6c8c-4582-9a96-9a055acf94f8" />

En la cual se visualizan distintas funcionalidades, la primera parte se enfoque en la carga de imágenes las cuales se pueden poner hasta 10 imágenes para procesar a la vez, esto teniendo en cuenta que es el máximo pero siempre se pueden seleccionar menos de ese limite de imágenes, al igual que cuenta con la implementación de un botón para abrir el explorador de archivos y así tener otra opción de selección de  archivos

En la parte de seleccionar imágenes tenemos el espacio para arrastrar las imágenes y soltarlas en la venta, y entonces más abajo son cargadas. Además de la opción de arrastrar o soltar tus imágenes también puedes usar el botón de seleccionar archivos. 
Se importan el componente para la parte de arrastrar y seleccionar imágenes se importa el componente ImageDropZone en el archivo ImageProcesor.tsx
```
import ImageDropZone from "../../components/ImageDropZone/ImageDropZone";
```
Y se llama con la línea: 
```
<ImageDropZone files={files} onFilesAdded={addFiles} onRemoveFile={removeFile} />

```
El código del componente ImageDropZone es el siguiente: 
```
import { useRef } from "react";
import type { ChangeEvent, DragEvent } from "react";

interface ImageDropZoneProps {
  files: File[];
  onFilesAdded: (files: File[]) => void;
  onRemoveFile: (index: number) => void;
}

const acceptedExtensions = [".bmp"];

function ImageDropZone({ files, onFilesAdded, onRemoveFile }: ImageDropZoneProps) {
  const inputRef = useRef<HTMLInputElement | null>(null);

  const handleFiles = (fileList: FileList | null) => {
    if (!fileList) return;
    const selectedFiles = Array.from(fileList).filter((file) =>
      acceptedExtensions.some((extension) => file.name.toLowerCase().endsWith(extension))
    );
    if (selectedFiles.length > 0) {
      onFilesAdded(selectedFiles);
    }
  };

  const handleDrop = (event: DragEvent<HTMLDivElement>) => {
    event.preventDefault();
    event.stopPropagation();
    handleFiles(event.dataTransfer.files);
  };

  const handleDragOver = (event: DragEvent<HTMLDivElement>) => {
    event.preventDefault();
    event.stopPropagation();
  };

  const handleInputChange = (event: ChangeEvent<HTMLInputElement>) => {
    handleFiles(event.target.files);
    event.target.value = "";
  };

  return (
    <section className="rounded-3xl border border-slate-700 bg-slate-900 p-6 shadow-xl shadow-black/10">
      <div className="mb-4 flex items-center justify-between gap-4">
        <div>
          <h2 className="text-xl font-semibold text-white">Arrastra imágenes</h2>
          <p className="mt-1 text-sm text-slate-400">
            Puedes seleccionar hasta 10 archivos BMP.
          </p>
        </div>
        <button
          type="button"
          className="rounded-full bg-blue-600 px-4 py-2 text-sm font-medium text-white transition hover:bg-blue-700"
          onClick={() => inputRef.current?.click()}
        >
          Seleccionar archivos
        </button>
      </div>

      <div
        className="min-h-60 rounded-3xl border-2 border-dashed border-slate-700 bg-slate-950/50 p-6 text-slate-400 transition hover:border-blue-500 hover:text-slate-100"
        onDrop={handleDrop}
        onDragOver={handleDragOver}
      >
        <p className="text-sm leading-6">
          Suelta tus archivos BMP aquí o haz clic en "Seleccionar archivos".
        </p>
        <p className="mt-4 text-xs text-slate-500">Solo se permiten archivos con extensión .bmp.</p>
      </div>

      <input
        ref={inputRef}
        type="file"
        accept={acceptedExtensions.join(",")}
        multiple
        className="hidden"
        onChange={handleInputChange}
      />

      {files.length > 0 && (
        <div className="mt-6 rounded-3xl border border-slate-700 bg-slate-950/60 p-4">
          <h3 className="text-sm font-semibold uppercase tracking-[0.2em] text-slate-400">
            Archivos cargados
          </h3>
          <ul className="mt-3 space-y-3 text-sm text-slate-200">
            {files.map((file, index) => (
              <li key={`${file.name}-${index}`} className="flex items-center justify-between rounded-2xl bg-slate-900 px-4 py-3">
                <span className="truncate">{file.name}</span>
                <button
                  type="button"
                  onClick={() => onRemoveFile(index)}
                  className="rounded-full bg-red-600 px-3 py-1 text-xs font-semibold text-white transition hover:bg-red-700"
                >
                  Eliminar
                </button>
              </li>
            ))}
          </ul>
        </div>
      )}
    </section>
  );
}

export default ImageDropZone;

```
Y en el mismo archivo de ImageDropZone tenemos la parte donde se muestran los archivos que fueron arrastrados o seleccionados y que van a ser procesados, con la opción de eliminarlos en caso de ya no querer procesar cierto archivo, tal como se muestra en la imagen.

<img width="403" height="331" alt="image" src="https://github.com/user-attachments/assets/bcca93ca-6e5d-42ab-b386-41f7465cce4b" />

En la parte derecha se encuentran las opciones de procesamiento de imagen que se tienen, las cuales se pueden seleccionar en su totalidad o únicamente las que se necesiten para cada iteración, la interfaz muestra con una señalización cuales se seleccionaron y con una especificación en la parte inferior de cuantas se seleccionaron junto con el botón de seleccionar todas

Código de transformaciones:
```
const transformOptions: Array<{ value: TransformModeNoAll; label: string; description?: string }> = [
  { value: "vertical-gray", label: "1 - Vertical escala de grises" },
  { value: "vertical-color", label: "2 - Vertical escala a colores" },
  { value: "horizontal-gray", label: "3 - Horizontal escala de grises" },
  { value: "horizontal-color", label: "4 - Horizontal escala a colores" },
  { value: "blur-gray", label: "5 - Desenfoque escala de grises" },
  { value: "blur-color", label: "6 - Desenfoque escala a colores" },
];
<TransformOptions options={transformOptions} selectedValues={selectedTransformations} onChange={setSelectedTransformations} />
```
Dentro del componente se hace la asignacion de los seleccionados para llamada al server:
```
import type { TransformModeNoAll } from "../../hooks/useImageProcessor";

  const handleChange = (value: TransformModeNoAll, checked: boolean) => {
    if (checked) {
      onChange([...selectedValues, value]);
    } else {
      onChange(selectedValues.filter((v) => v !== value));
    }
  };
```
<img width="286" height="315" alt="image" src="https://github.com/user-attachments/assets/d9637d05-cadf-4436-875f-69be696d54c7" />

Por ultimo se encuentra la parte de la ejecución en la cual se colocan las valores de desenfoque para cada una de las respectivas interacciones como el botón de ejecutar el programa 

<img width="282" height="209" alt="image" src="https://github.com/user-attachments/assets/f4428385-9ac3-4520-af97-87c0c2a1bb58" />

Código del panel:
```
            <ExecutionPanel
              kernelGray={kernelGray}
              kernelColor={kernelColor}
              onKernelGrayChange={setKernelGray}
              onKernelColorChange={setKernelColor}
              onExecute={execute}
              onSelectAll={selectAll}
              status={status}
              executionTime={executionTime}
            />
```
Dentro del archivo useImageProcessor.ts se definen las funciones setKernelGray y setKernelColor:

```
  const setKernelGray = useCallback((value: string) => {
    const normalized = normalizeKernel(value);
    if (normalized !== value) {
      setStatus(`Kernel grises ajustado a valor impar: ${normalized}`);
    }
    setKernelGrayValue(normalized);
  }, []);

  const setKernelColor = useCallback((value: string) => {
    const normalized = normalizeKernel(value);
    if (normalized !== value) {
      setStatus(`Kernel color ajustado a valor impar: ${normalized}`);
    }
    setKernelColorValue(normalized);
  }, []);
```
Del mismo modo, "Ejecutar" es definido en useImageProcessor.ts y construye la petición para cada imagen y la envía al servidor.

```
  const execute = useCallback(
    async () => {
      if (files.length === 0) {
        setStatus("Agrega al menos un archivo BMP antes de ejecutar.");
        return;
      }

      if (selectedTransformations.length === 0) {
        setStatus("Selecciona al menos una transformación.");
        return;
      }

      let resultsPath: string | undefined;

      setStatus(`Procesando ${files.length} archivo(s)...`);

      try {
        let successCount = 0;
        let errors: string[] = [];
        let totalTime = 0;

        for (let i = 0; i < files.length; i++) {
          const file = files[i];
          setStatus(`Procesando archivo ${i + 1} de ${files.length}: ${file.name}...`);

          // Crear FormData con la imagen y parámetros
          const formData = new FormData();
          formData.append("image", file);
          formData.append("kernelGray", kernelGray);
          formData.append("kernelColor", kernelColor);
          selectedTransformations.forEach((transform) => {
            formData.append("transforms", transform);
          });

          const response = await fetch("http://localhost:3001/api/run", {
            method: "POST",
            body: formData,
          });

          const data = await response.json();
          if (!response.ok) {
            errors.push(`${file.name}: ${data.error || "Error desconocido"}`);
          } else {
            successCount++;
            // Guardar el path de resultados del primer archivo exitoso
            if (!resultsPath && data.resultsPath) {
              resultsPath = data.resultsPath;
            }
            // Acumular el tiempo de ejecución
            if (data.executionTime) {
              totalTime += data.executionTime;
            }
          }
        }

        // Guardar el tiempo total de ejecución
        if (successCount > 0) {
          setExecutionTime(totalTime);
        }

        const execution = {
          kernelGray,
          kernelColor,
          selectedTransformations,
          files,
          resultsPath,
        };

        setExecutionConfig(execution);

        if (errors.length > 0 && successCount === 0) {
          setStatus(`Error: ${errors.join("; ")}`);
        } else {
          const timeStr = successCount > 0 && totalTime > 0 ? ` (${totalTime.toFixed(4)}s)` : "";
          const message = `Procesamiento completado: ${successCount}/${files.length} archivo(s) procesado(s).${timeStr}`;
          setStatus(errors.length > 0 ? `${message} Errores: ${errors.join("; ")}` : message);
        }
      } catch (error) {
        setStatus(`Error al ejecutar: ${error}`);
      }
    },
    [files, kernelGray, kernelColor, selectedTransformations]
  );
```

## Resultados
La gráfica obtenida a partir de los resultados experimentales muestra el rendimiento del programa en distintos equipos.

<img width="970" height="585" alt="image" src="https://github.com/user-attachments/assets/842a33f8-4c23-4f58-8956-bf45162b9c28" />


En el eje horizontal se representan las imágenes procesadas junto con el número de hilos (threads) utilizados en cada ejecución, mientras que en el eje vertical se muestran los tiempos de ejecución obtenidos.

A cada integrante se le asigna un color distinto para facilitar la visualización de los resultados. A partir de la gráfica, se puede observar que al incrementar el número de hilos, el tiempo de ejecución disminuye, evidenciando el beneficio de la paralelización.

Esto demuestra que el uso de múltiples threads permite ejecutar el programa de manera más eficiente, especialmente cuando se procesan varias imágenes o se aplican múltiples transformaciones, como en este caso donde se trabajó con tres imágenes diferentes.

Para la parte de la interfaz los resultados son las imagenes procesadas y el resumen de la ejecucion lo que incluye el tiempo de ejecucion, los kernel asignados y las transformaciones realizadas

<img width="296" height="300" alt="image" src="https://github.com/user-attachments/assets/301a7f20-24da-47ba-b974-9324aa0913dc" />

Toda esta informacion, incluyendo el path donde se almacenan las imagenes generadas, son guardadas en ExecutionConfig en la const execution:
```
        const execution = {
          kernelGray,
          kernelColor,
          selectedTransformations,
          files,
          resultsPath,
        };

        setExecutionConfig(execution);
```
(Esta const esta dentro de la const execute que se presneto anteriormente)

Y mostrado en la UI desde el archivo ImageProcessor.tsx:
```
{executionConfig && (
              <section className="rounded-3xl border border-slate-700 bg-slate-900 p-6 shadow-xl shadow-black/10">
                <h2 className="text-lg font-semibold text-white">Resumen de ejecución</h2>
                <div className="mt-4 text-sm text-slate-300">
                  <p>
                    <strong>Kernel Grises:</strong> {executionConfig.kernelGray}
                  </p>
                  <p className="mt-2">
                    <strong>Kernel Color:</strong> {executionConfig.kernelColor}
                  </p>
                  <p className="mt-2">
                    <strong>Transformaciones guardadas:</strong>
                  </p>
                  <ul className="mt-2 list-disc space-y-1 pl-5 text-slate-400">
                    {executionConfig.selectedTransformations.map((transform) => (
                      <li key={transform}>{transform}</li>
                    ))}
                  </ul>
                  {executionConfig.resultsPath && (
                    <div className="mt-4 rounded-2xl bg-slate-950/70 p-4">
                      <p className="text-xs text-slate-400 mb-2">📁 Ruta de resultados:</p>
                      <p className="text-xs font-mono text-slate-200 break-all">{executionConfig.resultsPath}</p>
                    </div>
                  )}
                </div>
              </section>
            )}
```
## Video

Adjuntamos link del video: https://drive.google.com/file/d/1qGLKtuX4BzCZ3ILIiz6-ghsRJn76TtfD/view?usp=sharing
