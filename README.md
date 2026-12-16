# Guías de onda sintonizables en estructuras basadas en grafeno y fosforeno

Repositorio de código fuente asociado al trabajo de tesis de licenciatura en Física de **Ximena Cancino Rojas**, Facultad de Ciencias Físico Matemáticas, Benemérita Universidad Autónoma de Puebla (BUAP).

## Descripción

El cuaderno reúne la implementación computacional del método de la matriz de transferencia (TMM) para estudiar la respuesta óptica de arreglos bicapa constituidos por grafeno y fosforeno. Se consideran nueve combinaciones ordenadas de grafeno y las componentes principales X e Y de la conductividad del fosforeno, con polarización transversal eléctrica (TE).

El código se desarrolló en Python y se organiza en celdas ejecutables de Jupyter, acompañadas de explicaciones, convenciones, parámetros y comentarios sobre las funciones implementadas. No requiere archivos de datos externos.

## Contenido del repositorio

| Archivo | Descripción |
| --- | --- |
| [`Tesis_grafeno_fosforeno.ipynb`](Tesis_grafeno_fosforeno.ipynb) | Cuaderno de cálculo unificado: funciones, barridos, figuras, tablas y comprobaciones numéricas. |
| [`requirements.txt`](requirements.txt) | Versiones de referencia de las bibliotecas científicas y del entorno Jupyter. |
| `.gitignore` | Exclusiones de archivos temporales y entornos locales de Python y Jupyter. |

## Organización del cuaderno

| Sección | Contenido |
| --- | --- |
| 0. Alcance y ejecución | Convenciones, unidades y notas de integración. |
| 1. Entorno de trabajo | Bibliotecas, constantes y parámetros físicos. |
| 2. Conductividades superficiales | Conductividad óptica del grafeno y del fosforeno; dependencia de los parámetros materiales. |
| 3. Formalismo matricial TE | Conductividades dimensionales, matrices elementales y combinaciones de materiales. |
| 4. Incidencia oblicua: reflectancia ATR | Barridos angulares, curvas de reflectancia y localización de mínimos. |
| 5. Perfiles de campo para incidencia oblicua | Reconstrucción del campo eléctrico y máximos espaciales. |
| 6. Incidencia normal | Reflectancia a frecuencia fija, barrido espectral y perfiles de campo. |
| 7. Bandas fotónicas proyectadas TE | Matriz de celda periódica, dispersión de Bloch, mapas de bandas y búsqueda de mínimos ATR del modelo de dos hojas. |
| 8. Control de consistencia y procedencia | Comparación de versiones, comprobaciones básicas y contraste con tablas de referencia. |

## Instalación y ejecución

Se recomienda Python 3.13 (versión de referencia: 3.13.5). Las dependencias científicas son NumPy, SciPy, pandas y Matplotlib; Jupyter Notebook e ipykernel permiten ejecutar el cuaderno localmente. Las versiones fijadas en `requirements.txt` corresponden al entorno disponible al preparar esta distribución.

1. Descargar los archivos del repositorio (en GitHub: **Code → Download ZIP**) y descomprimirlos. Abrir una terminal en la carpeta que contiene el cuaderno.
2. Crear un entorno virtual:

   ```bash
   python -m venv .venv
   ```

3. Activar el entorno:

   **Windows (PowerShell)**

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   **Windows (CMD)**

   ```bat
   .venv\Scripts\activate.bat
   ```

   **Linux o macOS**

   ```bash
   source .venv/bin/activate
   ```

4. Instalar las dependencias e iniciar Jupyter:

   ```bash
   python -m pip install -r requirements.txt
   python -m notebook Tesis_grafeno_fosforeno.ipynb
   ```

5. Seleccionar el kernel de Python del entorno creado y ejecutar el cuaderno desde el principio (**Kernel → Restart Kernel and Run All Cells**, o la opción equivalente).

También es posible abrir el archivo `.ipynb` en Google Colab o Visual Studio Code. En esos entornos pueden existir diferencias en las versiones de las bibliotecas; se recomienda comprobar los resultados de la sección 8.

## Parámetros y reproducibilidad

Las frecuencias se expresan en THz, los espesores y posiciones en µm y los ángulos en grados, salvo las conversiones explícitas del código. Las conductividades que intervienen en las matrices se expresan en siemens. Los parámetros particulares de cada cálculo se especifican en las celdas correspondientes; los argumentos explícitos pueden diferir de los valores globales.

Los procedimientos implementados son deterministas y no requieren una semilla aleatoria. Las salidas del cuaderno se distribuyen vacías para mantener un archivo ligero: las figuras y tablas se regeneran mediante la ejecución secuencial de las celdas. Los barridos de 50 000 puntos y las mallas de bandas pueden requerir varios minutos y memoria adicional, según el equipo.

La sección 8 contiene comprobaciones de consistencia y compara 36 filas de cuatro tablas con las salidas guardadas en los cuadernos de origen, a su precisión impresa. El cuaderno registra una ejecución completa satisfactoria de esa comparación durante la integración. Esta comprobación no equivale a una validación física independiente ni a un contraste exhaustivo con las tablas del manuscrito.

### Alcance de las variantes matriciales

Se conservaron las expresiones de las versiones originales para no modificar sus resultados numéricos. La cadena matricial utilizada en los barridos ATR de la sección 4 incorpora la segunda conductividad superficial en dos factores, mientras que la reconstrucción de campos y el cálculo de bandas emplean formulaciones de dos hojas. Estas diferencias se documentan en las secciones 4–8 y deben tenerse en cuenta al interpretar las comparaciones. Los mínimos globales de reflectancia no constituyen por sí solos una identificación de modos superficiales.

## Citación

Si se utiliza el código o los resultados de este repositorio en otro trabajo académico, se solicita citar la tesis asociada y especificar la versión o el identificador de la revisión (*commit*) del código utilizado.

> Cancino Rojas, X. *Guías de onda sintonizables en estructuras basadas en grafeno y fosforeno*. Tesis de licenciatura en Física, Benemérita Universidad Autónoma de Puebla.

La referencia deberá completarse con el año y los datos de publicación institucional cuando se encuentren disponibles.
