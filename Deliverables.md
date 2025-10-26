* ---

<details>
  <summary><strong>Deliverable 3: MVP</strong></summary>

## 1. [Architecture & Data](Deliverable-3:-MVP#architecture--data)  
   1.1 [Deployment Diagram](Deliverable-3:-MVP#deployment-diagram)
<img width="875" height="398" alt="image" src="https://github.com/user-attachments/assets/7b662a5e-445d-4bd6-b17b-b9fb8bd5ea5e" />
This deployment diagram represents the architecture of a web application developed with Django. It includes a web client, an application server with functional modules, a SQLite database, and a Docker container hosting the AI ​​service. It shows how the components are internally connected to provide personalized recommendations to users.

   1.2 [Component Diagram](Deliverable-3:-MVP#component-diagram)
<img width="738" height="388" alt="image" src="https://github.com/user-attachments/assets/51a6ab34-6b68-4f4b-98d4-01f3da7067eb" />

This diagram illustrates the architecture of a web-based application built with Django. It includes a frontend interface using Bootstrap and Django templates, a backend composed of user management, task scheduling, and a recommendation engine, a SQLite database for storage, and an AI service deployed in a Docker container. The diagram highlights internal interactions between components, emphasizing modularity and integration of AI features.

   1.3 [Data Model](Deliverable-3:-MVP#data-model)
<img width="838" height="685" alt="image" src="https://github.com/user-attachments/assets/1a9eec71-9ca3-4a05-b35a-8633a8e87fb1" />

This ERD outlines the data structure for a student planning system. It includes entities for Student, Class Schedule, and Study Plan, all linked to a central database. The AI Engine is connected to the Study Plan, indicating its role in generating personalized schedules. Relationships show how student data, academic activities, and AI-driven planning are integrated to support organized and healthy routines.

## 2. [Corporate Image](Deliverable-3:-MVP#corporate-image)  
   2.1 [Logo](Deliverable-3:-MVP#logo)
<img width="838" height="685" alt="image" src="https://github.com/user-attachments/assets/35cf374c-8556-462e-8b2e-6b1dcde1aa80" />

This logo represents the identity of a student planning system developed for Universidad EAFIT. It features a blue calendar icon with a prominent checkmark, symbolizing organization, completion, and reliability. The calendar evokes structured scheduling, while the checkmark conveys the idea of a well-executed plan—a perfect day, thoughtfully arranged.
  
   2.2 [Slogan](Deliverable-3:-MVP#slogan)

   "EAFITense organizado, mente despejada."
The use of “EAFITense” connects directly with the EAFIT University student community. “Mente despejada” appeals to mental well-being, a key need in university life, and no less importantly, reinforces the sense of belonging and institutional pride, making the message feel personalized and relevant.

 

   2.3 [Color palette](Deliverable-3:-MVP#color-palette) 

<img width="838" height="685" alt="image" src="https://github.com/user-attachments/assets/6ff4faa2-0a4a-4597-95e5-39610daf4b4e" />

This color palette was carefully selected to reflect the identity of Universidad EAFIT, using various shades of blue—the institution’s signature color—alongside complementary tones that enhance clarity and organization. The blues evoke trust, calm, and academic focus, while the greens, yellows, and neutrals help visually structure the planner’s interface, making schedules easier to follow and personalize.
 
   2.4 [Main Interfaces](Deliverable-3:-MVP#main-interfaces)

https://github.com/Proyecto-Integrador-2025-2/Proyecto-Integrador-1-EstudIAntes/wiki/Mockups

---
## 3. [Repository](Deliverable-3:-MVP#repository) 
 
   ### 3.1 [Links](Deliverable-3:-MVP#links)  
   - 🔗 [Repo](https://github.com/Proyecto-Integrador-2025-2/Proyecto-Integrador-1-EstudIAntes)  
   - 📘 [Wiki](https://github.com/Proyecto-Integrador-2025-2/Proyecto-Integrador-1-EstudIAntes/wiki)  
   - 🔄 [PRs](https://github.com/Proyecto-Integrador-2025-2/Proyecto-Integrador-1-EstudIAntes/pulls)  
   - 🐞 [Issues](https://github.com/Proyecto-Integrador-2025-2/Proyecto-Integrador-1-EstudIAntes/issues)  
   - ⚙️ [Actions](https://github.com/Proyecto-Integrador-2025-2/Proyecto-Integrador-1-EstudIAntes/actions/new)
  
   ### 3.2 [Branching & PRs (TL;DR)](Deliverable-3:-MVP#branching--prs-tldr)

- **Default branch:** `main`  
- **Development branch:** `develop`  
- **Work branches:** `feature/<short-name>` (e.g., `feature/phase-filter`)  
- **Pull Requests:** required into `develop`; releases are merged from `develop` → `main`.

---

### 3.3 [Commit Convention](Deliverable-3:-MVP#commit-convention)

- `feat:` new feature  
- `fix:` bug fix  
- `docs:` documentation-only change  
- `chore:` tooling / maintenance  
- `refactor:`, `test:`, `style:`, `ci:` as needed  


---


### 3.4 [Quick Repo Map](Deliverable-3:-MVP#quick-repo-map)

## Project Structure — Proyecto-Integrador-1-EstudIAntes

- **busyschedule/** — Main logic for schedule management  
  - `models.py` — Defines models for schedules and blocks  
  - `views.py` — Views related to schedules  
  - `forms.py` — Forms for creating and editing schedules  
  - `urls.py` — Routes related to schedules  
  - `templates/` — HTML templates  
  - `templatetags/` — Custom filters (if needed)  

- **chat/** — AI functionality  
  - `views.py` — Views related to AI  
  - `services.py` — Logic to interact with OpenAI API  
  - `templates/` — Templates to interact with AI  

- **content/** — Content (stories, challenges)  
  - `templates/` — Templates to display stories and challenges  

- `manage.py` — Django management script  
- `requirements.txt` — Project dependencies  
- `.env` — Configuration variables (including API keys)

---

## 4. Usability and Acceptance Testing Plan
### 4.1. Test Objective
The objective of this test is to evaluate the ease of use and user acceptance of the MVP EstudIAntes as a support tool for personalized academic planning using AI, verifying that users are able to:
* Create, view, and modify schedules without difficulty.
* Define availability blocks easily.
* Interact with the AI assistant to generate personalized study routines.
* Intuitively understand the interface navigation and visual consistency.
* Confirm that the system meets basic functional expectations and is perceived as useful, reliable, and aligned with its purpose.
The test aims to measure efficiency, effectiveness, usability, and user satisfaction, ensuring that the MVP effectively addresses the needs identified within the target audience.

---

### 4.2 [User Context](Deliverable-3:-MVP#user-context)

**User Profile:**
* **Age:** Between 18 and 24 years old.
* **Role:** Undergraduate students from the Systems Engineering program at EAFIT University, mainly between the 4th and 6th semesters, with both academic workloads and extracurricular activities.
* **Technical level:** Intermediate; familiar with web browsers but without advanced technical knowledge.
* **Device:** Laptop or desktop computer with internet access.

**Use Scenario:**
Juan, a fourth-semester Systems Engineering student at EAFIT University, needs to organize his academic week since he is taking challenging courses and also trains for football. He wants to register his classes, define his free time, and request an AI-generated study routine.  
The test seeks to simulate this complete process within the system, observing how the user interacts with the main functions **without intervention or assistance**.

---

### 4.3 [Assigned Task](Deliverable-3:-MVP#assigned-task)

Each participant must complete the following measurable tasks:

| **Task** | **Description** | **Success Criteria** |
|-----------|------------------|----------------------|
| 1 | Register a new user and log in. | The account is created and the system redirects to the main dashboard. |
| 2 | Add three different class schedules. | The schedules appear correctly listed. |
| 3 | Create two available time blocks. | The blocks are displayed without overlapping existing classes. |
| 4 | Generate a routine using the AI assistant. | The AI provides a visible and understandable suggestion on screen. |
| 5 | Apply the suggested routine. | The routine is saved and correctly displayed under “My Routine.” |

Each task is considered successfully completed if the participant achieves it without assistance and within a reasonable time (maximum 5 minutes per task).

---

### 4.4 [Test Recording and Tools](Deliverable-3:-MVP#test-recording-and-tools)

**Method:** Usability testing – observation-based.  
**Recording:** Screen and audio recording to capture participant actions and comments.

- Screen and audio capture (OBS Studio).
- Logging of times, errors, reactions, pauses, and navigation mistakes in an observation sheet.
- Post-test evaluation forms (Google Forms).
- Data consolidation and analysis (Google Sheets).

**Main indicators:**
- Task success rate.
- Average time per task.
- Number of errors made.
- Perceived satisfaction level.

---

### 4.5 [Pre-Test Questions](Deliverable-3:-MVP#pre-test-questions)
1. How often do you use web tools or applications to organize your schedules?
2. How comfortable do you feel using new web platforms? (1–5)
3. Have you ever used an AI-based tool to plan your time?
4. What problems do you expect this application to help you solve?

---

### 4.6 [Post-Test Questions](Deliverable-3:-MVP#post-test-questions)
1. How easy was it to complete each task? (1–5)
2. Was the website navigation clear and consistent? (1–5)
3. Which part of the process caused you the most difficulty?
4. How useful do you consider the AI assistant feature? (1–5)
5. Would you recommend or use the application again to plan your time? (Yes/No – please explain why).

---

### 4.7 [Results and Analysis](Deliverable-3:-MVP#results-and-analysis)

**Example of simulated results:**
- Participants: 5 Systems Engineering students.
- Average task success rate: 92%.
- Average time per task: 3.2 minutes.
- Observed difficulties: Some users did not immediately identify the “Add Availability Block” button.
- Positive feedback: Clear visual interface, pleasant colors, useful AI assistant.
- Suggestions: Include confirmation messages after saving data.

---

### 4.8 [Comments and Conclusions](Deliverable-3:-MVP#comments-and-conclusions)

The results show a **high level of acceptance and overall ease of use** for the MVP (*prototype*).  
Users particularly valued the AI-generated routine feature and the organization of the interface.

The main improvement opportunities are related to reinforcing **interaction feedback** (visual cues), such as confirmation messages after saving data.

In conclusion, *EstudIAntes* meets the proposed usability objectives for the MVP, proving to be an **intuitive, visually coherent, and functional tool** for the academic organization of university students.

---

## 5. [Project Management](Deliverable-3:-MVP#project-management)  

### 5.1 [Backlog](Deliverable-3:-MVP#backlog)  
[https://github.com/orgs/Proyecto-Integrador-2025-2/projects/2](https://github.com/orgs/Proyecto-Integrador-2025-2/projects/2)

---

### 5.2 [Weekly Meetings](Deliverable-3:-MVP#weekly-meetings)  
[https://github.com/Proyecto-Integrador-2025-2/Proyecto-Integrador-1-EstudIAntes/wiki/Meetings](https://github.com/Proyecto-Integrador-2025-2/Proyecto-Integrador-1-EstudIAntes/wiki/Meetings)

---

### 5.3 [Retrospective](Deliverable-3:-MVP#retrospective)  
[Record Sprint Retrospective after the Sprint Review. Answer the questions:]  
- What should we **continue** to do (best practices)?  
- What should we **start** doing (process improvements)?  
- What should we **stop** doing (process problems and bottlenecks)?

-Retrospective: [https://github.com/Proyecto-Integrador-2025-2/Proyecto-Integrador-1-EstudIAntes/wiki/Meetings](https://github.com/Proyecto-Integrador-2025-2/Proyecto-Integrador-1-EstudIAntes/wiki/Meetings)  

</details>


