# MVP
## 1. Architecture & Data
> ### 1.1 Deployment Diagram
> > This deployment model describes the interaction between a Flutter application and the backend services it manages. The application on the user's device connects to Firebase, which hosts the web version of the app, and Supabase, which handles authentication and database queries. Supabase, in turn, interacts with a PostgreSQL database server to store and retrieve information. Communication between these elements is done through secure protocols such as HTTPS, ensuring efficient management of authentication, data access and native connection to the database.
![Deployment Diagram Scanner (4)](https://github.com/user-attachments/assets/57589495-b13f-4616-a25a-2d75df120ece)

> ### 1.2 Component Diagram 
> > This diagram shows the operation of the web application, where Firebase Hosting is solely responsible for hosting the content and does not participate in the application logic. The backend is responsible for processing information and coordinating communications, while Firebase is used to manage user logins and store data.
> > ![COMP DIAGRAM](https://github.com/kirbchy/scanner/blob/main/DiagramaComponentes-Page-1.drawio%20(1).png)

> ### 1.3 Data Model
> > This data model manages users and their digital profiles, linking them to a processing system that handles information. A user can create a digital profile, which is associated with analysis processes in the processing system. Processes can also include audio files, documents, and forms, each with its respective information and upload or submission date.
> > ![DATA MODEL](https://github.com/user-attachments/assets/f49aecf4-7f7f-4133-bbb6-220547d9d81f)

## 2. Corporate Image
> ### Corporate image proposal
> ![e0ea5f96-6d3a-464f-aa3e-57c52e826e68](https://github.com/user-attachments/assets/16d1a5ca-53fc-4f25-b313-82a1af12f374)


## 3. Repository
> > EL TEXTO AQUÍ

## 4. Format for Acceptance and Usability Testing
> > EL TEXTO AQUÍ

## 5. Project Management

> ###  5.1  Backlog
> > Evidencia del Backlog del equipo, donde se describen y asignan las tareas. Están separadas por lo que no hay definido aún, las tareas en progreso y las que están terminadas (por ahora).
> > ![image](https://github.com/user-attachments/assets/ae543711-205e-4183-b1f2-3a1b0c19c5ab)


> ###  5.2 Weekly Meetings
> > Cada miembro del equipo debe responder a estas tres preguntas en cada reunión semanal:
> > * 1. ¿Qué hiciste la semana pasada?
> > * 2. ¿Qué harás esta semana?
> > * 3. ¿Tienes algún obstáculo?

> > #### Luis Alejandro Castrillón:
> > * Semana pasada: Trabajé en el login de los usuarios
> > * Semana actual: Incorporé mi parte en hosting y en Supabase
> > * Obstáculo: 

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

> ###  5.3 Retrospective
> > Cada cierto tiempo, el equipo debe reflexionar sobre cómo mejorar el trabajo en equipo. Para esto, respondimos estas tres preguntas:
> > * ¿Qué debemos seguir haciendo? (buenas prácticas que funcionan)
> > * ¿Qué debemos empezar a hacer? (nuevas mejoras en el proceso)
> > * ¿Qué debemos dejar de hacer? (errores o cuellos de botella)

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






