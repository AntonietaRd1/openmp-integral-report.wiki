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




## Arquitectura de la Interfaz y Conexión con el Procesamiento en C

La interfaz fue desarrollada utilizando React y TypeScript. La arquitectura se encuentra dividida en componentes reutilizables y un hook principal llamado `useImageProcessor`, encargado de centralizar la lógica de procesamiento, manejo de estado y comunicación con el servidor backend.

La interfaz cuenta con distintos objetos visuales que permiten interactuar con el sistema de procesamiento paralelo implementado en C. Cada componente tiene una función específica y se encuentra conectado mediante props y callbacks hasta llegar a la ejecución del procesamiento de imágenes.

La estructura principal de la interfaz se encuentra en el archivo:

```tsx
ImageProcessor.tsx
```

Este componente funciona como contenedor principal y coordina todos los elementos visuales del sistema.

---

## 1. Área de arrastre de imágenes (ImageDropZone)

El primer objeto de la interfaz corresponde al área de carga de imágenes BMP.

Este componente se importa dentro de `ImageProcessor.tsx` mediante:

```tsx
import ImageDropZone from "../../components/ImageDropZone/ImageDropZone";
```

Y es utilizado con la siguiente línea:

```tsx
<ImageDropZone 
  files={files} 
  onFilesAdded={addFiles} 
  onRemoveFile={removeFile} 
/>
```

### Función del componente

El componente `ImageDropZone` permite:

- Arrastrar imágenes BMP
- Seleccionar imágenes desde el explorador de archivos
- Mostrar los archivos cargados
- Eliminar archivos antes del procesamiento

---

## 2. Botón “Seleccionar archivos”

Dentro del componente `ImageDropZone` se encuentra el botón:

```tsx
<button
  type="button"
  onClick={() => inputRef.current?.click()}
>
  Seleccionar archivos
</button>
```

Este botón activa de manera programática el input oculto:

```tsx
<input
  ref={inputRef}
  type="file"
  multiple
  onChange={handleInputChange}
/>
```

Cuando el usuario selecciona archivos, se ejecuta la función:

```tsx
handleInputChange
```

La cual llama internamente:

```tsx
handleFiles(event.target.files);
```

Posteriormente los archivos son enviados mediante la prop:

```tsx
onFilesAdded(selectedFiles)
```

La función `onFilesAdded` corresponde a `addFiles` definida dentro del hook:

```tsx
useImageProcessor.ts
```

---

## 3. Gestión de archivos cargados

La función `addFiles` dentro del hook principal se encarga de:

- Validar que los archivos sean BMP
- Evitar duplicados
- Limitar la cantidad máxima a 10 imágenes
- Actualizar el estado global de archivos

Código principal:

```tsx
const addFiles = useCallback((incomingFiles: File[]) => {
```

Los archivos válidos se almacenan en el estado:

```tsx
const [files, setFiles] = useState<File[]>([]);
```

Cada vez que se agrega o elimina un archivo, la interfaz se actualiza automáticamente gracias al sistema reactivo de React.

---

## 4. Lista visual de archivos cargados

Después de cargar imágenes, el componente muestra dinámicamente la lista de archivos:

```tsx
{files.map((file, index) => (
```

Cada elemento incluye un botón de eliminación:

```tsx
onClick={() => onRemoveFile(index)}
```

La función `onRemoveFile` corresponde a:

```tsx
removeFile
```

Definida dentro del hook principal:

```tsx
const removeFile = useCallback((index: number) => {
```

Esta función elimina el archivo seleccionado del arreglo de imágenes a procesar.

---

## 5. Panel de transformaciones

El panel de transformaciones permite seleccionar qué operaciones serán ejecutadas sobre las imágenes.

Las opciones disponibles son definidas en:

```tsx
const transformOptions = [
```

Cada transformación representa una función implementada posteriormente en C:

| Transformación | Función en C |
|---|---|
| vertical-gray | inv_img |
| vertical-color | inv_img_color |
| horizontal-gray | espejo_bn |
| horizontal-color | espejo |
| blur-gray | desenfoque |
| blur-color | desenfoque_g |

El componente visual utilizado es:

```tsx
<TransformOptions 
  options={transformOptions} 
  selectedValues={selectedTransformations} 
  onChange={setSelectedTransformations} 
/>
```

Cuando el usuario selecciona una transformación, se ejecuta:

