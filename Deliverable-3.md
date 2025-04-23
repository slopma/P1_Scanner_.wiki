# MVP
## 1. Architecture & Data
> ### 1.1 Deployment Diagram
> > This deployment model describes the interaction between a Flutter application and the backend services it manages. The application on the user's device connects to Firebase, which hosts the web version of the app, and Supabase, which handles authentication and database queries. Supabase, in turn, interacts with a PostgreSQL database server to store and retrieve information. Communication between these elements is done through secure protocols such as HTTPS, ensuring efficient management of authentication, data access and native connection to the database.
> >
> > ![Deployment Diagram Scanner (4)](https://github.com/user-attachments/assets/57589495-b13f-4616-a25a-2d75df120ece)

> ### 1.2 Component Diagram 
> > This diagram shows the operation of the web application, where Firebase Hosting is solely responsible for hosting the content and does not participate in the application logic. The backend is responsible for processing information and coordinating communications, while Firebase is used to manage user logins and store data.
> >
> > ![COMP DIAGRAM](https://github.com/kirbchy/scanner/blob/main/DiagramaComponentes-Page-1.drawio%20(1).png)

> ### 1.3 Data Model
> > This data model manages users and their digital profiles, linking them to a processing system that handles information. A user can create a digital profile, which is associated with analysis processes in the processing system. Processes can also include audio files, documents, and forms, each with its respective information and upload or submission date.
> >
> > ![DATA MODEL](https://github.com/user-attachments/assets/cc07afbc-2a8b-4af6-9133-938c2ec23eeb)


## 2. Corporate Image
> ### Proposal 
> > The brand identity of the Scanner de Hojas de Vida project was developed with clarity, accessibility, and professionalism in mind. We created this logo with the help of Artificial Intelligence, which is one of the best allies we have for the development of our project.
> >
> ![e0ea5f96-6d3a-464f-aa3e-57c52e826e68](https://github.com/user-attachments/assets/16d1a5ca-53fc-4f25-b313-82a1af12f374)
>>
> ###  Interface Preview with Branding:
> > Branding elements have not yet been fully integrated into the user interface. However, we have successfully integrated the entire color palette and text styling (only the logo is missing); this ensures consistency across the platform and contributes to a professional and reliable user experience.



## 3. Repository
> > > The GitHub repository centralizes all the source code, documentation, diagrams, and version control of the Scanner de Hojas de Vida project. All team members contribute actively, and commits include descriptive messages to facilitate traceability.
>
> 📂 **Repository**: https://github.com/slopma/P1_Scanner_
>
> 📝 `README.md` includes:
>
> ### 1. Clone repository from GitHub
> ```sh
> git clone https://github.com/kirbchy/scanner.git
> cd scanner
> ```
>
> ### 2. Install Flutter dependencies
> ```sh
> flutter pub get
> ```
>
> ### 3. Configure environment variables
> Create a `.env` file with the following:
> ```env
> SUPABASE_URL=https://your-project.supabase.co
> SUPABASE_ANON_KEY=your-anon-key
> ```
> Ensure this file is added to `.gitignore` to prevent exposing sensitive data.
>
> ### 4. Load environment variables in `main.dart`
> ```dart
> import 'package:flutter_dotenv/flutter_dotenv.dart';
>
> void main() async {
>   await dotenv.load();
>   runApp(MyApp());
> }
> ```
>
> ### 5. Install Firebase CLI
> ```sh
> npm install -g firebase-tools
> ```
>
> ### 6. Login to Firebase and initialize hosting
> ```sh
> firebase login
> firebase init hosting
> ```
>
> ### 7. Run the application
> ```sh
> flutter run
> ```

## 4. Format for Acceptance and Usability Testing
> > EL TEXTO AQUÍ

## 5. Project Management

> ###  5.1  Backlog
> > Evidencia del Backlog del equipo, donde se describen y asignan las tareas. Están separadas por lo que no hay definido aún, las tareas en progreso y las que están terminadas (por ahora).
> > ![image](https://github.com/user-attachments/assets/ae543711-205e-4183-b1f2-3a1b0c19c5ab)


> ###  5.2 Weekly Meetings


> ###  5.3 Retrospective






