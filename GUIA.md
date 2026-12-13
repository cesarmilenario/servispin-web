# Web nueva de ServiSpin: guía

## Qué hay en esta carpeta

- `src/_data/site.json`: **todo el contenido editable** (textos, servicios, precios, horario, marcas, municipios, contacto y el enlace de la agenda).
- `src/index.njk`: diseño de la página principal.
- `src/css/styles.css`: colores y estilos.
- `src/admin/`: panel de administración. Una vez publicada la web se abre en `servispin.net/admin`.
- `src/aviso-legal.md` y `src/privacidad.md`: páginas legales. **Faltan tus datos fiscales** (nombre o razón social, NIF y domicilio).

## Pasos para ponerla en marcha

### 1. Agenda de citas (Cal.com)
1. Crea una cuenta gratuita en cal.com con tu email y conecta tu Google Calendar.
2. **Disponibilidad:** de lunes a viernes de 10:00 a 20:00 y los sábados de 10:00 a 14:00. Domingo no disponible.
3. Crea un **tipo de evento por servicio**: Reparación de lavadora, Reparación de secadora, Reparación de lavavajillas, Instalación de lavadora, Diagnóstico, Mantenimiento preventivo y Asistencia técnica remota (20 min, 20 €).
   - Duración: 90 minutos. En la asistencia remota, 20 minutos.
   - Ubicación: "Dirección del cliente". En la asistencia remota, videollamada.
   - En **Avanzado**, activa **"Requiere confirmación"**. Así te llegan por email los botones para aceptar o rechazar.
4. **Preguntas de la reserva:** apellido, teléfono, marca del equipo (desplegable), descripción de la avería, dirección exacta y notas.
5. Copia el enlace de tu página de reservas (por ejemplo `https://cal.com/servispin`) y pégalo en el panel, en el campo "Enlace de la agenda de citas". La web lo mostrará integrado. Mientras ese campo esté vacío, la web enseña botones de WhatsApp y teléfono para pedir cita.

### 2. Publicar la web (gratis)
1. Crea una cuenta en github.com y otra en netlify.com, **a tu nombre**.
2. Sube esta carpeta a un repositorio de GitHub y conéctalo con Netlify. El comando de publicación y la carpeta de salida ya están configurados en `netlify.toml`.
3. En `src/admin/config.yml`, cambia `USUARIO/servispin-web` por tu usuario y repositorio de GitHub.
4. Netlify da el certificado SSL automáticamente y lo renueva solo.

### 3. Dominio
Cuando recuperes el acceso a servispin.net, apunta el dominio a Netlify desde el panel de tu registrador.

## Para ver la web en tu ordenador
```bash
npm install
npm start
```
Después abre http://localhost:8080
