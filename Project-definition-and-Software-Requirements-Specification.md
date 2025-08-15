<html>
<body>
<!--StartFragment--><h1 data-start="180" data-end="203">1. <strong data-start="185" data-end="201">Introduction</strong></h1>
<p data-start="205" data-end="427">This section provides an overview of the <strong data-start="246" data-end="277">requirements specifications</strong> and the <strong data-start="286" data-end="295">scope</strong> of the <strong data-start="303" data-end="318">EstudIAntes</strong> system. It includes the product perspective, main functions, user characteristics, and system limitations.</p>
<hr data-start="429" data-end="432">
<h2 data-start="434" data-end="466"><strong data-start="437" data-end="464">1.1 Product Perspective</strong></h2>
<p data-start="468" data-end="642"><strong data-start="468" data-end="483">EstudIAntes</strong> is an independent, web-based application designed to generate <strong data-start="546" data-end="581">personalized weekly study plans</strong> for university students using <strong data-start="612" data-end="639">artificial intelligence</strong>.</p>
<p data-start="644" data-end="814">It is not part of a larger enterprise system but can be expanded in future versions to connect with external tools such as <strong data-start="767" data-end="786">Google Calendar</strong> or <strong data-start="790" data-end="811">Microsoft Outlook</strong>.</p>
<p data-start="816" data-end="846"><strong data-start="816" data-end="844">Operational Constraints:</strong></p>
<ul data-start="848" data-end="1813">
<li data-start="848" data-end="979">
<p data-start="850" data-end="979"><strong data-start="850" data-end="872">System interfaces:</strong> No dependencies on other enterprise systems; optional future integration with third-party calendar APIs.</p>
</li>
<li data-start="980" data-end="1099">
<p data-start="982" data-end="1099"><strong data-start="982" data-end="1002">User interfaces:</strong> Accessible via a responsive web interface (desktop and mobile) through any modern web browser.</p>
</li>
<li data-start="1100" data-end="1215">
<p data-start="1102" data-end="1215"><strong data-start="1102" data-end="1126">Hardware interfaces:</strong> No special hardware required; standard computer or mobile device with internet access.</p>
</li>
<li data-start="1216" data-end="1392">
<p data-start="1218" data-end="1392"><strong data-start="1218" data-end="1242">Software interfaces:</strong> Web application built with front-end and back-end technologies (potentially Django or similar framework), integrated with an AI API (e.g., OpenAI).</p>
</li>
<li data-start="1393" data-end="1494">
<p data-start="1395" data-end="1494"><strong data-start="1395" data-end="1425">Communications interfaces:</strong> HTTPS protocol for secure data transfer between client and server.</p>
</li>
<li data-start="1495" data-end="1606">
<p data-start="1497" data-end="1606"><strong data-start="1497" data-end="1508">Memory:</strong> Minimal memory requirements on the client side; server storage for user accounts and schedules.</p>
</li>
<li data-start="1607" data-end="1691">
<p data-start="1609" data-end="1691"><strong data-start="1609" data-end="1624">Operations:</strong> Runs 24/7 on a cloud-based server; minimal downtime for updates.</p>
</li>
<li data-start="1692" data-end="1813">
<p data-start="1694" data-end="1813"><strong data-start="1694" data-end="1714">Site adaptation:</strong> Configurable for different institutions (default time blocks, academic terms, language options).</p>
</li>
</ul>
<hr data-start="1815" data-end="1818">
<h2 data-start="1820" data-end="1850"><strong data-start="1823" data-end="1848">1.2 Product Functions</strong></h2>
<p data-start="1852" data-end="1876">Main system functions:</p>
<ol data-start="1878" data-end="2233">
<li data-start="1878" data-end="1920">
<p data-start="1881" data-end="1920">User registration and authentication.</p>
</li>
<li data-start="1921" data-end="1973">
<p data-start="1924" data-end="1973">Input of class schedules and unavailable times.</p>
</li>
<li data-start="1974" data-end="2011">
<p data-start="1977" data-end="2011">Input of available study blocks.</p>
</li>
<li data-start="2012" data-end="2072">
<p data-start="2015" data-end="2072">AI-based generation of personalized weekly study plans.</p>
</li>
<li data-start="2073" data-end="2118">
<p data-start="2076" data-end="2118">Option to save and view generated plans.</p>
</li>
<li data-start="2119" data-end="2165">
<p data-start="2122" data-end="2165">Responsive design for mobile and desktop.</p>
</li>
<li data-start="2166" data-end="2233">
<p data-start="2169" data-end="2233">Optional plan regeneration or manual editing (future version).</p>
</li>
</ol>
<hr data-start="2235" data-end="2238">
<h2 data-start="2240" data-end="2273"><strong data-start="2243" data-end="2271">1.3 User Characteristics</strong></h2>
<ul data-start="2275" data-end="2708">
<li data-start="2275" data-end="2332">
<p data-start="2277" data-end="2332"><strong data-start="2277" data-end="2294">Target group:</strong> EAFIT Systems Engineering students.</p>
</li>
<li data-start="2333" data-end="2374">
<p data-start="2335" data-end="2374"><strong data-start="2335" data-end="2357">Educational level:</strong> Undergraduate.</p>
</li>
<li data-start="2375" data-end="2492">
<p data-start="2377" data-end="2492"><strong data-start="2377" data-end="2401">Technical expertise:</strong> Basic computer and internet navigation skills; no advanced technical knowledge required.</p>
</li>
<li data-start="2493" data-end="2708">
<p data-start="2495" data-end="2524"><strong data-start="2495" data-end="2522">Special considerations:</strong></p>
<ul data-start="2527" data-end="2708">
<li data-start="2527" data-end="2605">
<p data-start="2529" data-end="2605">Interface should be accessible to users with minimal technical experience.</p>
</li>
<li data-start="2608" data-end="2708">
<p data-start="2610" data-end="2708">Inclusive design for users with mild visual impairments (e.g., high-contrast mode, clear fonts).</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2710" data-end="2713">
<h2 data-start="2715" data-end="2739"><strong data-start="2718" data-end="2737">1.4 Limitations</strong></h2>
<ul data-start="2741" data-end="3733">
<li data-start="2741" data-end="2837">
<p data-start="2743" data-end="2837"><strong data-start="2743" data-end="2767">Regulatory policies:</strong> Must comply with data privacy regulations (e.g., GDPR, local laws).</p>
</li>
<li data-start="2838" data-end="2957">
<p data-start="2840" data-end="2957"><strong data-start="2840" data-end="2865">Hardware limitations:</strong> Limited to devices with internet browsers; no offline functionality in the first release.</p>
</li>
<li data-start="2958" data-end="3065">
<p data-start="2960" data-end="3065"><strong data-start="2960" data-end="2997">Interfaces to other applications:</strong> No direct integration with external calendars in the MVP version.</p>
</li>
<li data-start="3066" data-end="3161">
<p data-start="3068" data-end="3161"><strong data-start="3068" data-end="3091">Parallel operation:</strong> Not designed for multiple simultaneous logins for the same account.</p>
</li>
<li data-start="3162" data-end="3242">
<p data-start="3164" data-end="3242"><strong data-start="3164" data-end="3184">Audit functions:</strong> Basic access logs only in MVP; no detailed audit trail.</p>
</li>
<li data-start="3243" data-end="3307">
<p data-start="3245" data-end="3307"><strong data-start="3245" data-end="3267">Control functions:</strong> Users can only manage their own data.</p>
</li>
<li data-start="3308" data-end="3380">
<p data-start="3310" data-end="3380"><strong data-start="3310" data-end="3341">Signal handshake protocols:</strong> Not applicable; operates over HTTPS.</p>
</li>
<li data-start="3381" data-end="3469">
<p data-start="3383" data-end="3469"><strong data-start="3383" data-end="3408">Quality requirements:</strong> &gt;95% uptime with minimal bugs affecting critical features.</p>
</li>
<li data-start="3470" data-end="3551">
<p data-start="3472" data-end="3551"><strong data-start="3472" data-end="3488">Criticality:</strong> Low to moderate; academic planning aid, not safety-critical.</p>
</li>
<li data-start="3552" data-end="3642">
<p data-start="3554" data-end="3642"><strong data-start="3554" data-end="3578">Safety and security:</strong> Basic authentication and encryption for protecting user data.</p>
</li>
<li data-start="3643" data-end="3733">
<p data-start="3645" data-end="3733"><strong data-start="3645" data-end="3680">Physical/mental considerations:</strong> Easy to navigate and not cognitively overwhelming.</p>
</li>
</ul>
<hr data-start="3735" data-end="3738">
<h1 data-start="3740" data-end="3761">2. <strong data-start="3745" data-end="3759">References</strong></h1>
<h3 data-start="3763" data-end="3803"><strong data-start="3767" data-end="3801">a) Sample Input/Output Formats</strong></h3>
<p data-start="3805" data-end="3817"><strong data-start="3805" data-end="3815">Input:</strong></p>
<ul data-start="3818" data-end="4017">
<li data-start="3818" data-end="3878">
<p data-start="3820" data-end="3878">Class schedule: Day, start time, end time, subject name.</p>
</li>
<li data-start="3879" data-end="3932">
<p data-start="3881" data-end="3932">Available study times: Day, start time, end time.</p>
</li>
<li data-start="3933" data-end="4017">
<p data-start="3935" data-end="4017">Additional preferences: Study focus (e.g., exam preparation, homework, reading).</p>
</li>
</ul>
<p data-start="4019" data-end="4032"><strong data-start="4019" data-end="4030">Output:</strong></p>
<ul data-start="4033" data-end="4135">
<li data-start="4033" data-end="4135">
<p data-start="4035" data-end="4135">Weekly study plan: Table format showing days, time blocks, and planned activities generated by AI.</p>
</li>
</ul>
<hr data-start="4137" data-end="4140">
<h3 data-start="4142" data-end="4188"><strong data-start="4146" data-end="4186">b) Supporting/Background Information</strong></h3>
<p data-start="4190" data-end="4478">The product vision and scope are based on preliminary interviews with university students, which revealed difficulties in efficiently organizing study time.<br data-start="4346" data-end="4349">
The solution leverages AI to automatically create optimized plans, reducing cognitive load and improving academic productivity.</p>
<hr data-start="4480" data-end="4483">
<h3 data-start="4485" data-end="4517"><strong data-start="4489" data-end="4515">c) Problem Description</strong></h3>
<ul data-start="4519" data-end="4758">
<li data-start="4519" data-end="4608">
<p data-start="4521" data-end="4608">Students struggle to balance academic obligations, part-time jobs, and personal life.</p>
</li>
<li data-start="4609" data-end="4669">
<p data-start="4611" data-end="4669">Manual planning is time-consuming and often inefficient.</p>
</li>
<li data-start="4670" data-end="4758">
<p data-start="4672" data-end="4758">Current tools (e.g., static calendars) do not dynamically adapt to schedule changes.</p>
</li>
</ul>
<hr data-start="4760" data-end="4763">
<h3 data-start="4765" data-end="4808"><strong data-start="4769" data-end="4806">d) Special Packaging Instructions</strong></h3>
<ul data-start="4810" data-end="5007">
<li data-start="4810" data-end="4878">
<p data-start="4812" data-end="4878">Deployed as a cloud-hosted web application accessible via HTTPS.</p>
</li>
<li data-start="4879" data-end="4914">
<p data-start="4881" data-end="4914">No physical media distribution.</p>
</li>
<li data-start="4915" data-end="5007">
<p data-start="4917" data-end="5007">Deployment follows basic security best practices (SSL/TLS encryption, hashed passwords).</p>
</li>
</ul>
<hr data-start="5009" data-end="5012">
<h1 data-start="5014" data-end="5046">3. <strong data-start="5019" data-end="5044">Specific Requirements</strong></h1>
<h2 data-start="5048" data-end="5089"><strong data-start="5051" data-end="5087">3.1 Functional Requirements (FR)</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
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