```tsx
setSelectedTransformations
```

La cual actualiza el estado:

```tsx
selectedTransformations
```

Definido dentro del hook principal.

---

## 6. Botón “Seleccionar todas”

La interfaz incluye un botón que activa todas las transformaciones disponibles:

```tsx
<button onClick={selectAll}>
  Seleccionar todas
</button>
```

La función `selectAll` se define dentro del hook:

```tsx
selectAll: () => {
  setSelectedTransformationsState(allTransformations);
}
```

Esta función asigna automáticamente todas las transformaciones al arreglo:

```tsx
allTransformations
```

---

## 7. Panel de ejecución

El componente encargado de ejecutar el procesamiento es:

```tsx
<ExecutionPanel />
```

Este componente recibe:

```tsx
onExecute={execute}
```

La función `execute` representa el núcleo de comunicación entre frontend y backend.

---

## 8. Configuración de kernels

Dentro del panel de ejecución existen dos inputs:

```tsx
<Input
  label="Kernel Desenfoque Grises"
/>

<Input
  label="Kernel Desenfoque Color"
/>
```

Estos inputs modifican los valores:

```tsx
kernelGray
kernelColor
```

Mediante las funciones:

```tsx
setKernelGray
setKernelColor
```

Ambas funciones validan que el kernel sea impar, ya que los algoritmos de convolución implementados en C requieren kernels impares para calcular correctamente el píxel central.

La validación ocurre mediante:

```tsx
normalizeKernel(value)
```

---

## 9. Botón “Ejecutar”

El botón principal de procesamiento es:

```tsx
<Button onClick={onExecute}>
  Ejecutar
</Button>
```

Este botón ejecuta la función:

```tsx
execute()
```

Definida en:

```tsx
useImageProcessor.ts
```

---

## 10. Construcción de la petición al backend

La función `execute` construye una petición HTTP tipo POST:

```tsx
const response = await fetch("http://localhost:3001/api/run", {
  method: "POST",
  body: formData,
});
```

Dentro de `FormData` se envían:

- Imagen BMP
- Kernel de grises
- Kernel de color
- Transformaciones seleccionadas

Código:

```tsx
formData.append("image", file);
formData.append("kernelGray", kernelGray);
formData.append("kernelColor", kernelColor);
```

Y posteriormente:

```tsx
selectedTransformations.forEach((transform) => {
  formData.append("transforms", transform);
});
```

---

## 11. Conexión con el procesamiento en C

El servidor backend recibe la petición enviada desde React y ejecuta el programa desarrollado en C.

Dependiendo de las transformaciones seleccionadas, el backend llama funciones como:

```c
inv_img();
inv_img_color();
desenfoque();
desenfoque_g();
espejo();
espejo_bn();
```

Estas funciones son ejecutadas en paralelo mediante OpenMP utilizando:

```c
#pragma omp sections
```

Cada transformación se ejecuta en un thread independiente, permitiendo aprovechar múltiples núcleos del procesador y reduciendo el tiempo total de procesamiento.

---

## 12. Resumen de ejecución

Una vez finalizado el procesamiento, la interfaz almacena la información de ejecución en:

```tsx
executionConfig
```

La estructura contiene:

```tsx
const execution = {
  kernelGray,
  kernelColor,
  selectedTransformations,
  files,
  resultsPath,
};
```

Posteriormente estos datos son mostrados visualmente en la sección:

```tsx
Resumen de ejecución
```

Incluyendo:

- Kernels utilizados
- Transformaciones aplicadas
- Tiempo de ejecución
- Ruta donde fueron guardadas las imágenes procesadas







## Comparación de costos operativos contra AWS

Para evaluar la viabilidad económica del sistema distribuido implementado localmente, se realizó una comparación considerando tanto los costos de hardware como los costos operativos asociados al funcionamiento continuo del sistema.

La arquitectura propuesta considera:

- 1 nodo principal encargado de coordinación
- 3 nodos de procesamiento
- Ejecución paralela mediante OpenMP
- Operación continua durante jornadas laborales

---

### Hardware utilizado

Los equipos considerados para el sistema distribuido fueron los siguientes:

| Equipo | Cantidad | Costo Unitario | Subtotal |
|---|---|---|---|
| Lenovo (nodo principal) | 4 | $32,169 MXN | $128,676 MXN |


