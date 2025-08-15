<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfecto, chapi 💖<br>
Te lo dejo <strong>totalmente estilizado en Markdown</strong>, con títulos, negritas, listas limpias y formato que se verá bonito y fácil de leer en la wiki de GitHub.</p>
<hr>
<h1>📖 1. <strong>Introduction</strong></h1>
<p>Esta sección presenta una visión general de los <strong>requisitos</strong> y el <strong>alcance</strong> del sistema <strong>EstudIAntes</strong>. Incluye la <strong>perspectiva del producto</strong>, sus <strong>funciones principales</strong>, las <strong>características de los usuarios</strong> y las <strong>limitaciones</strong> del sistema.</p>
<hr>
<h2><strong>1.1 Product Perspective</strong></h2>
<p><strong>EstudIAntes</strong> es una <strong>aplicación web independiente</strong> que genera <strong>planes de estudio semanales personalizados</strong> para estudiantes universitarios mediante <strong>inteligencia artificial</strong>.</p>
<p>No forma parte de un sistema empresarial integrado, aunque podrá ampliarse en futuras versiones para conectarse con herramientas externas como <strong>Google Calendar</strong> o <strong>Microsoft Outlook</strong>.</p>
<p><strong>🔹 Restricciones operativas:</strong></p>
<ul>
<li>
<p><strong>System interfaces:</strong> Sin dependencias externas; posible integración futura con APIs de calendarios.</p>
</li>
<li>
<p><strong>User interfaces:</strong> Interfaz web adaptable (<strong>desktop</strong> y <strong>móvil</strong>) compatible con navegadores modernos.</p>
</li>
<li>
<p><strong>Hardware interfaces:</strong> No requiere hardware especial; solo un dispositivo con acceso a internet.</p>
</li>
<li>
<p><strong>Software interfaces:</strong> Aplicación web (posiblemente con <strong>Django</strong> u otro framework) integrada con una API de IA (p. ej., <strong>OpenAI</strong>).</p>
</li>
<li>
<p><strong>Communications interfaces:</strong> Uso de <strong>HTTPS</strong> para transferencias seguras.</p>
</li>
<li>
<p><strong>Memory:</strong> Requerimientos mínimos en cliente; almacenamiento en servidor para cuentas y horarios.</p>
</li>
<li>
<p><strong>Operations:</strong> Disponibilidad <strong>24/7</strong> en servidor en la nube; mínimos tiempos de inactividad.</p>
</li>
<li>
<p><strong>Site adaptation:</strong> Configurable para distintas instituciones (bloques de tiempo, periodos académicos, idioma).</p>
</li>
</ul>
<hr>
<h2><strong>1.2 Product Functions</strong></h2>
<p><strong>Funciones principales del sistema:</strong></p>
<ol>
<li>
<p>🆕 Registro y autenticación de usuarios.</p>
</li>
<li>
<p>📅 Ingreso de horarios de clase y tiempos no disponibles.</p>
</li>
<li>
<p>⏳ Ingreso de bloques de estudio disponibles.</p>
</li>
<li>
<p>🤖 Generación de planes semanales personalizados mediante IA.</p>
</li>
<li>
<p>💾 Opción para guardar y consultar planes.</p>
</li>
<li>
<p>📱 Diseño adaptable a móviles y escritorio.</p>
</li>
<li>
<p>✏️ <em>(Futuro)</em> Regeneración o edición manual de planes.</p>
</li>
</ol>
<hr>
<h2><strong>1.3 User Characteristics</strong></h2>
<ul>
<li>
<p><strong>🎯 Grupo objetivo:</strong> Estudiantes de Ingeniería de Sistemas en <strong>EAFIT</strong>.</p>
</li>
<li>
<p><strong>🎓 Nivel educativo:</strong> Pregrado.</p>
</li>
<li>
<p><strong>💻 Habilidades técnicas:</strong> Conocimientos básicos de informática y navegación web.</p>
</li>
<li>
<p><strong>♿ Consideraciones especiales:</strong></p>
<ul>
<li>
<p>Interfaz accesible para usuarios con poca experiencia técnica.</p>
</li>
<li>
<p>Inclusión para usuarios con leves discapacidades visuales (modo alto contraste, tipografía clara).</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>1.4 Limitations</strong></h2>
<ul>
<li>
<p><strong>📜 Regulatorio:</strong> Cumplimiento de leyes de protección de datos (<strong>GDPR</strong>, leyes locales).</p>
</li>
<li>
<p><strong>💻 Hardware:</strong> Solo disponible en dispositivos con navegador web; no habrá modo offline en la versión inicial.</p>
</li>
<li>
<p><strong>🔗 Integraciones:</strong> Sin conexión directa con calendarios externos en la versión MVP.</p>
</li>
<li>
<p><strong>👥 Operación paralela:</strong> No admite sesiones simultáneas con la misma cuenta.</p>
</li>
<li>
<p><strong>🗂 Auditoría:</strong> Solo registros básicos de acceso (sin bitácora detallada).</p>
</li>
<li>
<p><strong>🔒 Control:</strong> El usuario solo gestiona sus propios datos.</p>
</li>
<li>
<p><strong>🌐 Protocolo:</strong> Operación vía <strong>HTTPS</strong>.</p>
</li>
<li>
<p><strong>⚙️ Calidad:</strong> &gt;95% de disponibilidad, sin errores críticos.</p>
</li>
<li>
<p><strong>⚠️ Criticidad:</strong> Baja a moderada (herramienta de apoyo académico).</p>
</li>
<li>
<p><strong>🔐 Seguridad:</strong> Autenticación y cifrado básicos.</p>
</li>
<li>
<p><strong>🧠 Usabilidad:</strong> Interfaz sencilla y sin sobrecarga cognitiva.</p>
</li>
</ul>
<hr>
<h1>📚 2. <strong>References</strong></h1>
<h3><strong>a) Sample Input/Output</strong></h3>
<p><strong>📥 Input:</strong></p>
<ul>
<li>
<p>Horario de clases: Día, hora inicio, hora fin, nombre de la asignatura.</p>
</li>
<li>
<p>Bloques disponibles para estudio: Día, hora inicio, hora fin.</p>
</li>
<li>
<p>Preferencias adicionales: Enfoque de estudio (examen, tareas, lectura).</p>
</li>
</ul>
<p><strong>📤 Output:</strong></p>
<ul>
<li>
<p>Plan semanal: Tabla con días, bloques y actividades asignadas por la IA.</p>
</li>
</ul>
<hr>
<h3><strong>b) Supporting/Background Information</strong></h3>
<p>El diseño se basa en entrevistas preliminares con estudiantes universitarios que manifestaron dificultades para organizar su tiempo de estudio.<br>
La solución propone <strong>reducir la carga cognitiva</strong> y <strong>mejorar la productividad académica</strong> mediante generación automática de planes.</p>
<hr>
<h3><strong>c) Problem Description</strong></h3>
<ul>
<li>
<p>Dificultad para equilibrar estudio, trabajo y vida personal.</p>
</li>
<li>
<p>Las herramientas actuales (<strong>calendarios estáticos</strong>) no se adaptan a cambios en el horario.</p>
</li>
</ul>
<hr>
<h3><strong>d) Special Packaging Instructions</strong></h3>
<ul>
<li>
<p>Despliegue como aplicación web en la nube.</p>
</li>
<li>
<p>Acceso <strong>únicamente por HTTPS</strong>.</p>
</li>
<li>
<p>Contraseñas cifradas.</p>
</li>
<li>
<p>Sin distribución física ni restricciones de exportación.</p>
</li>
</ul>
<hr>
<h1>⚙️ 3. <strong>Specific Requirements</strong></h1>
<h2><strong>3.1 Functional Requirements (FR)</strong></h2>

