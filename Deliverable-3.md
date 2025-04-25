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
> > The GitHub repository centralizes all the source code, documentation, diagrams, and version control of the Scanner de Hojas de Vida project. All team members contribute actively, and commits include descriptive messages to facilitate traceability.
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
> ### Acceptance Testing:
> > The objective of the acceptance testing was to ensure that users could complete the task of recording and verifying two audios (one with personal information and one with professional information) without issues, following the instructions provided in the interface. The test was conducted with 6 students, all of whom successfully completed the task with a 100% success rate, without encountering critical errors or failures in the application's functionality.

> ### Task:
> > The user was required to record an audio with their personal information, following the instructions in the interface. After recording, they needed to play it back to confirm that it had been saved correctly. They would then proceed to the next section, where they would record their audio with professional information and follow the same verification process.

> ### Test Results:
> > All users completed the task successfully within times ranging from 1:54.94 to 4:54.76, with an average execution time of approximately 3 minutes and 10 seconds. The specific execution times were as follows:
> > - 2:27.22
> > - 4:54.76
> > - 4:54
> > - 2:38.71
> > - 1:54.94
> > - 4:11.00
> > 
> > The average execution time was _3 minutes and 10 seconds_. 

 > ### Usability Testing:
> > During usability testing, users provided valuable feedback on the application interface. The following recommendations were made to improve the user experience:
> > 
> > - **Adjust Interface Dimensions:** Some users mentioned that certain interface elements do not adjust correctly on different screen sizes, making navigation difficult and causing some buttons and text to not be displayed properly.
> > - **Clarify Navigation for Continuation or Recording:** Several users found the interface confusing when trying to continue the process or record a new audio. It was suggested that action buttons and instructions be made clearer and more visible.
> > - **Change Colors and Typography:** Users recommended modifying the color scheme as it felt uncomfortable on the eyes, and some mentioned that the text was not easily readable. A change in the font style and color palette was suggested for better readability.
> > - **Implement a "Skip" Button:** Some users stated that they did not want to complete all sections and suggested a "Skip" button to allow them to progress without having to fill out all fields. This would also improve the experience by providing more flexibility in the user flow.
> > - **Sectional Breakdown of Information:** It was suggested that the information should not be requested all at once, but rather broken down into smaller sections. This would make the recording process more manageable and avoid overwhelming the users with too much information at once.
> > - **Modify Navigation Arrows:** Some users pointed out that the navigation arrows were not intuitive and recommended modifying them to make them clearer and easier to understand.

> ### Conclusion and Next Steps:

> > Although all users successfully completed the task, several areas for improvement were identified in the user interface that could optimize the overall experience and reduce potential user frustration. Based on this feedback, the following changes will be implemented:
> > 
> > - Adjust the interface dimensions and make it more responsive across different screen sizes.
> > - Improve the clarity of action buttons and instructions to avoid confusion when continuing or recording.
> > - Modify the color scheme and font to make the interface more comfortable and readable.
> > - Add a "Skip" button for greater flexibility in user flow.
> > - Break the process into smaller sections to avoid overwhelming the user with too much information at once.
> > - Review and improve the navigation arrows for better user understanding.
> > - This approach will ensure the application is not only functional but also more intuitive and comfortable for the end-user.

## 5. Project Management

> ###  5.1  Backlog
> > The project backlog is a crucial component of our project management approach, helping to organize and prioritize tasks throughout the development process. It includes all the necessary tasks and user stories required to complete the Scanner de Hojas de Vida application. Tasks are categorized into three main sections: Not yet defined, In Progress, and Completed. Each task is assigned to the relevant team member and prioritized according to its importance and urgency.
> > 
> > The backlog is continuously updated on a weekly basis during our Agile sprints. As part of this iterative process, tasks are reviewed, reassigned if necessary, and adjusted to ensure alignment with the project's goals. The backlog also serves as a tool for tracking progress and making informed decisions about upcoming work.
> > 
> > ![image](https://github.com/user-attachments/assets/ae543711-205e-4183-b1f2-3a1b0c19c5ab)


> ###  5.2 Weekly Meetings
> > Each team member must answer these three questions at each weekly meeting:
> > * 1. What did you do last week?
> > * 2. What will you do this week?
> > * 3. Do you have any obstacles?

> > #### Luis Alejandro Castrillón:
> > * Last week:I worked on integrating and refactoring the code scripts that were separated. Additionally, I worked on improvements for the login.
> > * This week:I will continue organizing and improving the rest of the code little by little.
> > * Obstacle: My basic programming knowledge has helped, but this project has been a big challenge because of the high learning curve in a short time due to the technologies we are currently using.

> > #### Sara López Marín:
> > * Last week: I worked on the resume upload interface, the integration of the other HUs, and we also worked to improve text extraction and CV generation.
> > * This week: I will improve information extraction from CVs using more advanced models, with the help of AI and APIs.
> > * Obstacle: I still can't get the backend to process PDF files correctly and generate real user data.

> > #### Paula Inés Llanos:
> > * Last week: I worked on the persistence of CVs in the database, so that when a user uploads a photo or a CV file, it is directly stored in the Supabase database.
> > * Current week: I will continue researching how to extract information from CVs using OCR AI APIs.
> > * Obstacle: I haven't been able to get accurate information from the analyzed CV files or photos.

> > #### Samuel Rivero:
> > * Last week: Worked on integrating the AI to fill out the form, which will later be used to generate curriculums. Improved the user interface to make it more intuitive and refined aspects of my assigned HU.
> > * Current week: I will research and analyze how we can integrate all the code properly without errors. I’ll also work on fixing the issue with non-ASCII special characters when displaying the form.
> > * Obstacle: Handling special characters and accented letters, as well as managing the output formats provided by the LLM to distribute the information into the proper form. Additionally, I encountered some logic errors in the code.

> ###  5.3 Retrospectivee
> >
> > #### Continue doing:
> > * Document each change on GitHub with clear descriptions.
> > * Keep meetings short but effective.
> > * Integrate the HUs we've developed so far.
> > * Work in SupaBase and upload all data there.

> > #### Start doing:
> > * Work on the front end.
> > * Implement AI 100%
> > * Improve the form that stores audio information — it's still very rough and we can't do much with the data in its current state. We need to finish and polish that part.
> > * Handle special characters correctly, especially accented letters and the letter ñ, as they have caused some issues.

> > #### Stop doing:
> > * Work without thoroughly reviewing the requirements before starting.
> > * Ignoring testing until the last minute.
> > * Implementing new functionalities without first properly integrating the existing code.






