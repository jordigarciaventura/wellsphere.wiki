## Project Cost Management:

-   Identify all resources that your project will need to execute properly.
-   How many months/years will take to finish the project? Justify your decision.
-   Quantify and qualify all costs related in the project resources.
-   Draw all tasks, subtasks, and resources in a Gantt chart. How many tasks/goals are achieved at this Sprint 1? Justify it.
-   Which are the costs at this stage (Sprint 1)?

---

### Human Resources:

The development team consists of **5 junior developers**, each responsible for critical components of the system’s architecture, including front-end development, back-end services, and API integrations. Their collaboration is essential for ensuring cohesive and efficient functionality across all modules of the system.

### Technological Resources:

The project leverages a combination of **free tools for now**, with the understanding that some tools will become paid services in the production stage. For the time being, all tools are being utilized in their free tiers to optimize costs, but when moving to production, some services, such as Vercel, Neon Postgres, and the OpenAI API, will require payment.

#### Free Tools:

-   **GitHub**: Used for version control, project collaboration, and continuous integration. The team utilizes it to manage code repositories and ensure code quality.
-   **Visual Studio Code**: A free, open-source code editor that boosts productivity with a wide range of extensions for development.
-   **Figma**: A free design tool that supports collaborative UI/UX design, allowing the team to create and prototype interfaces efficiently. While paid tiers exist for extended features, the free version suffices for this project.
-   **Azure AI**: Currently, we are using Azure AI for some of our AI-driven functionalities. However, its free tier has a very low usage limit, so we plan to shift to the OpenAI API once this limit is reached.

#### Free for Now, Paid in Production:

-   **Vercel**: We are using Vercel in its free tier to host and deploy the front-end of the system. However, for larger production deployments, a paid plan will be required to handle the increased traffic and advanced features.
-   **Neon Postgres**: For now, we are using the free tier of Neon Postgres to manage our database needs, but when scaling in production, the paid plan will be necessary to ensure better performance and storage capabilities.
-   **OpenAI API**: Although we are not using the OpenAI API at the moment, it is planned for future use to replace Azure AI due to its limitations. When this shift happens, the OpenAI API will be used in its paid tier to enable advanced machine learning capabilities.

By combining these **free tools** with selected **paid services in production**, the project effectively manages costs during development while preparing for the transition to production-level services.

### Time Estimation for Next Sprints:

Based on the first sprint, where **29 hours were estimated** and **23 hours were actually spent**, the **average time** for the upcoming sprints is calculated as follows:

Average time per sprint = (29 (estimated hours) + 23 (real hours)) / 2 = 26 hours

However, since we have **twice as much time available** for the remaining 2 sprints, each of these sprints will now have **52 hours** allocated. This is calculated as:

Time for each of the next 2 sprints = 26 hours * 2 = 52 hours


### Justification:

The project has a **final delivery deadline set for Christmas**, meaning the two remaining phases need to be aligned with this timeframe. The estimation for future sprints is based on the average between the hours initially planned and the actual hours worked in the first sprint. Given that we have **twice as much time** available, each of the next two sprints will have **52 hours** allocated, ensuring that the additional time is well distributed across the remaining work.

This approach allows for better planning and ensures that the team has sufficient time to complete the remaining phases, making it more feasible to meet the delivery deadline by Christmas.

### Sprint 1 Costs:

The cost of **Sprint 1** is exclusively based on the hourly rate of the developers involved, as no other paid services were utilized during this phase. We calculated the total cost by multiplying the number of hours worked by the hourly rate of the junior developers.