ID | Requisito
-- | --
FR01 | Registro de usuario con email y contraseña.
FR02 | Validación de email único.
FR03 | Inicio de sesión para usuarios registrados.
FR04 | Mensaje de error ante credenciales inválidas.
FR05 | Ingreso de horario fijo de clases.
FR06 | Ingreso de tiempos disponibles para estudio.
FR07 | Almacenamiento seguro de horarios.
FR08 | Generación de plan semanal con IA.
FR09 | Visualización del plan en formato tabular.
FR10 | Guardado del plan generado.
FR11 | Eliminación de planes guardados.
FR12 | Regeneración de plan.
FR13 | Almacenamiento de preferencias de usuario.
FR14 | Consulta de planes guardados.
FR15 | Validación de tiempos para evitar solapamientos.
FR16 | Cierre de sesión.
FR17 | Interfaz adaptable a móviles y escritorio.
FR18 | Privacidad de datos de usuario.
FR19 | Mensajes de confirmación para acciones exitosas.
FR20 | Restricción de acceso a funciones para usuarios no autenticados.


<hr>
<h2><strong>3.2 Usability Requirements (UR)</strong></h2>
<ul>
<li>
<p><strong>UR01:</strong> Etiquetas claras en español.</p>
</li>
<li>
<p><strong>UR02:</strong> Acceso a funciones principales en ≤3 clics.</p>
</li>
<li>
<p><strong>UR03:</strong> Carga del dashboard &lt;3s en conexión estándar.</p>
</li>
<li>
<p><strong>UR04:</strong> Tooltips explicativos para nuevos usuarios.</p>
</li>
<li>
<p><strong>UR05:</strong> Paleta de colores y tipografía consistente.</p>
</li>
</ul>
<hr>
<h2><strong>3.3 Logical Database Requirements (LDR)</strong></h2>
<ul>
<li>
<p><strong>LDR01:</strong> Cuentas con ID único, email, contraseña cifrada y preferencias.</p>
</li>
<li>
<p><strong>LDR02:</strong> Horarios y bloques vinculados al ID del usuario.</p>
</li>
<li>
<p><strong>LDR03:</strong> Planes generados con marca de tiempo vinculados al usuario.</p>
</li>
<li>
<p><strong>LDR04:</strong> Integridad referencial entre usuarios, horarios y planes.</p>
</li>
<li>
<p><strong>LDR05:</strong> Retención de datos por un semestre académico (salvo eliminación).</p>
</li>
</ul>
<hr>
<h2><strong>3.4 Constraints (CR)</strong></h2>
<ul>
<li>
<p><strong>CR01:</strong> Aplicación web.</p>
</li>
<li>
<p><strong>CR02:</strong> Compatible con navegadores modernos (<strong>Chrome</strong>, <strong>Firefox</strong>, <strong>Edge</strong>, <strong>Safari</strong>).</p>
</li>
<li>
<p><strong>CR03:</strong> Cumplimiento de estándares básicos de seguridad (<strong>HTTPS</strong>, cifrado).</p>
</li>
<li>
<p><strong>CR04:</strong> Español como idioma por defecto.</p>
</li>
<li>
<p><strong>CR05:</strong> Despliegue en hosting en la nube (free-tier en MVP).</p>


 