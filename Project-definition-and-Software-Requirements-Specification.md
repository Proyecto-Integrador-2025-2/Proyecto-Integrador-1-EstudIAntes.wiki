1. Introduction

Esta sección presenta una visión general de los requisitos y el alcance del sistema EstudIAntes. Incluye la perspectiva del producto, sus funciones principales, las características de los usuarios y las limitaciones del sistema.

1.1 Product Perspective

EstudIAntes es una aplicación web independiente que genera planes de estudio semanales personalizados para estudiantes universitarios mediante inteligencia artificial.

No forma parte de un sistema empresarial integrado, aunque podrá ampliarse en futuras versiones para conectarse con herramientas externas como Google Calendar o Microsoft Outlook.

Restricciones operativas:

System interfaces: Sin dependencias externas; posible integración futura con APIs de calendarios.

User interfaces: Interfaz web adaptable (desktop y móvil) compatible con navegadores modernos.

Hardware interfaces: No requiere hardware especial; solo un dispositivo con acceso a internet.

Software interfaces: Aplicación web (posiblemente con Django u otro framework) integrada con una API de IA (p. ej., OpenAI).

Communications interfaces: Uso de HTTPS para transferencias seguras.

Memory: Requerimientos mínimos en cliente; almacenamiento en servidor para cuentas y horarios.

Operations: Disponibilidad 24/7 en servidor en la nube; mínimos tiempos de inactividad.

Site adaptation: Configurable para distintas instituciones (bloques de tiempo, periodos académicos, idioma).

1.2 Product Functions

Funciones principales:

Registro y autenticación de usuarios.

Ingreso de horarios de clase y tiempos no disponibles.

Ingreso de bloques de estudio disponibles.

Generación de planes semanales personalizados mediante IA.

Opción para guardar y consultar planes.

Diseño adaptable a móviles y escritorio.

(Futuro) Regeneración o edición manual de planes.

1.3 User Characteristics

Grupo objetivo: Estudiantes de Ingeniería de Sistemas en EAFIT.

Nivel educativo: Pregrado.

Habilidades técnicas: Conocimientos básicos de informática y navegación web.

Consideraciones especiales:

Interfaz accesible para usuarios con poca experiencia técnica.

Inclusión para usuarios con leves discapacidades visuales (modo alto contraste, tipografía clara).

1.4 Limitations

Regulatorio: Cumplimiento de leyes de protección de datos (GDPR, leyes locales).

Hardware: Solo disponible en dispositivos con navegador web; no habrá modo offline en la versión inicial.

Integraciones: Sin conexión directa con calendarios externos en la versión MVP.

Operación paralela: No admite sesiones simultáneas con la misma cuenta.

Auditoría: Solo registros básicos de acceso (sin bitácora detallada).

Control: El usuario solo gestiona sus propios datos.

Protocolo: Operación vía HTTPS.

Calidad: >95% de disponibilidad, sin errores críticos.

Criticidad: Baja a moderada (herramienta de apoyo académico).

Seguridad: Autenticación y cifrado básicos.

Usabilidad: Interfaz sencilla y sin sobrecarga cognitiva.

2. References
a) Sample Input/Output

Input:

Horario de clases: Día, hora inicio, hora fin, nombre de la asignatura.

Bloques disponibles para estudio: Día, hora inicio, hora fin.

Preferencias adicionales: Enfoque de estudio (examen, tareas, lectura).

Output:

Plan semanal: Tabla con días, bloques y actividades asignadas por la IA.

b) Supporting/Background Information

El diseño se basa en entrevistas preliminares con estudiantes universitarios que manifestaron dificultades para organizar su tiempo de estudio. La solución propone reducir la carga cognitiva y mejorar la productividad académica mediante generación automática de planes.

c) Problem Description

Los estudiantes suelen tener problemas para equilibrar estudio, trabajo y vida personal.
Las herramientas actuales (como calendarios estáticos) no se adaptan dinámicamente a cambios en el horario.

d) Special Packaging Instructions

Despliegue como aplicación web en la nube.

Acceso solo por HTTPS.

Contraseñas cifradas.

Sin distribución física ni restricciones de exportación.

3. Specific Requirements
3.1 Functional Requirements (FR)

FR01 – Registro de usuario con email y contraseña.
FR02 – Validación de email único.
FR03 – Inicio de sesión para usuarios registrados.
FR04 – Mensaje de error ante credenciales inválidas.
FR05 – Ingreso de horario fijo de clases.
FR06 – Ingreso de tiempos disponibles para estudio.
FR07 – Almacenamiento seguro de horarios.
FR08 – Generación de plan semanal con IA.
FR09 – Visualización del plan en formato tabular.
FR10 – Guardado del plan generado.
FR11 – Eliminación de planes guardados.
FR12 – Regeneración de plan.
FR13 – Almacenamiento de preferencias de usuario.
FR14 – Consulta de planes guardados.
FR15 – Validación de tiempos para evitar solapamientos.
FR16 – Cierre de sesión.
FR17 – Interfaz adaptable a móviles y escritorio.
FR18 – Privacidad de datos de usuario.
FR19 – Mensajes de confirmación para acciones exitosas.
FR20 – Restricción de acceso a funciones para usuarios no autenticados.

3.2 Usability Requirements (UR)

UR01 – Etiquetas claras en español.
UR02 – Acceso a funciones principales en ≤3 clics.
UR03 – Carga del dashboard <3s en conexión estándar.
UR04 – Tooltips explicativos para nuevos usuarios.
UR05 – Paleta de colores y tipografía consistente.

3.3 Logical Database Requirements (LDR)

LDR01 – Almacenamiento de cuentas con ID único, email, contraseña cifrada y preferencias.
LDR02 – Horarios y bloques vinculados al ID del usuario.
LDR03 – Planes generados con marca de tiempo vinculados al usuario.
LDR04 – Integridad referencial entre usuarios, horarios y planes.
LDR05 – Retención de datos por un semestre académico (salvo eliminación).

3.4 Constraints (CR)

CR01 – Desarrollo como aplicación web.
CR02 – Compatibilidad con navegadores modernos.
CR03 – Cumplimiento de estándares básicos de seguridad.
CR04 – Español como idioma por defecto.
CR05 – Despliegue en hosting en la nube (free-tier en MVP).

 