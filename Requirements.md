Requirements - Product backlog – Sprint backlog:

-   The current list of requirements should be well defined and well explained for any participant.
-   Indicator related to evolution between Sprints. Concretely, if there is some change, for example new requirements or modification inside an existing one, it should be specified.

---

## Requirements - Product Backlog

### Code Quality & Analysis

-   Integrate SonarQube: Ensure that the app’s codebase is continuously analyzed for code quality, bugs, and security vulnerabilities by integrating SonarQube into the CI/CD pipeline.
-   Outcome: Maintain a high standard of code quality, enforce best practices, and prevent code smells.

### User Interface Design

-   Tutorial Page Design: Design a user-friendly tutorial page introducing the app’s features and wellness dimensions.
-   Tasks Page Design: Create an intuitive tasks management page with dimension-based task categorization.
-   Journal Page Design: Design a rich-text-enabled journal page where users can write, reflect, and track moods.
-   Main Page Design: Develop the layout for the home screen, displaying summaries of tasks, moods, and dimensions.
-   Statistics/Insights Page Design: Design an insights page that visually represents mood evolution, journal history, and dimension states.
-   Chat Page Design: Design the chat page layout for interaction with the AI assistant.
-   Home Page Design: Define the layout of the home page, including task and mood summaries, assistant messages, and wellness insights.
-   Sign Up Page Design: Design the sign-up page following best UX practices for onboarding.
-   Login Page Design: Design a simple yet effective login page for easy access to user accounts.

### Database Setup and Management

-   Setup DB for Production: Configure a secure, scalable database for production usage.
-   Setup Local DB for Development: Set up a local database environment for developers to simulate production scenarios.
-   DB Schema Design: Define and design the database schema for storing user data, tasks, journal entries, etc.
-   Update UML Schema with NextAuth Tables: Reflect the addition of NextAuth-related tables in the database schema.
-   Integrate Drizzle ORM: Implement Drizzle ORM for easier database interactions with type safety and modern features.

### Authentication and Authorization

-   Setup OAuth Login: Implement OAuth for secure login, allowing users to sign in via third-party platforms.
-   Integrate NextAuth: Use NextAuth to handle authentication, enabling both email/password and OAuth-based logins.
-   Integrate Login with GitHub: Allow users to log in using their GitHub account via NextAuth.

### Page Implementation

-   App Layout: Develop the overall layout for the app, ensuring consistency across pages.
-   Theme Palette Design: Design a theme system, including both light and dark modes.
-   Login Page Implementation: Develop the login functionality based on the UI design.
-   Sign Up Page Implementation: Build the sign-up functionality.
-   Home Page Implementation: Implement the home page layout and functionality.
-   Welcome Page Implementation: Create the welcome page, allowing users to select language and theme.
-   Tutorial Page Implementation: Develop the tutorial page, guiding users through the app’s features.
-   Journal Page Implementation: Implement the journal page with CRUD operations, mood selection, and rich text editing.
-   Tasks Page Implementation: Implement the tasks page for users to create, edit, and manage tasks.
-   Insights Page Implementation: Build the insights page to display progress through visual summaries of mood and task data.
-   Chat Page Implementation: Develop the chat page for real-time interaction with the AI assistant.

### Theming & Localization

-   Theme Picker Implementation: Allow users to switch between light and dark themes dynamically.
-   Language Picker Implementation: Enable users to select their preferred language between English and Spanish.
-   Add MUI to NextJS: Integrate Material UI (MUI) components into the Next.js framework for better styling consistency and theming.

### Routing and Navigation

-   Setup Page Navigation: Implement page routing and navigation throughout the app.
-   URL Pages Specification: Define and map URL paths for the app’s various pages (login, home, journal, etc.).

### Progressive Web App (PWA)

-   Integrate PWA Specification: Ensure that the app is installable as a PWA with offline capabilities and push notifications.

### Branding & Assets

-   Look for Asset Sources: Source and compile assets like images, icons, and logos required for the app.

### CI/CD & Infrastructure

-   Create NextJS Template: Set up a base Next.js template for the project’s development.
-   Setup CI/CD Pipeline: Ensure automated testing and deployment processes using CI/CD tools.
