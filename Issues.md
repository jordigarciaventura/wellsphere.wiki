---

Sprint 2 - Technical document

Assignees: @DShRG, @jordigarciaventura, @hania-cs, @Oriol-Vilalta, @raphael-santosz
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Create a technical document (PDF) to show the state of the project at the end of Sprint 2.

## Tasks

-   [ ] Planification for current Sprint
    -   [ ] Sprint backlog tasks.
    -   [ ] Dedication time to each one (an estimation).
    -   [ ] Indicator related to evolution between Sprints. Concretely, if there is some change it should be specified.
-   [ ] Requirements - Product backlog – Sprint backlog
    -   [ ] The current list of requirements should be well defined and well explained for any participant.
    -   [ ] Indicator related to evolution between Sprints. Concretely, if there is some change, for example new requirements or modification inside an existing one, it should be specified.
-   [ ] Main use cases
    -   [ ] List.
    -   [ ] Reason to be essential.
    -   [ ] Indicator related to evolution between Sprints. Concretely, if there is some change it should be specified.
-   [ ] General architecture
    -   [ ] Definition (relational diagram, image, etc.).
    -   [ ] Explanation.
    -   [ ] Decisions taken.
    -   [ ] Indicator related to evolution between Sprints. Concretely, if there is some change it should be specified.
-   [ ] Database model
    -   [ ] Definition (for example: relational diagram).
    -   [ ] Explanation.
    -   [ ] Decisions taken.
    -   [ ] Indicator related to evolution between Sprints. Concretely, if there is some change, for example new requirements or modification inside an existing one, it should be specified.
-   [ ] Main screens design
    -   [ ] Relations.
    -   [ ] Decisions taken.
    -   [ ] Improvements to existing screens.
    -   [ ] Indicator related to evolution between Sprints. Concretely, if there is some change it should be specified.
-   [ ] Project Cost Management
    -   [ ] Are there any resources you need to add at this stage (Sprint 2)? Why?
    -   [ ] Update the project time period, if changed it and needed. Justify it.
    -   [ ] Update all project resources and costs at this Sprint 2.
    -   [ ] Draw all tasks, subtasks, and resources in a Gantt chart. How many tasks/goals are achieved at this Sprint 2? Justify it.
    -   [ ] Compare the evolution Sprint 1 vs Sprint 2 related with different resources, costs and time period. Explain it.
    -   [ ] Explain and justify which kind of revenue/income you expect for this project.

## Additional Information

-   The document should be well structured and easy to read.
-   It should contain all the information requested in the tasks.
-   Don't overcomplicate the document, keep it simple and clear.
-   Go straight to the point.
-   It shouldn't contain any spelling or grammar mistakes.
-   It's preferrable to use images and diagrams to explain the concepts.
-   Don't just attach images, explain them.
-   The document should include a front page with the project name, university, subject, teachers, the sprint number, the date, and the names of the participants.
-   A table of contents is required.
-   The images and diagrams should be referenced in the text and include a caption.

## Implementation Details

Use Google Docs so everyone can collaborate (share the link). Reuse the front page created on Overleaf for the first sprint.

---

Sprint 2 - Presentation

Assignees: @DShRG, @jordigarciaventura, @hania-cs, @Oriol-Vilalta, @raphael-santosz
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Create a presentation (slides) to show the state of the project at the end of Sprint 2.

## Tasks

-   [ ] Create the template
-   [ ] Specify the content
-   [ ] Create the slides
-   [ ] Assign the slides to each participant

## Additional Information

-   The template should be aligned with the technical document.
-   Avoid adding text to the slides, use bullet points and images.
-   The slides should be well structured and easy to follow.
-   The slides should be visually appealing (use light theme and 16:9 format).
-   Add the logo of the company on each slide (ensure it can be easily modified).
-   The slides should include a front page with the project name, university, subject, teachers, the sprint number, the date, and the names of the participants.
-   The slides should include a table of contents.
-   The content should be interesting and engaging, don't add boring slides.

## Implementation Details

Use Google Slides so everyone can collaborate (share the link). Make a big effort on the template so we can use the same for the next sprint and the final presentation.

---

Migrate MaterialUI to shadcn

