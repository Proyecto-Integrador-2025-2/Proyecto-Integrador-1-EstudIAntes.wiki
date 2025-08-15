<html>
<body>
<hr>
<h1>1. <strong>Introduction</strong></h1>
<p>This section provides an overview of the <strong>requirements specifications</strong> and the <strong>scope</strong> of the <strong>EstudIAntes</strong> system. It includes the product perspective, main functions, user characteristics, and system limitations.</p>
<hr>
<h2><strong>1.1 Product Perspective</strong></h2>
<p><strong>EstudIAntes</strong> is an independent, web-based application designed to generate <strong>personalized weekly study plans</strong> for university students using <strong>artificial intelligence</strong>.</p>
<p>It is not part of a larger enterprise system but can be expanded in future versions to connect with external tools such as <strong>Google Calendar</strong> or <strong>Microsoft Outlook</strong>.</p>
<p><strong>Operational Constraints:</strong></p>
<ul>
<li>
<p><strong>System interfaces:</strong> No dependencies on other enterprise systems; optional future integration with third-party calendar APIs.</p>
</li>
<li>
<p><strong>User interfaces:</strong> Accessible via a responsive web interface (desktop and mobile) through any modern web browser.</p>
</li>
<li>
<p><strong>Hardware interfaces:</strong> No special hardware required; standard computer or mobile device with internet access.</p>
</li>
<li>
<p><strong>Software interfaces:</strong> Web application built with front-end and back-end technologies (potentially Django or similar framework), integrated with an AI API (e.g., OpenAI).</p>
</li>
<li>
<p><strong>Communications interfaces:</strong> HTTPS protocol for secure data transfer between client and server.</p>
</li>
<li>
<p><strong>Memory:</strong> Minimal memory requirements on the client side; server storage for user accounts and schedules.</p>
</li>
<li>
<p><strong>Operations:</strong> Runs 24/7 on a cloud-based server; minimal downtime for updates.</p>
</li>
<li>
<p><strong>Site adaptation:</strong> Configurable for different institutions (default time blocks, academic terms, language options).</p>
</li>
</ul>
<hr>
<h2><strong>1.2 Product Functions</strong></h2>
<p>Main system functions:</p>
<ol>
<li>
<p>User registration and authentication.</p>
</li>
<li>
<p>Input of class schedules and unavailable times.</p>
</li>
<li>
<p>Input of available study blocks.</p>
</li>
<li>
<p>AI-based generation of personalized weekly study plans.</p>
</li>
<li>
<p>Option to save and view generated plans.</p>
</li>
<li>
<p>Responsive design for mobile and desktop.</p>
</li>
<li>
<p>Optional plan regeneration or manual editing (future version).</p>
</li>
</ol>
<hr>
<h2><strong>1.3 User Characteristics</strong></h2>
<ul>
<li>
<p><strong>Target group:</strong> EAFIT Systems Engineering students.</p>
</li>
<li>
<p><strong>Educational level:</strong> Undergraduate.</p>
</li>
<li>
<p><strong>Technical expertise:</strong> Basic computer and internet navigation skills; no advanced technical knowledge required.</p>
</li>
<li>
<p><strong>Special considerations:</strong></p>
<ul>
<li>
<p>Interface should be accessible to users with minimal technical experience.</p>
</li>
<li>
<p>Inclusive design for users with mild visual impairments (e.g., high-contrast mode, clear fonts).</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>1.4 Limitations</strong></h2>
<ul>
<li>
<p><strong>Regulatory policies:</strong> Must comply with data privacy regulations (e.g., GDPR, local laws).</p>
</li>
<li>
<p><strong>Hardware limitations:</strong> Limited to devices with internet browsers; no offline functionality in the first release.</p>
</li>
<li>
<p><strong>Interfaces to other applications:</strong> No direct integration with external calendars in the MVP version.</p>
</li>
<li>
<p><strong>Parallel operation:</strong> Not designed for multiple simultaneous logins for the same account.</p>
</li>
<li>
<p><strong>Audit functions:</strong> Basic access logs only in MVP; no detailed audit trail.</p>
</li>
<li>
<p><strong>Control functions:</strong> Users can only manage their own data.</p>
</li>
<li>
<p><strong>Signal handshake protocols:</strong> Not applicable; operates over HTTPS.</p>
</li>
<li>
<p><strong>Quality requirements:</strong> &gt;95% uptime with minimal bugs affecting critical features.</p>
</li>
<li>
<p><strong>Criticality:</strong> Low to moderate; academic planning aid, not safety-critical.</p>
</li>
<li>
<p><strong>Safety and security:</strong> Basic authentication and encryption for protecting user data.</p>
</li>
<li>
<p><strong>Physical/mental considerations:</strong> Easy to navigate and not cognitively overwhelming.</p>
</li>
</ul>
<hr>
<h1>2. <strong>References</strong></h1>
<h3><strong>a) Sample Input/Output Formats</strong></h3>
<p><strong>Input:</strong></p>
<ul>
<li>
<p>Class schedule: Day, start time, end time, subject name.</p>
</li>
<li>
<p>Available study times: Day, start time, end time.</p>
</li>
<li>
<p>Additional preferences: Study focus (e.g., exam preparation, homework, reading).</p>
</li>
</ul>
<p><strong>Output:</strong></p>
<ul>
<li>
<p>Weekly study plan: Table format showing days, time blocks, and planned activities generated by AI.</p>
</li>
</ul>
<hr>
<h3><strong>b) Supporting/Background Information</strong></h3>
<p>The product vision and scope are based on preliminary interviews with university students, which revealed difficulties in efficiently organizing study time.<br>
The solution leverages AI to automatically create optimized plans, reducing cognitive load and improving academic productivity.</p>
<hr>
<h3><strong>c) Problem Description</strong></h3>
<ul>
<li>
<p>Students struggle to balance academic obligations, part-time jobs, and personal life.</p>
</li>
<li>
<p>Manual planning is time-consuming and often inefficient.</p>
</li>
<li>
<p>Current tools (e.g., static calendars) do not dynamically adapt to schedule changes.</p>
</li>
</ul>
<hr>
<h3><strong>d) Special Packaging Instructions</strong></h3>
<ul>
<li>
<p>Deployed as a cloud-hosted web application accessible via HTTPS.</p>
</li>
<li>
<p>No physical media distribution.</p>
</li>
<li>
<p>Deployment follows basic security best practices (SSL/TLS encryption, hashed passwords).</p>
</li>
</ul>
<hr>
<h1>3. <strong>Specific Requirements</strong></h1>
<h2><strong>3.1 Functional Requirements (FR)</strong></h2>

