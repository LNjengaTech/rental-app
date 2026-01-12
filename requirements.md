### Summary of my "Tech Stack" so far:
1. Framework: Next.js

2. Database: Supabase(PostgreSQL)

3. ORM: Prisma(Database queries)

4. Auth: Clerk(User accounts)

5. UI: Lucide Icons + React Hook Form + Zod

6. Data: Axios + React Query

7. Testing: Jest + Cypress 

### Installations and the reasons

npm i -D jest ts-jest @types/jest cypress 
npm i lucide-react
npm i @clerk/nextjs
npm i prisma @prisma/client zod react-hook-form @tanstack/react-query axios


1. **Database & Schema Layer**
    These tools handle how data is structured and stored in Supabase.

    **prisma**: This is the CLI(Command Line Interface). I use it during development to sync the schema.prisma file with the database and to open Prisma Studio to view the data.

    **@prisma/client**: This is the Query Builder, the actual code I use inside the API routes to fetch or save data(e.g., db.property.findMan()). It is automatically generated based on the schema.

2. **Validation & Security Layer**
    Before I save data to the database, I need to make sure it is vali(e.g., a "Rent Amount" must be a number, not text).

    **zod**: A schema declaration and validation library. I define what a "Tenant" or "Lease" should look like. If a user tries to submit a form with missing information, Zod will catch the error before it ever touches the database.

    In a modern web application, these dependencies form a powerful "pipeline" for the data—from the database all the way to the user's browser.

    Here is how each one functions in the rental management project:

3. **Form & User Input Layer**
    This handles how the landlord or tenant interacts with the app.

    **react-hook-form**: Manages the state of the HTML forms. It makes forms performant by preventing unnecessary page re-renders. It works perfectly with Zod to show validation errors(like "Email is required") to the user in real-time.

4. **Networking & Data Fetching Layer**
    These tools handle the "delivery" of data between the frontend(the browser) and the backend(the server).

    **axios**: A promise-based HTTP client. It is the "messenger" that sends the data from the browser to the API endpoints.

    **@tanstack/react-query**: Often called the "Server State" manager. While Axios fetches the data, React Query manages it. It handles:

    Caching: So the app feels instant when navigating back to a page.

    Loading States: Easily showing a "Loading..." spinner.

    Auto-refetching: Updating the list of properties automatically if the data changes.

5. **The Visual Layer**
    **lucide-react**: This is a library of beautiful, lightweight icons. Instead of finding and downloading individual images, I can simply import components like <Home />, <User />, or <CreditCard /> to make the dashboard look professional and intuitive.

6. **The Security Layer**
    **@clerk/nextjs**: This is a complete Authentication & User Management system.

    While I are using Supabase for the database, many developers use Clerk instead of "Supabase Auth" because Clerk provides pre-built, high-quality UI components(like sign-in forms and user profile buttons) that are easier to set up.

    In the app, Clerk will handle the login/session, and I will use the Clerk User ID inside the Prisma database to link a specific landlord to their properties.



### Life of a Data Request

Phase 1: **The User Interface(Frontend)**
Form Entry: The landlord types the property details into a form. Lucide-React provides a "Home" icon next to the input field to make it look nice.

State Management: React-Hook-Form tracks every keystroke. It ensures the page doesn't lag or reload while the user is typing.

Validation: As soon as the landlord clicks "Submit," Zod checks the data.

Example: If the landlord left the "Monthly Rent" field empty, Zod stops the process and tells React-Hook-Form to show an error message: "Rent must be at least $1."

Phase 2: **The Security Check(Auth)**
Identity: Before the data leaves the browser, Clerk checks the user's "Session."

Protection: It confirms, "Yes, this is Landlord #123, and they are authorized to add properties." It attaches a secure token to the request.

Phase 3: **The Handshake(Networking)**
The Trigger: TanStack Query(React Query) notices the user wants to "mutate"(change) data. It initiates the request.

The Messenger: Axios takes that "Sunset Apartments" data and the Clerk token, then sends it over the internet to the Next.js API route.

Phase 4: **The Database(Backend)**
The Translation: Inside the API, Prisma Client receives the JavaScript object. It translates it into a precise SQL command that PostgreSQL understands.

The Storage: Prisma sends that command to Supabase. Supabase saves "Sunset Apartments" into the database tables.

Success: Supabase tells Prisma it's done; Prisma tells the API; the API tells Axios.

Phase 5: **The "Magic" Update**
Cache Invalidation: React Query sees the success message. It automatically knows that the "List of Properties" is now outdated.

Auto-Refetch: Without the landlord refreshing the page, React Query uses Axios to ask Prisma for the new list.

UI Update: "Sunset Apartments" instantly appears at the top of the list.

Phase 6: **The Quality Assurance(Background)**
Unit Testing: In the background, Jest has already verified that the "Total Rent" logic works for different currency types.

E2E Testing: Cypress runs a "headless" browser once a day to pretend to be a landlord and ensure this entire 5-step flow isn't broken by a new code update.