Costo total inicial del hardware:

# $128,676 MXN

---

## Horario de operación considerado

La comparación fue realizada considerando:

- 8 horas diarias de ejecución
- Lunes a viernes
- Procesamiento constante de imágenes
- Uso continuo de CPU intensivo

Esto equivale aproximadamente a:

```text
40 horas semanales
160 horas mensuales
1,920 horas anuales
```

---

## Costos operativos del sistema local

Además del hardware, el sistema distribuido requiere costos operativos relacionados con energía eléctrica, espacio físico y mantenimiento.

### 1. Consumo eléctrico

Se estimó un consumo promedio aproximado de:

| Equipo | Consumo promedio |
|---|---|
| Lenovo | 230W |


Consumo total aproximado:

```text
230 + 230 + 230 + 230 = 920W ≈ .92 kW
```

Consumo mensual estimado:

```text
0.92 kW × 160 horas = 147 kWh mensuales
```

Tomando un costo promedio de electricidad en México de aproximadamente:

```text
$3 MXN por kWh
```

El costo mensual aproximado de energía es:

```text
147 × 3 = $441 MXN mensuales
```

Costo anual aproximado de energía:

# $5,300 MXN

---

### 2. Espacio físico y operación

El sistema también requiere:

- Espacio físico para instalación
- Red local
- Ventilación
- Protección eléctrica
- Supervisión y mantenimiento básico

Se estimó un costo operativo aproximado de:

```text
$1,500 MXN mensuales
```

Incluyendo:

- Espacio de trabajo
- Internet
- Reguladores
- Cableado
- Limpieza y mantenimiento básico

Costo anual estimado:

# $18,000 MXN

---

Además de la infraestructura física, un sistema distribuido requiere supervisión técnica para:
- Monitoreo de nodos
- Actualización de software
- Resolución de fallos
- Verificación de red
- Mantenimiento preventivo
- Gestión de procesamiento
Se consideró parcialmente el costo operativo asociado a un ingeniero en sistemas encargado de supervisar la infraestructura.
Debido a que el sistema no requiere atención exclusiva de tiempo completo, se estimó únicamente una fracción del salario mensual.

Costo anual estimado:
# $72,000 MXN




### 3. Costo anual aproximado del sistema local

| Concepto | Costo |
|---|---|
| Hardware inicial | $128,676 MXN |
| Energía anual | $5,300 MXN |
| Operación y mantenimiento anual | $18,000 MXN |
| Revision tecnica | $72,000 MXN |

Costo total del primer año:

# $223,976 MXN

---

# Comparación contra AWS

Para comparar el sistema local contra un servicio en la nube, se consideró una configuración equivalente utilizando instancias EC2 de AWS orientadas a procesamiento intensivo.

La configuración aproximada equivalente sería:

- 4 instancias de procesamiento
- CPU multinúcleo
- Ejecución continua
- Almacenamiento de imágenes procesadas

---

## Estimación de costos AWS

Tomando como referencia instancias de cómputo similares a las capacidades del sistema local:

| Servicio AWS | Costo aproximado |
|---|---|
| Instancias EC2 | $9,000 – $14,000 MXN mensuales |
| Almacenamiento | $500 – $1,000 MXN mensuales |
| Transferencia de datos | Variable |

Costo mensual aproximado:

# $10,000 – $15,000 MXN mensuales

Costo anual estimado:

# $120,000 – $180,000 MXN anuales

---

## Comparación final

| Sistema | Costo aproximado primer año |
|---|---|
| Sistema distribuido local | $223,976 MXN |
| AWS | $120,000 – $180,000 MXN |

pero después del primer año el costo de el sistema local disminuye por la inversión inicial de los nodos, lo cual quedaria en:
—

| Sistema | Costo aproximado siguientes años |
|---|---|
| Sistema distribuido local | $95,976 MXN |
| AWS | $120,000 – $180,000 MXN |


## Ventajas del sistema local distribuido

- Control total del hardware
- No depende completamente de conexión a internet
- Adecuado para cargas constantes de procesamiento
- Posibilidad de reutilización del hardware a largo plazo
- Costos más estables después de la inversión inicial


---

## Ventajas de AWS

- Escalabilidad inmediata
- Infraestructura administrada
- Alta disponibilidad
- Fácil expansión de recursos
- Menor mantenimiento físico

---


