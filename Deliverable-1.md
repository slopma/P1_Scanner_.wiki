# Documentación del Proyecto

## 1. Introduction
### 1.1 Purpose
> El propósito de este documento es definir los requisitos del proyecto "Scanner CV", una aplicación móvil desarrollada con Flutter y Dart que permite escanear currículums y extraer información relevante mediante inteligencia artificial (IA) y reconocimiento de texto (OCR).
### 1.2 Scope
> "Scanner CV" facilitará el proceso de análisis y organización de hojas de vida para reclutadores y candidatos, permitiendo:

> * Escanear documentos físicos y digitales.
> * Extraer información clave con IA.
> * Reconocer sinónimos para categorizar habilidades y experiencia.
> * Identificar la imagen del candidato con IA.
> * Exportar la información en formatos estructurados.

### 1.3 Product overview
> #### 1.3.1 Product perspective
> "Scanner CV" es una aplicación independiente diseñada para funcionar en dispositivos Android. Se integrará con servicios en la nube para almacenamiento y análisis avanzado.
> #### 1.3.2 Product functions
> * Escaneo de CV en papel y digital.
> * Extracción de información relevante con IA.
> * Clasificación automática de experiencia laboral y habilidades.
> * Análisis de imagen para asociarla con el perfil del candidato.
> * Exportación de datos en formatos JSON, CSV y PDF.
> #### 1.3.3 User characteristics
> Los usuarios principales serán:

> * Reclutadores que buscan automatizar la evaluación de candidatos.
> * Profesionales que desean digitalizar y mejorar su CV.
> * Empresas que requieren almacenamiento y búsqueda rápida de perfiles.
> #### 1.3.4 Limitations
> * Requiere conexión a internet para el análisis en la nube.
> * OCR puede verse afectado por la calidad del documento escaneado.
> * Actualmente solo compatible con Android.
### 1.4 Definitions
> * OCR (Optical Character Recognition): Tecnología para el reconocimiento de texto en imágenes.
> * IA (Inteligencia Artificial): Algoritmos que permiten el análisis avanzado de datos.
> * Flutter: Framework para el desarrollo de aplicaciones móviles.
> * Dart: Lenguaje de programación utilizado en Flutter.
## 2. References
> * Documentación oficial de Flutter: [https://flutter.dev/](https://flutter.dev/)
> * Documentación oficial de Dart: [https://dart.dev/](https://dart.dev/)
> * Google Cloud Vision para OCR: [https://cloud.google.com/vision](https://cloud.google.com/vision)
## 3. Specific requirements
### 3.1 External interfaces
> * Cámara y galía del dispositivo para capturar CV.
> * API de Google Cloud Vision para OCR.
> * Almacenamiento en Firebase o similar.
### 3.2 Functions
> Captura de imagen o selección de archivo.
> Procesamiento y extracción de texto.
> Análisis y organización de la información.
> Exportación y guardado de datos.
### 3.3 Usability Requirements
> Interfaz intuitiva y fácil de usar.
> Tiempo de respuesta rápido.
> Integración con otras aplicaciones (como gestores de documentos).
### 3.4 Performance requirements
> OCR con una precisión mínima del 90%.
> Procesamiento de CV en menos de 10 segundos.
> Soporte para documentos de hasta 5 MB.
### 3.5 Logical database requirements
> Almacenamiento de perfiles procesados.
> Indexación de datos para búsqueda rápida.
### 3.6 Design constraints
> Uso de Flutter y Dart para compatibilidad.
> API externas limitadas a Google Cloud Vision y Firebase.
> Seguridad en la transmisión y almacenamiento de datos.