Assignees: @jordigarciaventura
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Migrate the MaterialUI components to shadcn. MaterialUI is a great library but it's hard to customize, shadcn is very flexible and easy to use, so we will be able to create a unique design for the app.

## Tasks

-   [ ] Replace components
-   [ ] Update the dark/light theme

## Additional Information

-   When running `npm run build` the app should compile without errors.
-   The app should look the same as before but with the new components.
-   The dark/light theme should be working as before.

## Implementation Details

Remove the dependencies of MaterialUI from the project.

---

Integrate React Hook Form

Assignees: @jordigarciaventura
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Install and integrate React Hook Form to manage the forms in the app. This library is very powerful and easy to use, it will help us to create complex forms with validation and error handling.

## Tasks

-   [ ] Install React Hook Form
-   [ ] Replace the current forms with React Hook Form

## Additional Information

-   The forms should work as before but using React Hook Form.
-   The validation and error messages should be internationalized.
-   The loading state should be managed by the library.

## Implementation Details

Use the documentation of React Hook Form to learn how to use it. Maybe you need to integrate some schema validation library like Zod.

---

Journal rich text editor

Assignees: @jordigarciaventura
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Create a rich text editor for the journal page. The user should be able to write formatted text (headings, bold, italic, lists, etc.). Adding images is not required, but it's a nice to have (at least just providing the URL, without uploading them).

## Tasks

-   [ ] Install a rich text editor library.
-   [ ] Integrate the library in the journal page.

## Additional Information

-   The user should be able to write formatted text in the journal page.
-   The text can be saved in the database.
-   The text can be loaded from the database.
-   It should work well for mobile and desktop.

## Implementation Details

There exists markdown or WYSIWYG editors. Choose the easist to integrate and use.

---

Insights route redesign

Assignees: @raphael-santosz
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Redesign the insights route to match the new design of the app, improve it and make the the desktop version too.

## Tasks

-   [ ] Specify the data to show.
-   [ ] Specify how to show the data.
-   [ ] Create the new design for desktop.

## Additional Information

-   The charts should be easy to read and understand.
-   The data should be meaningful and useful for the user.
-   The design should match the rest of the app.
-   The mobile and desktop versions should be consistent.
-   Use the colors of the dimensions.

## Implementation Details

Create a section in Figma for this route and add at least two frames, one for the design for mobile and other for desktop. You can use screenshots from some JS chart library to show the data. Because making the charts is hard, maybe it's easier to make them in the app first and then take screenshots and place them in the Figma design.

---

Tasks route redesign

Assignees: @raphael-santosz
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Improve the current tasks route design and add the desktop version.

## Tasks

-   [ ] Show dimensions for each task.
-   [ ] Add checkboxes to mark tasks as done.
-   [ ] Create the new design for desktop.
-   [ ] Show habits in a different section.

## Additional Information

-   The design should match the rest of the app.
-   The mobile and desktop versions should be consistent.

## Implementation Details

Create a section in Figma for this route and add at least two frames, one for the design for mobile and other for desktop.

---

New task route redesign

Assignees: @raphael-santosz
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Improve the current new task route design and add the desktop version.

## Tasks

-   [ ] Use the colors of the dimensions for the category selector.
-   [ ] Merge start and end date in the date field (specifying the start/end time can be optional).
-   [ ] Add reminder button to configure notifications.
-   [ ] Add recurrence button (see Google Calendar for inspiration).
-   [ ] Create the new design for desktop.

## Additional Information

-   The design should match the rest of the app.
-   The mobile and desktop versions should be consistent.

## Implementation Details

Create a section in Figma for this route and add at least two frames, one for the design for mobile and other for desktop.

---

Task route design

Assignees: @raphael-santosz
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Create a design for the task route, for mobile and desktop.

## Tasks

-   [ ] Show the task details.
-   [ ] Show an edit button.
-   [ ] Show a delete button.
-   [ ] Show the dimension of the task.
-   [ ] Show the date of the task.
-   [ ] Show the recurrence of the task.
-   [ ] Show the reminders of the task.

## Additional Information

-   The design should match the rest of the app.
-   The mobile and desktop versions should be consistent.

