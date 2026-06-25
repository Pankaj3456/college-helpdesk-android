# College HelpDesk

College HelpDesk is an Android application for managing student support queries, faculty responses, ticket tracking, chat, file attachments, announcements, analytics, and notifications in a college environment.

## Features

- Student and faculty authentication flow
- Student ticket creation with category, priority, description, and attachments
- Faculty dashboard for ticket workload, analytics, and assigned issues
- Realtime ticket status updates: Open, In Progress, and Resolved
- Ticket-based chat between students and faculty
- Push notifications for ticket updates and messages
- Faculty and student announcements
- Profile, notification, and search screens
- File upload support using cloud storage integration

## Tech Stack

- Java
- Android SDK
- AndroidX, Material Components, ConstraintLayout
- Firebase Authentication
- Firebase Firestore
- Firebase Cloud Messaging
- Firebase Storage
- Supabase Storage
- Cloudinary
- Glide
- Gradle Kotlin DSL

## Screenshots

| Student Login | Student Home | Submit Ticket |
| --- | --- | --- |
| ![Student Login](screenshots/Student-login.jpg) | ![Student Home](screenshots/Student-home1.jpg) | ![Submit Ticket](screenshots/Submit-Ticket.jpg) |

| Faculty Login | Faculty Dashboard | Analytics |
| --- | --- | --- |
| ![Faculty Login](screenshots/Faculty-login.jpg) | ![Faculty Dashboard](screenshots/Faculty-dashborad1.jpg) | ![Analytics](screenshots/Analysis1.jpg) |

| Ticket Details | Chat | Announcements |
| --- | --- | --- |
| ![Ticket Details](screenshots/Ticket-details1.jpg) | ![Chat](screenshots/chat.jpg) | ![Announcements](screenshots/Announcement.jpg) |

## Project Structure

```text
College_Helpdesk3/
|-- app/
|   |-- src/main/java/com/example/myapplication/
|   |-- src/main/res/
|   `-- build.gradle.kts
|-- gradle/
|-- screenshots/
|-- build.gradle.kts
|-- settings.gradle.kts
`-- README.md
```

## Setup

1. Clone the repository.
2. Open the project in Android Studio.
3. Add your Firebase config file at:

   ```text
   app/google-services.json
   ```

4. Add your service account file only for local development if required:

   ```text
   app/src/main/assets/service_account.json
   ```

5. Sync Gradle.
6. Run the app on an emulator or Android device.

## Security Note

Do not commit real Firebase, service account, keystore, API key, or production credential files to GitHub. Use local files, environment-specific configuration, or your backend/server for private credentials.

## Author

Bharat