## Configuración

* El primer paso que se realizó para la ejecución de la granja fue configurar la maquina virtual de ubuntu.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/719cf99b-cee8-4aac-822e-285670a4da2b" />

Lo primero fue editar la “Virtual Network” y definir el VMnet0 a Bridged y seleccionar el adaptador ethernet correspondiente.

* Una vez hecho eso, se debe instalar una nueva VM en VMware Workstation
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/2425595f-59e8-4475-9639-8a35871272de" />

Hacemos click en “Create a New Virtual Machine” y seguimos los pasos ajustando los Cores, almacenamiento y RAM a conveniencia. No explicaremos como configurar un sistema operativo Ubuntu, porque esta wiki se alargaría sin razón de peso.

# Configuración Inicial del Cluster

> **Importante:** Una vez finalizada la instalación del sistema operativo, se recomienda permanecer conectado a Internet, ya que será necesario realizar actualizaciones e instalar paquetes adicionales.

## 1. Actualización del sistema

Ejecuta los siguientes comandos:

```bash
sudo apt update && sudo apt upgrade
sudo apt autoremove
```

## 2. Instalación de paquetes necesarios

### Nodo Master

```bash
sudo apt install nfs-kernel-server
```

### Nodos Slave

```bash
sudo apt install nfs-common
```

### Todos los nodos

```bash
sudo apt install openssh-server
sudo apt install keychain
sudo apt install mpich2
```

## 3. Instalación de herramientas adicionales

Instala `curl`, `git` y `nvm`:

```bash
sudo apt install curl
sudo apt install git
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.5/install.sh | bash
```

* Hacemos click en **Edit virtual machine settings**
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/3db5659c-807d-4fbb-85d1-a960b967ea93" />

Aquí seleccionaremos la VMnet0 que configuramos anteriormente. Con esto podemos iniciar la VM. 

* Configuraremos la red de la VM
<img width="980" height="636" alt="image" src="https://github.com/user-attachments/assets/d98fdd45-2ca5-494e-a514-a640385950b7" />

Aquí definiremos de manera manual la ip y la máscara en base al tutorial: https://help.ubuntu.com/community/MpichCluster

## 4. Configuración del archivo `/etc/hosts`

Edita el archivo:

```bash
sudo nano /etc/hosts
```

Agrega las siguientes entradas:

```text
127.0.0.1       localhost
192.168.133.100 ub0
192.168.133.101 ub1
192.168.133.102 ub2
192.168.133.103 ub3
```

> **Nota:** Verifica que no existan entradas duplicadas para `localhost`.

## 5. Configuración de NFS

### Crear el directorio compartido

En el nodo **Master** y en todos los **Slaves**:

```bash
sudo mkdir /mirror
```

### Configuración exclusiva del Master

Agregar la exportación del directorio compartido:

```bash
echo "/mirror *(rw,sync)" | sudo tee -a /etc/exports
```

Reiniciar el servicio NFS:

```bash
sudo service nfs-kernel-server restart
```

## 6. Montar la carpeta en los nodos
```bash
omid@ub1:~$ sudo mount ub0:/mirror /mirror
omid@ub2:~$ sudo mount ub0:/mirror /mirror
omid@ub3:~$ sudo mount ub0:/mirror /mirror
```

## 7. Crear un usuario para ejecutar programas MPI

Se debe crear el mismo usuario en **todos los nodos**, utilizando el mismo nombre de usuario y contraseña. Además, el directorio personal (**Home Directory**) debe ubicarse en `/mirror`.

### Crear el usuario

```bash
sudo adduser gabo
sudo passwd gabo
```

> **Nota:** Para entornos de pruebas o laboratorios, se recomienda utilizar una contraseña sencilla (por ejemplo, `123`). En entornos de producción se debe utilizar una contraseña segura.

### Asignar permisos sobre el directorio compartido

Cambiar el propietario de `/mirror` al usuario recién creado:

```bash
sudo chown gabo /mirror
```

Verificar que el cambio se haya realizado correctamente:

```bash
ls -ld /mirror
```

---

## 8. Configurar acceso SSH sin contraseña entre nodos

Para que MPI pueda ejecutar procesos remotos correctamente, es necesario que el nodo **Master** pueda conectarse a los nodos **Slave** mediante SSH sin solicitar contraseña.

### Iniciar sesión con el nuevo usuario

