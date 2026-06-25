BITACORA-CLASE48.md

Datos

Nombre: Enilson Contreras prieto

Fecha: 24/06/2026

Clase: 48

Rama GitHub: clase-48-formulario-peticion-node

Comunicaciones
¿Qué tarjeta se trabajó en ClickUp?

Se trabajó la tarjeta HU-03 - Crear formulario de derecho de petición y se avanzó en HU-04 - Conectar Node.js con n8n mediante la creación de la ruta y el servicio en modo mock.

¿Qué criterios de aceptación se cumplieron?
Se creó el formulario de derecho de petición.
Se implementó la validación de campos obligatorios.
Se generó la vista previa local del borrador.
Se añadió la función para copiar el borrador.
Se creó la conexión inicial con el backend.
Se implementó el servicio n8n en modo mock.
Se creó la ruta POST para recibir solicitudes.
¿Qué mensaje debe entender el usuario antes de generar el borrador?

Que el sistema genera únicamente un borrador editable de apoyo pedagógico, el cual debe ser revisado antes de ser presentado ante cualquier entidad oficial.

Jurídico
¿Qué datos mínimos pide el formulario?
Ciudad.
Fecha.
Entidad destinataria.
Nombre del solicitante.
Tipo de documento.
Número de documento.
Correo electrónico.
Tipo de petición.
Asunto.
Hechos o contexto.
Solicitud concreta.
Anexos.
¿Qué datos no se deben usar en clase?

No se deben utilizar:

Cédulas reales.
Correos personales sin autorización.
Datos de menores de edad.
Información médica.
Direcciones de residencia.
Datos sensibles.
Información de víctimas.
Acusaciones contra personas reales.
¿Por qué el documento sigue siendo un borrador?

Porque el sistema únicamente genera una versión preliminar para fines académicos. Antes de radicarlo debe revisarse, corregirse y validarse por el usuario.

Tecnología
¿Qué archivos se crearon o modificaron?
public/peticion.html
public/css/styles.css
public/js/peticion.js
src/routes/peticiones.routes.js
src/services/n8n.service.js
server.js
.env.example
README-clase48.md
BITACORA-CLASE48.md
¿Qué ruta POST se creó?
POST /api/peticiones/generar
¿Qué significa modo mock?

Significa que la integración real con n8n aún no está configurada. El sistema devuelve respuestas simuladas para poder probar el funcionamiento del formulario y del backend.

¿Qué variable se usará para conectar n8n?
N8N_WEBHOOK_PETICION

Y como clave compartida:

N8N_SHARED_SECRET
Evidencia
¿Se generó vista previa local?

Sí. El formulario generó correctamente el borrador editable del derecho de petición.

¿Se copió el borrador?

Sí. Se probó la función de copiar al portapapeles y funcionó correctamente.

¿El backend respondió?

Sí. El backend respondió exitosamente en modo mock.

Respuesta obtenida:

{
  "ok": true,
  "mensaje": "Solicitud recibida correctamente.",
  "modo": "mock",
  "estado": "pendiente_configuracion_n8n",
  "linkDocumento": null
}
Commit realizado
git commit -m "Clase 48 agrega formulario funcional y ruta peticiones"
Estado final de la tarjeta ClickUp

HU-03 - Crear formulario de derecho de petición

Estado:

En desarrollo