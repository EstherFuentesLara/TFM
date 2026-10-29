# Dataset CirCor DigiScope

CirCor DigiScope es un dataset de sonidos cardiacos utilizado para el estudio y la detección de soplos.

El dataset CirCor DigiScope completo contiene 5.272 grabaciones de 1.568 sujetos, mientras que el conjunto público utilizado en este trabajo corresponde a la partición de entrenamiento, formada por 3.163 grabaciones pertenecientes a 942 sujetos.

Por tanto, los datos disponibles en esta carpeta no representan el dataset completo, sino únicamente el conjunto público de entrenamiento. La carpeta incluye los archivos de esta partición y sus metadatos asociados.

# Datos del proyecto

## 1. Dataset utilizado

Este proyecto utiliza el conjunto de datos **CirCor DigiScope Phonocardiogram Dataset**, versión 1.0.3, publicado en PhysioNet.

- **Fuente oficial:** https://physionet.org/content/circor-heart-sound/1.0.3/
- **Versión:** 1.0.3
- **Partición utilizada:** conjunto público de entrenamiento (`training_data`).
- **Contenido:** grabaciones fonocardiográficas (`.wav`), cabeceras WFDB (`.hea`), anotaciones temporales (`.tsv`), descripciones de pacientes (`.txt`) y metadatos en `training_data.csv`.

## 2. Tamaño del conjunto

El conjunto CirCor completo se describe en la documentación oficial con 5.272 grabaciones procedentes de 1.568 sujetos.

La partición de entrenamiento descargada para este proyecto se ha identificado inicialmente con 3.163 grabaciones correspondientes a 942 sujetos.

Estas cifras se verificarán mediante un inventario automático de los archivos locales antes de utilizarlas como resultados definitivos en la memoria del TFM.

## 3. Organización y tratamiento de los datos

- Los datos originales se conservarán sin modificaciones.
- Las operaciones de limpieza, transformación y preparación se documentarán y se aplicarán sobre los datos de trabajo correspondientes.
- La separación entre entrenamiento, validación y prueba se realizará por paciente, evitando que grabaciones de un mismo sujeto aparezcan en distintos subconjuntos.
- Las etiquetas `Present`, `Absent` y `Unknown` se analizarán antes de definir el conjunto destinado a la clasificación binaria.
- Se tendrá en cuenta que un paciente puede disponer de varias grabaciones y que estas no constituyen observaciones independientes.

## 4. Ubicación local

El dataset puede permanecer inicialmente fuera de este repositorio para evitar duplicar los archivos originales.

El notebook de inventario utilizará una variable de configuración para indicar la ruta local del conjunto de datos. No se incluirán rutas personales en los archivos compartidos.

## 5. Control de versiones

Los archivos originales del dataset y los datos derivados de gran tamaño no deben subirse automáticamente a GitHub.

Antes de distribuir el proyecto, se comprobarán las condiciones de uso y licencia establecidas por la fuente oficial.

## 6. Referencia bibliográfica

Oliveira J, Renna F, Costa P, Nogueira M, Oliveira AC, Elola A, Ferreira C, Jorge A, Bahrami Rad A, Reyna M, Sameni R, Clifford G, Coimbra M. *The CirCor DigiScope Phonocardiogram Dataset*. PhysioNet. 2022. Version 1.0.3. doi:10.13026/tshs-mw03.