ID | Requirement
-- | --
FR01 | The system shall allow a new user to create an account with email and password.
FR02 | The system shall validate that the email provided is unique before registration is completed.
FR03 | The system shall allow registered users to log in using their credentials.
FR04 | The system shall display an error message if login credentials are invalid.
FR05 | The system shall allow users to input their fixed class schedule (day, start time, end time, subject).
FR06 | The system shall allow users to input their available study times by day and time blocks.
FR07 | The system shall store each user’s schedules in a secure database.
FR08 | The system shall generate a weekly study plan using AI based on available time and priorities.
FR09 | The system shall display the generated plan in a clear tabular format.
FR10 | The system shall allow users to save the generated plan.
FR11 | The system shall allow users to delete saved plans.
FR12 | The system shall allow users to regenerate a study plan if unsatisfied with the current one.
FR13 | The system shall store user preferences for plan generation.
FR14 | The system shall allow users to view their saved plans after logging in.
FR15 | The system shall validate time inputs to prevent overlaps or invalid ranges.
FR16 | The system shall provide a logout option.
FR17 | The system shall provide a responsive interface for mobile and desktop.
FR18 | The system shall ensure user data privacy.
FR19 | The system shall display confirmation messages for successful actions.
FR20 | The system shall restrict access to planning features for non-logged-in users.


<hr>
<h2><strong>3.2 Usability Requirements (UR)</strong></h2>
<ul>
<li>
<p><strong>UR01:</strong> All buttons and input fields shall have clear labels in Spanish.</p>
</li>
<li>
<p><strong>UR02:</strong> All main functions shall be accessible within three clicks from the dashboard.</p>
</li>
<li>
<p><strong>UR03:</strong> The dashboard shall load in less than three seconds on a standard internet connection.</p>
</li>
<li>
<p><strong>UR04:</strong> The system shall provide tooltips or short explanations for new users when filling schedules.</p>
</li>
<li>
<p><strong>UR05:</strong> The system shall maintain consistent color schemes and typography across all pages.</p>
</li>
</ul>
<hr>
<h2><strong>3.3 Logical Database Requirements (LDR)</strong></h2>
<ul>
<li>
<p><strong>LDR01:</strong> User accounts shall have unique IDs, email, hashed password, and profile preferences.</p>
</li>
<li>
<p><strong>LDR02:</strong> Schedules (classes, study times) shall be linked to the correct user ID.</p>
</li>
<li>
<p><strong>LDR03:</strong> Generated study plans shall be stored with timestamps and linked to the correct user ID.</p>
</li>
<li>
<p><strong>LDR04:</strong> The system shall ensure referential integrity between users, schedules, and plans.</p>
</li>
<li>
<p><strong>LDR05:</strong> User data shall be retained for at least one academic semester unless deleted by the user.</p>
</li>
</ul>
<hr>
<h2><strong>3.4 Constraints (CR)</strong></h2>
<ul>
<li>
<p><strong>CR01:</strong> The system shall be developed as a web application.</p>
</li>
<li>
<p><strong>CR02:</strong> The system shall support access via modern browsers (Chrome, Firefox, Edge, Safari).</p>
</li>
<li>
<p><strong>CR03:</strong> The system shall comply with basic security standards including HTTPS and password hashing.</p>
</li>
<li>
<p><strong>CR04:</strong> Spanish shall be the default language in the MVP.</p>
</li>
<li>
<p><strong>CR05:</strong> The system shall be deployable on cloud hosting with free-tier capacity during MVP stage.</p>
</li>
</ul>
<h1>4. <strong>Video</strong></h1>
<a href="https://youtu.be/UjmI2xw9GJE" target="_blank">
  <img src="https://img.youtube.com/vi/UjmI2xw9GJE/0.jpg" alt="Watch the video" />
</a>

<h1>5. <strong>Project Management</strong></h1>
<a href="https://github.com/orgs/Proyecto-Integrador-2025-2/projects/3" target="_blank"><strong>Go to the documentation</strong></a><br>
<a href="https://github.com/Proyecto-Integrador-2025-2/Proyecto-Integrador-1-EstudIAntes/wiki/Meetings" target="_blank"><strong>Go to the Meetings File</strong></a><br>
<a href="https://www.figma.com/design/LFCIQqkZWtwAzzTf7XRiPx/estudIAntes?node-id=0-1&t=FJRsTabFJHPEEkxR-1 " target="_blank"><strong>Go to the Mockups</strong></a>

</body>
</html>