## Implementation Details

Create a section in Figma for this route and add at least two frames, one for the design for mobile and other for desktop.

---

Journal route redesign

Assignees: @hania-cs
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Improve the current journal route design and add the desktop version.

## Tasks

-   [ ] Move the mood selector below the week calendar.
-   [ ] Change mood emojis (see Daylio for inspiration).
-   [ ] Remove the `Write` button because the journal should be always editable.
-   [ ] Add a button for answering a questionnaire.
-   [ ] Show the answers of the questionnaire in the journal.
-   [ ] Create the new design for desktop.

## Additional Information

-   The design should match the rest of the app.
-   The mobile and desktop versions should be consistent.

## Implementation Details

Create a section in Figma for this route and add at least two frames, one for the design for mobile and other for desktop.

---

Login route redesign

Assignees: @hania-cs
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Improve the current login route design and add the desktop version.

## Tasks

-   [ ] Add a button for login with Google.
-   [ ] Add a button for login with GitHub.
-   [ ] Create the new design for desktop.

## Additional Information

-   The design should match the rest of the app.
-   The mobile and desktop versions should be consistent.

## Implementation Details

Create a section in Figma for this route and add at least two frames, one for the design for mobile and other for desktop.

---

Signup route redesign

Assignees: @hania-cs
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Improve the current signup route design and add the desktop version.

## Tasks

-   [ ] Add a button for signup with Google.
-   [ ] Add a button for signup with GitHub.
-   [ ] Create the new design for desktop.

## Additional Information

-   The design should match the rest of the app.
-   The mobile and desktop versions should be consistent.

## Implementation Details

Create a section in Figma for this route and add at least two frames, one for the design for mobile and other for desktop.

---

Improve PWA manifest

Assignees: @DShRG
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Improve the PWA manifest to make the installation process more user-friendly.

## Tasks

-   [ ] Add screenshots from the Figma design.
-   [ ] Add some description when installing the app.
-   [ ] Modify the color of the top bar to match the main primary color of the app.
-   [ ] Add multiple languages.

## Additional Information

-   Get a good score on Lighthouse.
-   Get a good score on PWA Builder.
-   The icon should look good on every device.

## Implementation Details

Ensure you know each of the features that you write in the manifest.ts file. Try to install this app: [squoosh](https://squoosh.app/) as an example.

You can find information about the translations in the [w3 specification](https://www.w3.org/TR/localizable-manifests/#example-5).

Look these resources:

-   https://github.com/elegantapp/pwa-asset-generator
-   https://www.pwabuilder.com/
-   https://maskable.app/

---

Login with Google

Assignees: @Oriol-Vilalta
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Add the possibility to login with Google in the app.

## Tasks

-   [ ] Add login with Google button.
-   [ ] Add sign up with Google button.

## Additional Information

-   The user should be able to login with Google.
-   The user should be able to sign up with Google.

## Implementation Details

Use the Google OAuth2 API to authenticate the users.

---

Get AI free API access

Assignees: @Oriol-Vilalta
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Get access to a free AI API to use in the app.

## Tasks

-   [ ] Access to an LLM API.
-   [ ] Access to an Embedding API.
-   [ ] Access to a Speech to text API.

## Additional Information

-   The APIs should be free.
-   The free tier should be enough for the app.

## Implementation Details

Look for the APIs in the following providers: OpenAI, Google, Azure, Amazon.

Useful links:

-   https://openai.com/form/researcher-access-program/
-   https://openai.com/contact-sales/
-   https://cloud.google.com/free/

---

Tasks route implementation

Assignees: @jordigarciaventura
Labels: enhancement
Milestone: Sprint 2
Projects: wellsphere - Scrum

## Description

Implement the tasks route.

## Tasks

-   [ ] Create the tasks route.
-   [ ] Add the tasks to the database.
-   [ ] Show the tasks in the route.
-   [ ] Mark tasks as done.
-   [ ] Delete tasks.
-   [ ] Go to task route when clicking on a task.

## Additional Information

-   When running `npm run build` the app should compile without errors.
-   The design should match the Figma design.
-   The tasks should be saved in the database.

## Implementation Details

Try to use tailwind to style the components.