</div></div>
<hr data-start="6873" data-end="6876">
<h2 data-start="6878" data-end="6918"><strong data-start="6881" data-end="6916">3.2 Usability Requirements (UR)</strong></h2>
<ul data-start="6920" data-end="7398">
<li data-start="6920" data-end="6998">
<p data-start="6922" data-end="6998"><strong data-start="6922" data-end="6931">UR01:</strong> All buttons and input fields shall have clear labels in Spanish.</p>
</li>
<li data-start="6999" data-end="7091">
<p data-start="7001" data-end="7091"><strong data-start="7001" data-end="7010">UR02:</strong> All main functions shall be accessible within three clicks from the dashboard.</p>
</li>
<li data-start="7092" data-end="7192">
<p data-start="7094" data-end="7192"><strong data-start="7094" data-end="7103">UR03:</strong> The dashboard shall load in less than three seconds on a standard internet connection.</p>
</li>
<li data-start="7193" data-end="7300">
<p data-start="7195" data-end="7300"><strong data-start="7195" data-end="7204">UR04:</strong> The system shall provide tooltips or short explanations for new users when filling schedules.</p>
</li>
<li data-start="7301" data-end="7398">
<p data-start="7303" data-end="7398"><strong data-start="7303" data-end="7312">UR05:</strong> The system shall maintain consistent color schemes and typography across all pages.</p>
</li>
</ul>
<hr data-start="7400" data-end="7403">
<h2 data-start="7405" data-end="7453"><strong data-start="7408" data-end="7451">3.3 Logical Database Requirements (LDR)</strong></h2>
<ul data-start="7455" data-end="7951">
<li data-start="7455" data-end="7555">
<p data-start="7457" data-end="7555"><strong data-start="7457" data-end="7467">LDR01:</strong> User accounts shall have unique IDs, email, hashed password, and profile preferences.</p>
</li>
<li data-start="7556" data-end="7643">
<p data-start="7558" data-end="7643"><strong data-start="7558" data-end="7568">LDR02:</strong> Schedules (classes, study times) shall be linked to the correct user ID.</p>
</li>
<li data-start="7644" data-end="7747">
<p data-start="7646" data-end="7747"><strong data-start="7646" data-end="7656">LDR03:</strong> Generated study plans shall be stored with timestamps and linked to the correct user ID.</p>
</li>
<li data-start="7748" data-end="7845">
<p data-start="7750" data-end="7845"><strong data-start="7750" data-end="7760">LDR04:</strong> The system shall ensure referential integrity between users, schedules, and plans.</p>
</li>
<li data-start="7846" data-end="7951">
<p data-start="7848" data-end="7951"><strong data-start="7848" data-end="7858">LDR05:</strong> User data shall be retained for at least one academic semester unless deleted by the user.</p>
</li>
</ul>
<hr data-start="7953" data-end="7956">
<h2 data-start="7958" data-end="7987"><strong data-start="7961" data-end="7985">3.4 Constraints (CR)</strong></h2>
<ul data-start="7989" data-end="8427">
<li data-start="7989" data-end="8054">
<p data-start="7991" data-end="8054"><strong data-start="7991" data-end="8000">CR01:</strong> The system shall be developed as a web application.</p>
</li>
<li data-start="8055" data-end="8153">
<p data-start="8057" data-end="8153"><strong data-start="8057" data-end="8066">CR02:</strong> The system shall support access via modern browsers (Chrome, Firefox, Edge, Safari).</p>
</li>
<li data-start="8154" data-end="8259">
<p data-start="8156" data-end="8259"><strong data-start="8156" data-end="8165">CR03:</strong> The system shall comply with basic security standards including HTTPS and password hashing.</p>
</li>
<li data-start="8260" data-end="8323">
<p data-start="8262" data-end="8323"><strong data-start="8262" data-end="8271">CR04:</strong> Spanish shall be the default language in the MVP.</p>
</li>
<li data-start="8324" data-end="8427">
<p data-start="8326" data-end="8427"><strong data-start="8326" data-end="8335">CR05:</strong> The system shall be deployable on cloud hosting with free-tier capacity during MVP stage.</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>