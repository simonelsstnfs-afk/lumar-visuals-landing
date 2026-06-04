# LUMAR Visuals Landing

Landing page en React + Vite para LUMAR Visuals.

Incluye formulario de consulta para recopilar nombre, email, teléfono/WhatsApp, servicio, ubicación, fecha, presupuesto, preferencia de reunión y brief. El endpoint `/api/inquiries` envía el lead por email mediante SMTP cuando las variables de entorno están configuradas en Vercel.

## Local

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Variables de entorno para email

```bash
LUMAR_INQUIRY_EMAIL=hello@lumarvisuals.es
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-smtp-user
SMTP_PASS=your-smtp-password
SMTP_FROM="LUMAR Visuals <hello@lumarvisuals.es>"
```
