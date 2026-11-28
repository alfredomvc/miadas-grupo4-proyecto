# Universidad Mayor de San Andrés

### Postgrado en Informática · MIADAS (2.ª versión)

### Proyecto integrador · Grupo 4

**Módulo:** Preparación, Recopilación y Análisis Exploratorio de Datos · **Docente:** M.Sc. Marcelo Pinto Macedo

## Integrantes

- Ana Karen Gutierrez Hurtado
- Corina Colque Flores (Trabajo individual por uso de información confidencial institucional)
- Gonzalo Mayta Mamani
- Gervacio Delgado Ticona
- Alfredo Martin Velasquez Calizaya

## Conjunto de datos

[Flight Delay Dataset — 2024](https://www.kaggle.com/datasets/hrishitpatil/flight-data-2024) (Patil, 2025), con datos originales del Bureau of Transportation Statistics (BTS) de EE. UU. Licencia CC0 (dominio público).

Usamos la muestra oficial de **10 000 vuelos** (`flight_data_2024_sample.csv`, 35 columnas, enero a diciembre de 2024), que dividimos en un modelo relacional de cuatro tablas: `vuelos`, `retrasos_detalle`, `aeropuertos` y `aerolineas`.

## Pregunta de negocio

> **¿Cuál fue el comportamiento operativo de los vuelos durante 2024 y qué factores —aerolínea, aeropuerto, período del año, horario y causa de retraso— se asocian con mayores niveles de demora y menor puntualidad?**

Indicador principal: porcentaje de vuelos que llegan 15 minutos o más tarde (estándar BTS/FAA).

## Principales hallazgos

- El **21,5 %** de los vuelos operados llegó tarde (1 de cada 5); el 1,2 % se canceló.
- El retraso **se acumula durante el día**: 15,5 % de vuelos tarde en la mañana frente a 29,4 % en la noche.
- **Julio** es el peor mes (31,9 %) y octubre el mejor (11,9 %).
- El **40,6 %** de los minutos de retraso proviene de aeronaves que llegaron tarde de su vuelo anterior y el 32,2 % de la propia aerolínea.
- Si un vuelo sale con 15 min o más de retraso, llega tarde el **81 %** de las veces.

## Contenido del repositorio

| Archivo / carpeta                           | Contenido                                                                                                                                  |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `Grupo4_Proyecto_Integrador.ipynb`          | **Notebook final**: caso de negocio, recopilación, limpieza documentada, EDA, reporte de calidad ISO/IEC 25012, conclusiones y referencias |
| `data/flight_data_2024_sample.csv`          | Datos originales (muestra de 10 000 vuelos)                                                                                                |
| `resultados_limpios/`                       | Las cuatro tablas limpias que exporta el notebook                                                                                          |
| `Grupo4_Avance1.ipynb`, `flight_2024.ipynb` | Avances anteriores (historial del proyecto)                                                                                                |

## 📓 Ejecución

Este repositorio incluye el notebook interactivo **`[Grupo4_Proyecto_Integrador.ipynb]`**

Sigue estos pasos para probarlo en **Google Colab**:

### 1. Descargar el archivo `.ipynb`

1. Navega hasta el archivo **`[Grupo4_Proyecto_Integrador.ipynb]`** dentro de este repositorio.
2. Haz clic en el botón **Download raw file** (ícono de descarga en la esquina superior derecha de la vista del archivo) para guardarlo en tu computadora.
   _(Alternativa: clona el repositorio completo con `git clone [URL_DEL_REPOSITORIO]`)_.

### 2. Subir el notebook a Google Colab

1. Ingresa a [Google Colab](https://colab.research.google.com/) e inicia sesión con tu cuenta de Google.
2. En la ventana inicial, selecciona la pestaña **Subir** (_Upload_). _(Si ya estás dentro de Colab, ve al menú superior: **Archivo > Subir cuaderno**)._
3. Arrastra o selecciona el archivo **`[Grupo4_Proyecto_Integrador.ipynb]`** que descargaste en el paso anterior.

### 3. Ejecutar el código

1. En el menú superior, haz clic en **Entorno de ejecución > Ejecutar todas** (o usa el atajo `Ctrl + F9`).

### 3. Verificar los resultados

Para confirmar que todo funciona correctamente, revisa lo siguiente al finalizar la ejecución:

- **Estado de las celdas:** Todas las celdas de código deben mostrar un ícono de verificación verde (`✓`) a la izquierda, sin mensajes de error en rojo.
