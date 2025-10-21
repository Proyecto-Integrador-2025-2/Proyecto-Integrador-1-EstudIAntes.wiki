## 1.1 Deployment Diagram

<img width="1393" height="659" alt="image" src="https://github.com/user-attachments/assets/1323eca7-bf0d-4acb-9ef5-3afedc0044ce" />

### 1. Client (Browser)
- **What it is:** The computer or mobile phone of the Systems Engineering student at EAFIT.  
- **Technology:** Web browser (Chrome, Firefox, Edge, Safari).  
- **Connection:** Communicates with the Application Server via HTTP/HTTPS.  
- **Function:** Displays the user interface → menus, schedules, routines.  

### 2. Application Server
- **What it is:** The server where the EstudIAntes web application runs.  
- **Technology (MVP):**  
  - Backend: Python with Flask (based on the shared project structure).  
  - Frontend: HTML, CSS, JavaScript (templates served from Flask).  
- **Current execution:** Localhost on each student’s machine → `http://127.0.0.1:5000/`.  
- **Connections:**  
  - Receives requests from the Client (browser) via HTTP.  
  - Connects to the SQLite database (via SQLAlchemy as ORM).  
  - Future: May connect to an external AI service.  
- **Function:** Handles business logic → saving schedules, displaying routines, etc.  

### 3. Database Server (Data Server)
- **What it is:** The node where persistent data is stored.  
- **Technology (MVP):** SQLite (integrated into the project, simple and lightweight).  
- **Connection:** Communicates only with the Application Server through SQLAlchemy.  
- **Function:** Stores users, blocked schedules, free time slots, and routines.  

### 4. External AI Service (Future)
- **What it is:** An artificial intelligence provider that will automatically generate study plans.  
- **Technology (future example):** OpenAI API or similar.  
- **Connection:** HTTPS (REST API) from the Application Server.  
- **Function:** Processes schedules and generates a personalized study plan.  
- **Current state:** Not implemented in the MVP.  

### Simplified Flow
1. The user opens EstudIAntes in their browser.  
2. The browser sends requests to the Application Server (e.g., save schedule, view routine).  
3. The Application Server saves or queries data in SQLite.  
4. The result is returned to the browser and displayed in the interface.  
5. **Future:** When AI is integrated, the Application Server will send data to the external service and process the response.  

---

## 1.2 Component Diagram

<img width="1489" height="627" alt="image" src="https://github.com/user-attachments/assets/67ea8f16-ae12-4539-a66b-fd5ba793a4f9" />

### 1. User Interface (Frontend Web)
- **Purpose:** Displays the application in the browser (main menu, schedule management, weekly routine view).  
- **Technologies (current):**  
  - HTML, CSS, JavaScript  
  - Bootstrap (for responsive design)  
  - Flask Templates (Jinja2)  
- **Dependency:** Communicates with the Application Backend via HTTP.  

### 2. Application Backend
- **Purpose:** Core of the system, managing the business logic and rules.  
- **Technologies (current):**  
  - Python 3 + Flask  
  - Libraries: Flask, SQLAlchemy, etc.  
- **Submodules:**  
  - **Auth & User Management:** User login (basic, still under development).  
  - **Schedule Manager:** Manage fixed schedules, available study times, add/delete routines.  
  - **Routine Viewer:** Display occupied schedules in a weekly calendar.  
  - **Recommendation Engine (future):** Will connect to an external AI service to generate study plans.  

### 3. Database
- **Purpose:** Stores persistent user data (occupied schedules, available times, saved routines).  
- **Technologies (current MVP):**  
  - SQLite (lightweight, easy to use in development).  
  - ORM: SQLAlchemy.  
- **Dependency:** Connects only with the Application Backend.  

### 4. External AI Service (Future)
- **Purpose:** Provides intelligent recommendations for personalized study plans.  
- **Example technologies:** OpenAI API, HuggingFace API, or a custom-trained ML model.  
- **Current status:** Not implemented in the MVP.  
- **Dependency:** Will connect only with the Recommendation Engine in the Backend.  

### Dependency Summary (Updated)
- User Interface → depends on Application Backend.  
- Application Backend → depends on Database (SQLite) and, in the future, on External AI Service.  
- Inside Backend:  
  - Auth & User Management, Schedule Manager, and Routine Viewer are functional at different levels.  
  - Recommendation Engine is planned for future iterations.  

### Module Descriptions
- **User Interface:** Simple, responsive web interface for students to manage and view their schedules.  
- **Application Backend:** Core of the app, handles requests and logic using Flask.  
- **Auth & User Management:** Module for user authentication (login/registration, in progress).  
- **Schedule Manager:** Manages fixed schedules, study availability, and deletions.  
- **Routine Viewer:** Weekly view of occupied schedules.  
- **Recommendation Engine:** Future module for AI-generated study plans.  
- **Database:** Stores user data (SQLite + SQLAlchemy).  
- **External AI Service:** Third-party AI service for recommendations (future).  

---

## 1.3 Relational Database Model

![Relational Model](https://github.com/user-attachments/assets/e48c41dd-df8c-4f15-91b7-549fd27378db)

### 1. User
- **Primary Key (PK):** user_id  
- **Attributes:**  
  - name  
  - email  
  - password  
  - major (for MVP, fixed = Computer Science / Systems Engineering)  
  - semester  
  - registration_date  

### 2. Task
- **Primary Key (PK):** task_id  
- **Foreign Key (FK):** user_id → User(user_id)  
- **Attributes:**  
  - title  
  - description  
  - due_date  
  - priority (e.g., high, medium, low)  
  - status (pending, completed)  

### 3. Schedule
- **Primary Key (PK):** schedule_id  
- **Foreign Key (FK):** user_id → User(user_id)  
- **Attributes:**  
  - day_of_week  
  - start_time  
  - end_time  
  - activity (e.g., class, study, sports)  

### 4. Recommendation
- **Primary Key (PK):** recommendation_id  
- **Foreign Keys (FK):**  
  - user_id → User(user_id)  
  - task_id → Task(task_id) (optional, can be NULL)  
- **Attributes:**  
  - message  
  - generated_date  

### 5. ExtracurricularActivity (optional, but useful)
- **Primary Key (PK):** activity_id  
- **Foreign Key (FK):** user_id → User(user_id)  
- **Attributes:**  
  - name  
  - description  
  - frequency  

### Main Relationships
- A **User** can have many **Tasks**, **Schedules**, **Extracurricular Activities**, and **Recommendations**.  
- A **Recommendation** can be linked to a specific **Task** or be general (`task_id = NULL`).  
- A **Schedule** always belongs to a single **User**.  

### Notation (for the diagram)
- Rectangles = Tables.  
- Subdivision = attributes (PK at the top, then attributes, FK at the bottom).  
- Connectors = relationships (1:N, N:M if applicable).  
- PK = Primary Key.  
- FK = Foreign Key (explicit reference shown).  
