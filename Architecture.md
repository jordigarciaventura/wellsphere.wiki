General architecture:

-   Definition (relational diagram, image, etc.)
-   Explanation
-   Decisions taken
-   Indicator related to evolution between Sprints. Concretely, if there is some change it should be specified.

---

## Architecture

![alt text](architecture.png)

### Definition

The architecture of the app follows a cloud-based, scalable structure that ensures seamless multiplatform support across web and mobile devices. Below is an overview of the architecture and its key components:

-   Frontend: Built using Next.js, a React framework with server-side rendering for better performance and SEO optimization.
-   Backend: Uses Neon PostgresDB for a scalable and performant database solution.
-   CI/CD: Managed by Vercel, enabling continuous integration and delivery, automatic deployments, and HTTPS for security.
-   AI Assistant: Integrated using Azure AI Studio for AI-powered interactions and insights.
-   Code Quality: Ensured through SonarQube for continuous static code analysis.
-   Version Control: Hosted on GitHub, with Git SCM to track code changes and handle collaboration.

### Explanation

The architecture is centered around a Next.js application that serves both the website and mobile app via progressive web app (PWA) capabilities. This allows for one codebase that can be deployed across platforms, reducing maintenance overhead and ensuring consistent functionality.

-   Frontend: Next.js provides fast rendering capabilities, while Material UI (MUI) is used for design consistency across pages. The frontend interacts with the backend using REST APIs or GraphQL.

-   Backend: The backend uses Neon PostgresDB for data storage, handling user information, journal entries, tasks, and more. The use of Drizzle ORM ensures type safety and ease of database management.

-   CI/CD & Hosting: Vercel automates deployments and manages scaling, ensuring the app remains performant even with increased traffic. Vercel also handles security concerns, offering automatic HTTPS.

-   AI Features: The AI assistant is integrated via Azure AI Studio. It powers personalized insights, task suggestions, and mood analysis based on user interactions.

-   Code Quality & Analysis: SonarQube is integrated into the CI/CD pipeline to ensure clean, maintainable, and secure code, flagging issues before they reach production.

### Decisions Taken

-   Next.js for Multiplatform Development: The decision to use Next.js stems from its robust capabilities in server-side rendering, PWA support, and its seamless integration with Neon PostgresDB. This allows for efficient handling of both mobile and web interfaces.

-   Neon PostgresDB for Scalability: We opted for Neon as it offers a cloud-native, serverless architecture for PostgreSQL databases, ensuring we can handle increasing traffic without sacrificing performance.

-   Vercel for CI/CD and Deployment: The choice to use Vercel ensures smooth deployment pipelines, automatic scaling, and HTTPS without manual configuration, which simplifies infrastructure management.

-   Azure AI Studio for AI Integration: The use of Azure AI Studio was chosen because of its accessibility, free student plan, and robust tools for developing conversational AI models, which are essential for the assistant feature.

-   SonarQube for Code Quality: Implementing SonarQube ensures high code quality through automatic detection of bugs, code smells, and security vulnerabilities, integrating seamlessly into the CI pipeline.

### Evolution Indicator

At the end of this sprint we have realized that the Azure AI Studio free limits are not enough for our needs, so we are considering using Google Cloud free tier or the OpenAI one.
