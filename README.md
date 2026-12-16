# App-seguimiento-tareas-diarias-
Pequeña app de prueba para el curso FullStack Developer de Microsoft
 ## Plan de front-end 
 • Vista principal del día (Dashboard): Pantalla limpia centrada en las tareas de hoy, con un botón de acción rápida flotante para agregar pendientes en segundos sin cambiar de vista.
• Gestión visual de estados: Casillas de verificación con animaciones sutiles, tachado automático al completar y etiquetas de color para diferenciar prioridades (alta, media, baja) o categorías (trabajo, estudio, personal).
• Filtros y navegación rápida: Pestañas superiores para alternar entre "Hoy", "Próximos días" y "Completadas", junto con una barra de búsqueda instantánea.
• Experiencia de usuario (UX) ágil: Soporte para gestos táctiles en móviles (deslizar para completar o eliminar) y atajos de teclado en escritorio, además de modo oscuro y modo claro.
 ## Plan de back-end
 • Modelado de datos: Base de datos relacional (PostgreSQL) o documental con dos tablas principales: Usuarios (id, correo, contraseña encriptada, preferencias) y Tareas (id, usuario_id, título, descripción, fecha_vencimiento, prioridad, estado_completado).
• API RESTful: Endpoints claros para las operaciones CRUD básicas (GET /tasks, POST /tasks, PATCH /tasks/:id, DELETE /tasks/:id) con soporte para filtrar por fecha o estado desde el servidor.
• Autenticación y seguridad: Registro e inicio de sesión mediante JSON Web Tokens (JWT) para asegurar que cada usuario solo pueda leer y modificar sus propias tareas.
• Lógica de servidor y automatización: Tareas programadas (Cron jobs) para gestionar pendientes recurrentes diarios y envío de notificaciones o recordatorios push/correo antes del vencimiento.