According to **[Talent.com](https://es.talent.com/salary?job=programador+junior#:~:text=El%20salario%20programador%20junior%20promedio,€%2010%2C77%20por%20hora)**, the average hourly rate for a junior developer in Spain is **10.77 euros**.

In Sprint 1, **23 hours** were worked, which leads to the following cost calculation:

Real Cost of Sprint 1 = 23 hours * 10.77 euros/hour = 247.71 euros


Thus, the total real cost for **Sprint 1** amounts to **247.71 euros**, which covers only the developer salaries.

### Estimated Cost with Paid Tools:

If paid tools had been used during Sprint 1, the estimated cost would have included the following:

- **Vercel**: The starting plan for Vercel is **$20/month**.
- **Neon Postgres**: The starting plan for Neon Postgres is **$19/month**.
- **ChatGPT-4**: Although we are not currently using the OpenAI API, we estimate that in production, we would incur an additional cost for ChatGPT-4. Based on a scenario where 100 users interact with ChatGPT, each generating an average of 31,500 words per month, the total usage would result in approximately **3.9 million tokens**. With a rate of **$1.25 per 1 million tokens**, this would lead to an additional cost of approximately **$4.92 per month**.

Thus, the total estimated cost with paid tools would be calculated as:

Estimated Cost of Sprint 1 = 23 hours * 10.77 euros/hour + $20 (Vercel) + $19 (Neon) + $4.92 (ChatGPT-4)

Converting the dollar amounts to euros (assuming 1 USD = 0.94 EUR for approximation):

$20 * 0.94 = 18.80 euros $19 * 0.94 = 17.86 euros $4.92 * 0.94 = 4.63 euros

Therefore, the estimated cost with paid tools would be:
Estimated Cost of Sprint 1 = 23 * 10.77 + 18.80 + 17.86 + 4.63 = 247.71 + 18.80 + 17.86 + 4.63 = 289.00 euros

Thus, the total estimated cost for **Sprint 1**, if paid tools had been used, would have been approximately **289.00 euros**.

### Projected Cost for Next Two Sprints (Developers Only):

For the next two sprints, each with **52 hours** of work, we will calculate the cost based only on the hourly rate of the developers, as done for Sprint 1. Using the rate of **10.77 euros/hour**, the projected cost is:

Cost per sprint = 52 hours * 10.77 euros/hour = 560.04 euros

For two sprints, the total cost would be:

Total cost for next 2 sprints = 560.04 euros/sprint * 2 sprints = 1,120.08 euros


Thus, the projected cost for the next two sprints, considering only developer salaries, would be **1,120.08 euros**.

### Projected Cost for Next Two Sprints (With Paid Tools):

If we also include the cost of the paid tools for the next two sprints, the estimated cost would include the following:

- **Vercel**: $20/month = 18.80 euros (per sprint).
- **Neon Postgres**: $19/month = 17.86 euros (per sprint).
- **ChatGPT-4**: $4.92/month = 4.63 euros (per sprint).

Now, we add these tool costs to the developer salary for each sprint:

Cost per sprint (with paid tools) = 52 hours * 10.77 euros/hour + 18.80 euros (Vercel) + 17.86 euros (Neon) + 4.63 euros (ChatGPT-4) = 560.04 + 18.80 + 17.86 + 4.63 = 601.33 euros per sprint

For two sprints, the total cost would be:

Total cost for next 2 sprints (with paid tools) = 601.33 euros/sprint * 2 sprints = 1,202.66 euros

Thus, the projected cost for the next two sprints, including developer salaries and paid tools, would be **1,202.66 euros**.

### Sprint 1 Achievements:

During **Sprint 1**, the team focused on establishing the essential foundation for the application. A total of **38 tasks** were completed, which formed the core of the project. Key achievements include:

- **Creation of the database**: The database structure was designed and implemented, providing the necessary backend to store and manage data.
- **Majority of Figma designs**: The team developed most of the Figma designs for the application, setting a clear path for future development.
- **Front-end development for essential pages**: The front-end for the most crucial pages was built, ensuring that the core functionality of the application is operational.

Although Sprint 1 was relatively shorter, it was highly focused on delivering the essential components required for the functioning of the application.

![image](https://github.com/user-attachments/assets/33f1570c-0077-4651-a537-5c51a3925ca5)

Gantt Chart: https://github.com/users/jordigarciaventura/projects/3/views/4