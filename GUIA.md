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

### 2. Dónde está publicada la web (gratis)
- **Código y contenido:** GitHub, repositorio `cesarmilenario/servispin-web`. Cada cambio que guardas en el panel `/admin` se guarda aquí.
- **Alojamiento:** Cloudflare Pages, proyecto `servispin-web` (Workers & Pages). Publica solo cada cambio de GitHub (unas 500 publicaciones al mes gratis). Comando `npm run build`, carpeta `_site`.
- **Inicio de sesión del panel:** pasa por Netlify (proyecto `servispin-web`). No lo borres: no publica nada ni gasta créditos, solo sirve para entrar en `/admin`.
- **Certificado SSL:** lo da Cloudflare y lo renueva solo.

### 3. Dominio
- **servispin.net** está comprado en Squarespace (renovación automática). Los DNS los lleva Cloudflare (nameservers `paislee` y `terry.ns.cloudflare.com`).
- Para cambiar registros DNS (por ejemplo, para un correo @servispin.net), hazlo en Cloudflare → servispin.net → DNS, no en Squarespace.

### 4. Correo info@servispin.net (gratis)
- **Recibir:** Cloudflare → Email Routing reenvía todo lo que llega a `info@servispin.net` a tu Gmail.
- **Enviar:** en Gmail → Ajustes → Cuentas e importación → «Enviar mensaje como» está `ServiSpin <info@servispin.net>`, que envía por `smtp.gmail.com` (puerto 587) con una contraseña de aplicación de Google llamada «Correo ServiSpin». Si un día deja de enviar, crea otra en myaccount.google.com/apppasswords y ponla en «editar información».
- **SPF** (registro TXT en Cloudflare): `v=spf1 include:_spf.mx.cloudflare.net include:_spf.google.com ~all`. No borres los registros MX ni el TXT de DKIM que creó Email Routing.

## Para ver la web en tu ordenador
```bash
npm install
npm start
```
Después abre http://localhost:8080