En el nodo **Master**, cambia al usuario creado anteriormente:

```bash
su - gabo
```

### Generar un par de llaves SSH

```bash
ssh-keygen -t rsa
```

Durante la generación de la llave:

* Presiona **Enter** para aceptar la ubicación predeterminada.
* Deja la contraseña vacía cuando sea solicitada.

### Autorizar la llave pública

```bash
cd ~/.ssh
cat id_rsa.pub >> authorized_keys
chmod 600 authorized_keys
```

### Probar la conexión SSH local

```bash
ssh localhost hostname
```

Si la conexión es exitosa, deberías obtener como resultado el nombre del nodo actual.

### Probar la conexión con un nodo Slave

```bash
ssh ub1 hostname
```

La primera vez que te conectes aparecerá un mensaje similar a:

```text
The authenticity of host 'ub1' can't be established.
Are you sure you want to continue connecting (yes/no)?
```

Escribe:

```text
yes
```

Si la configuración es correcta, se mostrará el nombre del nodo remoto.

Configurar Keychain para cargar automáticamente las llaves SSH

Para indicar a keychain dónde se encuentran las llaves SSH e iniciar automáticamente un agente SSH al abrir una nueva terminal, edita el archivo ~/.bashrc y agrega las siguientes líneas (suponiendo que id_rsa es el nombre de tu llave privada):

```text
if type keychain >/dev/null 2>/dev/null; then
  keychain --nogui -q id_rsa
  [ -f ~/.keychain/${HOSTNAME}-sh ] && . ~/.keychain/${HOSTNAME}-sh
  [ -f ~/.keychain/${HOSTNAME}-sh-gpg ] && . ~/.keychain/${HOSTNAME}-sh-gpg
fi
```

Después de guardar los cambios, recarga la configuración:

```text
source ~/.bashrc
```

## 9. Actualizar Node.js para el nuevo usuario

Una vez iniciada la sesión con el usuario creado para MPI, verifica que `nvm` esté disponible y actualiza Node.js a la versión LTS más reciente.

### Instalar la versión LTS de Node.js

```bash
nvm install --lts
```

### Configurar la versión LTS como predeterminada

```bash
nvm alias default --lts
```

### Verificar la instalación

```bash
node --version
npm --version
```

> **Nota:** Si el comando `nvm` no es reconocido, cierra la sesión y vuelve a iniciarla, o ejecuta:
>
> ```bash
> source ~/.bashrc
> ```
>
> Esto cargará la configuración de `nvm` en la sesión actual.

## 9. Clonar el repositorio e iniciar la aplicación

El repositorio debe clonarse dentro del directorio compartido `/mirror` para que todos los nodos del clúster tengan acceso al código fuente y a las imágenes utilizadas por la aplicación.

### Clonar el repositorio

```bash
cd /mirror
git clone https://github.com/DiosHawkeye11/Codigo
```

### Iniciar la aplicación

Una vez clonado el repositorio, accede al directorio correspondiente e inicia tanto el frontend como el backend.

```bash
cd Codigo/interfazImage
npm run dev
```

En una segunda terminal, ejecuta:

```bash
node server.js
```

> **Nota:** Asegúrate de que ambas terminales permanezcan abiertas mientras la aplicación esté en ejecución.

### Verificar el funcionamiento

Si todo se configuró correctamente, el frontend y el backend se iniciarán sin errores y será posible acceder a la interfaz de usuario desde el navegador.

> **Recomendación:** Verifica que los servicios estén escuchando en los puertos esperados y que no existan restricciones de firewall entre los nodos del clúster.


## Conclusión

El sistema distribuido local presenta un costo inicial elevado debido a la adquisición del hardware, sin embargo, los costos operativos posteriores son relativamente bajos en comparación con servicios de nube de ejecución continua.

Por otro lado, AWS ofrece una solución más flexible y escalable, aunque con costos recurrentes significativamente mayores cuando el procesamiento se realiza de forma constante durante largos periodos de tiempo.

Para un entorno académico y de investigación con procesamiento frecuente de imágenes, el sistema distribuido local representa una alternativa económicamente viable y sostenible a mediano plazo.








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

Adjuntamos link del video demostrativo: https://drive.google.com/file/d/1qGLKtuX4BzCZ3ILIiz6-ghsRJn76TtfD/view?usp=sharing



