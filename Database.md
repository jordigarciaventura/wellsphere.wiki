Database model:
- Definition (for example: relational diagram)
- Explanation
- Decisions taken
- Indicator related to evolution between Sprints. Concretely, if there is some change, for example new requirements or modification inside an existing one, it should be specified.
---

For the database, we decided to use PostgreSQL. Not only is PSQL one of the most popular relational databases, but it also offers a robust set of features that ensure reliability, performance, and scalability.

To ease the database interactions, we use Drizzle ORM. This lightweight ORM simplifies database management by offering a type-safe interface, which helps prevent errors during development. Drizzle’s focus on simplicity allows us to write efficient queries while maintaining a clean and readable code. Lastly, Drizzle’s ability to handle migrations easily enhances our development workflow.

At first, we were between Drizzle ORM and Prisma ORM. We end up picking Drizzle mostly thanks to its type-safe interface. This feature asures that when there's a model that will run an invalid SQL query, the IDE or code editor that you are using will warn you of the error. Drizzle also handles migrations faster and smoother than Prisma ORM.

On the other hand, to work with the database we decided to add another level of abstraction. We created a folder called data-access which centralizes all the interactions with the orm. This folder contains files specifically designed for each table on the database, that contain the required methods to work with that specific table, like the basic operations (CRUD) and queries that are used a lot (for example, getUserById(id)).

Lastly, some of the tables are created to interact with NextAuth.js. Which is our chosen authentication library and requires some tables in the database to work correctly. The library is adapted to work with Drizzle and all the tables required by the library are stored in the authSchema.ts file.

The following image is a UML representation of the database:

![dbschema drawio (2)](https://github.com/user-attachments/assets/462b32bc-0e91-401e-ac52-0a7a6700b670)

