# Meeting - Week 4

**Date:** 08/11/2025  
**Participants:** Miguel Ángel Correa Piedrahíta, Laura Ortiz Usme, Samuel Lenis Mira, Valentina Zapata Acosta, Julian Osorio Alturo

---

## Progress Status

**[Miguel Ángel Correa Piedrahíta]**
1. What I did last week: Implemented the basic logic for generating personalized study plans.
2. What I will do this week: Integrate the plan generation module with the database to store user history.
3. Obstacles: Need final confirmation on the database schema from the team.

**[Laura Ortiz Usme]**
1. What I did last week: Designed the responsive UI for the main dashboard.
2. What I will do this week: Add the export-to-PDF functionality to the study plan view.
3. Obstacles: Encountering issues with layout consistency on mobile devices.

**[Samuel Lenis Mira]**
1. What I did last week: Configured the backend routes for user authentication and registration.
2. What I will do this week: Connect the authentication API with the frontend login form.
3. Obstacles: Delay in receiving the final UI mockups for the login page.

**[Valentina Zapata Acosta]**
1. What I did last week: Created the database structure and implemented initial seed data.
2. What I will do this week: Optimize database queries for faster plan retrieval.
3. Obstacles: Some queries are slower than expected due to large test datasets.

**[Julian Osorio Alturo]**
1. What I did last week: Worked on integrating Google Calendar API for plan synchronization.
2. What I will do this week: Finalize the calendar sync and add error handling for failed requests.
3. Obstacles: Limited API quota during testing, causing delays in integration.

---

## General Notes
- The plan generation logic is functional but needs optimization.
- Mobile UI needs additional refinement.
- API integrations are in progress and require more testing.

---

# Retrospective - Sprint week 4

## Keep Doing
- Maintain good communication within the team.
- Update the GitHub board daily.

## Start Doing
- Define tasks more clearly before starting them.
- Make smaller and more frequent commits.

## Stop Doing
- Waiting until the last moment to push changes.
- Failing to document decisions in the Wiki.

---

# Meeting - Week 8

**Date:** 09/05/2025  
**Participants:** Miguel Ángel Correa Piedrahíta, Laura Ortiz Usme, Samuel Lenis Mira, Valentina Zapata Acosta, Julian Osorio Alturo

---

## Progress Status

**[Miguel Ángel Correa Piedrahíta]**  
1. What I did last week: Completed the first version of the personalized study plan generator and tested it with seed data.  
2. What I will do this week: Connect the generator with the finalized database schema and begin storing user history.  
3. Obstacles: Still waiting for final confirmation of schema adjustments to avoid rewriting queries later.  

**[Laura Ortiz Usme]**  
1. What I did last week: Finalized the responsive design of the dashboard and validated it on different browsers.  
2. What I will do this week: Add the PDF export feature to the study plan view and refine mobile layouts.  
3. Obstacles: Some components lose alignment on small screens, requiring extra testing and fixes.  

**[Samuel Lenis Mira]**  
1. What I did last week: Implemented backend routes for authentication and validated them using Postman.  
2. What I will do this week: Integrate these routes with the frontend login page and test user flows end-to-end.  
3. Obstacles: Delay in receiving the final UI mockups for the login, causing integration to move slower.  

**[Valentina Zapata Acosta]**  
1. What I did last week: Built the database structure with initial seed data and tested core queries.  
2. What I will do this week: Optimize retrieval queries for study plans and create indexes to improve response times.  
3. Obstacles: Queries on large test datasets are running slower than expected, need optimization.  

**[Julian Osorio Alturo]**  
1. What I did last week: Developed the initial integration with Google Calendar API and achieved partial synchronization.  
2. What I will do this week: Finalize sync functionality and add robust error handling for failed requests.  
3. Obstacles: Limited Google API quota during testing is slowing down progress.  

---

## General Notes
- The study plan generator is working but needs to be linked to the database.  
- Mobile UI requires further refinement, especially in small devices.  
- API integrations (authentication and calendar) are progressing but need more testing.  
- Agreement to hold mid-week syncs to resolve blockers earlier.  

---

# Retrospective - Sprint week 8

## Keep Doing
- Maintain fluid communication in stand-ups and chats.  
- Keep the GitHub board updated daily.  
- Support teammates quickly when blockers arise.  

## Start Doing
- Define tasks and dependencies more clearly before development.  
- Commit changes more frequently and in smaller increments.  
- Write unit tests alongside implementation.  

## Stop Doing
- Waiting until the last day to push changes.  
- Leaving documentation of decisions incomplete.  
- Concentrating too many critical dependencies on one member.  

---

# Meeting - Week 13

**Date:** 10/20/2025  
**Participants:** Miguel Ángel Correa Piedrahíta, Laura Ortiz Usme, Samuel Lenis Mira, Valentina Zapata Acosta, Julian Osorio Alturo

---

## Progress Status

**[Miguel Ángel Correa Piedrahíta]**  
1. What I did last week: Integrated the final version of the recommendation engine with the task manager and completed unit testing for core functions.  
2. What I will do this week: Perform end-to-end testing across modules and prepare deployment on the Google Cloud instance.  
3. Obstacles: Some API calls to the recommendation engine still return inconsistent responses under heavy load.  

**[Laura Ortiz Usme]**  
1. What I did last week: Refined the final UI components for the dashboard and implemented loading and error states for a better UX.  
2. What I will do this week: Finalize styling consistency and build a responsive layout for the MVP presentation.  
3. Obstacles: Minor style conflicts when combining Tailwind and custom CSS modules.  

**[Samuel Lenis Mira]**  
1. What I did last week: Completed API integration for authentication and authorization with persistent sessions.  
2. What I will do this week: Add final logging and monitoring middleware to track user errors and API performance.  
3. Obstacles: Server logs generate duplicate entries under certain async events.  

**[Valentina Zapata Acosta]**  
1. What I did last week: Optimized database queries and added indexes to reduce response times by ~35%.  
2. What I will do this week: Run final data integrity checks and document database migration steps for production.  
3. Obstacles: Some migration scripts require manual validation to avoid foreign-key conflicts.  

**[Julian Osorio Alturo]**  
1. What I did last week: Finalized Google Calendar API integration and added user notifications for sync events.  
2. What I will do this week: Prepare the demo video showing the core functionality and deployment flow.  
3. Obstacles: Limited time slots to record and edit the demo with team availability.  

---

## General Notes
- All core MVP modules are complete and undergoing final testing.  
- Minor performance issues remain but are being tracked and resolved.  
- The team agreed to prepare deployment documentation and final presentation materials by the end of the week.  
- Internal demo scheduled for October 22 to validate integration and UX flow.  

---

# Retrospective - Sprint Week 13

## Keep Doing
- Maintaining strong collaboration and consistent communication through daily updates.  
- Testing each feature incrementally before integration.  
- Using the GitHub board to track progress and assign responsibilities clearly.  

## Start Doing
- Automating deployment steps with CI/CD to avoid manual errors.  
- Improving error logging and monitoring to detect issues early in production.  
- Preparing standardized documentation templates for future modules or extensions.  

## Stop Doing
- Leaving minor frontend issues for the last moment before a demo.  
- Overlapping tasks without explicit assignment, which causes redundant work.  
- Delaying retrospective notes until after deliverable submission.  


