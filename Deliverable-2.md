# Functionality preview 
## 1. Architecture & Data
> ### 1.1 Deployment Diagram
> > Este modelo de despliegue describe la interacción entre una aplicación Flutter y los servicios backend que gestiona. La aplicación en el dispositivo del usuario se conecta a Firebase, que aloja la versión web de la app, y a Supabase, que maneja la autenticación y las consultas a la base de datos. Supabase, a su vez, interactúa con un servidor de base de datos PostgreSQL para almacenar y recuperar información. La comunicación entre estos elementos se realiza mediante protocolos seguros como HTTPS, asegurando una gestión eficiente de la autenticación, el acceso a datos y la conexión nativa a la base de datos.
![Diagrama de Despliegue Scanner (4)](https://github.com/user-attachments/assets/57589495-b13f-4616-a25a-2d75df120ece)

> ### 1.2 Component Diagram 
> > Este diagrama muestra el funcionamiento de la aplicación web en la que Firebase Hosting se encarga únicamente de hospedar el contenido, sin participar en la lógica de la aplicación. El backend, se encarga de procesar la información y coordinar la comunicación, mientras que Supabase se utiliza para gestionar el inicio de sesión de los usuarios y almacenar los datos.
> > ![COMP DIAGRAM](https://github.com/kirbchy/scanner/blob/main/DiagramaComponentes-Page-1.drawio%20(1).png)
> ### 1.3 Data Model
> > Este modelo de datos gestiona usuarios y sus perfiles digitales, vinculándolos con un sistema de procesamiento que maneja información. Un usuario puede crear un perfil digital, el cual se asocia a procesos de análisis en el sistema de procesamiento. Además, los procesos pueden incluir archivos de audio, documentos y formularios, cada uno con su respectiva información y fecha de subida o envío.
> > ![DATA MODEL](https://github.com/user-attachments/assets/f49aecf4-7f7f-4133-bbb6-220547d9d81f)

## 2. Mockups
> ### Móvil
> ![image](https://github.com/user-attachments/assets/03fb3fb0-5596-4dc3-a045-73dbe57f4c78)
> ![image](https://github.com/user-attachments/assets/8034aaed-b087-4b85-a743-bdf5494a35a8)
> ![image](https://github.com/user-attachments/assets/1ff4eba7-97c2-49bb-8bf4-61c34bd070d0)
> ### Desktop
> ![image](https://github.com/user-attachments/assets/9eae6288-42a0-4a60-89c2-0b8323636143)
> ![image](https://github.com/user-attachments/assets/a45ddc71-6eb9-47de-808a-8c530393d7b2)
> ![image](https://github.com/user-attachments/assets/bbeefe74-7b14-4da7-b259-2916b6bf238f)

## 3. Readme File 
> > ### **1. Clonar el repositorio desde GitHub**  
> > ```sh
> > git clone git clone https://github.com/usuario/repositorio.git
> > cd repositorio
> > ```
> > 
> > ### **2. Instalar las dependencias de Flutter**  
> > ```sh
> > flutter pub get
> > ```
> > 
> > ### **3. Configurar las variables de entorno**  
> > 1. Crear un archivo **`.env`** en la raíz del proyecto.  
> > 2. Agregar las siguientes líneas con las credenciales de Supabase:  
> >    ```env
> >    SUPABASE_URL=https://su-proyecto.supabase.co
> >    SUPABASE_ANON_KEY=su-clave-anonima
> >    ```
> > 3. Asegurar que el archivo `.env` esté incluido en el **`.gitignore`** para no compartir credenciales sensibles.  
> > 
> > ### **4. Importar las claves del archivo `.env` en `main.dart`**  
> > En `main.dart`, asegúrate de cargar las variables de entorno antes de acceder a Supabase:  
> > ```dart
> > import 'package:flutter_dotenv/flutter_dotenv.dart';
> > 
> > void main() async {
> >   await dotenv.load();
> >   runApp(MyApp());
> > }
> > ```
> > 
> > ### **5. Instalar Firebase CLI (para Hosting)**  
> > Si aún no tienes Firebase CLI instalado, ejecuta:  
> > ```sh
> > npm install -g firebase-tools
> > ```
> > 
> > ### **6. Iniciar sesión en Firebase**  
> > ```sh
> > firebase login
> > ```
> > 
> > ### **7. Crear un proyecto en Firebase (si no lo tienes)**  
> > 1. Ir a [[Firebase Console](https://console.firebase.google.com/)](https://console.firebase.google.com/)  
> > 2. Crear un nuevo proyecto  
> > 3. Activar **Firebase Hosting** en la configuración del proyecto  
> > 
> > ### **8. Conectar el proyecto con Firebase Hosting**  
> > ```sh
> > firebase init hosting
> > ```
> > 
> > ### **9. Ejecutar la aplicación en un emulador o dispositivo físico**  
> > ```sh
> > flutter run
> > ```

## 4. Video
> > Enlace del video realizado: _https://drive.google.com/file/d/1rjyCtdCZJsShUdynDVoeIYKqMptAJonz/view?usp=sharing_
## 5. Project Management
> ###  5.1 Preguntas individuales (tipo Scrum)
> > Cada miembro del equipo debe responder a estas tres preguntas en cada reunión semanal:
> > * 1. ¿Qué hiciste la semana pasada?
> > * 2. ¿Qué harás esta semana?
> > * 3. ¿Tienes algún obstáculo?

> > #### Luis Alejandro Castrillón:
> > * Semana pasada: Trabajé en el login de los usuarios
> > * Semana actual: Incorporé mi parte en hosting y en Supabase
> > * Obstáculo: Falta de conocimiento de autenticación de usuarios y como se maneja la incorporación del hosting y la BD

> > #### Sara López Marín:
> > * Semana pasada: Trabajé en la interfaz para subir hojas de vida.
> > * Semana actual: Mejoraré la extracción de información de los CVs usando modelos más avanzados.
> > * Obstáculo: Aún no logro que el backend procese correctamente los archivos PDF.

> > #### Paula Inés Llanos: 
> > * Semana pasada: Trabajé back en las funcionalidades de tomar una foto de la hoja de vida, y también en la de subir un documento con la hoja de vida desde los archivos del dispositivo, y que esta información se pueda guardar en nuestra base de datos. También la implementación de un hosting web con firebase.
> > * Semana actual: Estoy investigando todo lo relacionado a OCR para que se pueda analizar correctamente la información del archivo de la hoja de vida.
> > * Obstáculo: Tengo dificultades para implementar OCR.

> > #### Samuel Rivero:
> > * Semana pasada: La semana pasada estuve trabajando en el backend para que los audios ya no se guardaran de manera temporal en la web para reproducirlos sino que ahora se guardan en Supabase y se maneja una persistencia de los audios para después hacer toda la parte de convertir el audio al texto que necesitamos para las hojas de vida.
> > * Semana actual: He estado investigando e intentando implementar como pasar el audio a texto con el objetivo de tener los datos necesarios para las hojas de vida.
> > * Obstáculo: Dificultad con el manejo de librerías y de los datos.

> ###  5.2 Retrospectiva del Sprint
> > Cada cierto tiempo, el equipo debe reflexionar sobre cómo mejorar el trabajo en equipo. Para esto, respondimos estas tres preguntas:
> > * ¿Qué debemos seguir haciendo? (buenas prácticas que funcionan)
> > * ¿Qué debemos empezar a hacer? (nuevas mejoras en el proceso)
> > * ¿Qué debemos dejar de hacer? (errores o cuellos de botella)

> > #### Retrospectiva:

> > #### Seguir haciendo:
> > * Documentar cada cambio en GitHub con descripciones claras.
> > * Mantener reuniones cortas pero efectivas.

> > #### Empezar a hacer:
> > * Integraciones de las HU que hemos desarrollado hasta el momento. 
> > * Definir criterios más claros para evaluar el procesamiento de los CVs.
> > * Trabajar en SupaBase y allí subir todos los datos. 
> > * Trabajar el front. 
> > * Implementar IA. 

> > #### Dejar de hacer:
> > * Trabajar sin revisar bien los requerimientos antes de empezar.
> > * Ignorar las pruebas hasta el último momento.

> ###  5.3  Backlog
> > Evidencia del Backlog del equipo, donde se describen y asignan las tareas. Están separadas por lo que no hay definido aún, las tareas en progreso y las que están terminadas (por ahora).

> > ![image](https://github.com/user-attachments/assets/8947c3a9-530d-4a00-be96-77a6ae3ad641)




