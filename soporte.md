---
lang: es
doc: soporte
title: "Soporte de Nexo Remote"
description: "Nexo Remote conecta tu Mac con servidores remotos y los muestra en Finder."
---

# Soporte de Nexo Remote

Nexo Remote conecta tu Mac con servidores remotos y los muestra en Finder.

## Contacto

Escríbenos a **soporte@juanluisacebal.com**. Indica tu versión de macOS, la versión de Nexo Remote, el tipo de conexión (SFTP, WebDAV, S3…) y el mensaje de error, si lo hay. **No envíes nunca contraseñas ni claves.**

## Primeros pasos

1. Abre Nexo Remote y pulsa **+** para crear una conexión.
2. Elige el tipo y escribe el servidor, el usuario y la contraseña (o importa tu clave SSH).
3. Pulsa **Probar conexión**.
4. Guarda la conexión y pulsa **Añadir a Finder**. Aparecerá en la barra lateral de Finder, en **Ubicaciones**. Si Finder muestra el botón **Activar** la primera vez, púlsalo.

## Preguntas frecuentes

### La conexión no aparece en Finder.

Abre **Ajustes del Sistema → General → Ítems de inicio y extensiones** y comprueba que la extensión de Nexo Remote está activada.

### macOS pide permiso para acceder a la red local.

Acéptalo si tu servidor está en tu red (un NAS u otro ordenador). Puedes cambiarlo en **Ajustes del Sistema → Privacidad y seguridad → Red local**.

### Nexo Remote dice que la huella SSH del servidor ha cambiado.

Nexo Remote recuerda la identidad de cada servidor SSH. Si cambia, puede deberse a una reinstalación del servidor o a un ataque. Si estás seguro de que el cambio es legítimo, borra la conexión y créala de nuevo.

### No veo los cambios hechos en el servidor desde otro sitio.

Nexo Remote comprueba los cambios cada 2 minutos. Para verlos al momento, pulsa **Actualizar** en la app.

### ¿Cómo se monta una carpeta SMB, AFP o NFS?

Nexo Remote se la pasa a macOS, que la monta con su soporte nativo. En las carpetas SMB, macOS te pide la contraseña.

### ¿Cómo abro el escritorio remoto?

VNC se abre con **Compartir pantalla** de macOS. RDP necesita un cliente, por ejemplo Windows App de Microsoft. Si un servidor de archivos tiene escritorio remoto configurado, verás **Abrir escritorio remoto** en el menú contextual de Finder.

### ¿Dónde están mis contraseñas?

En el Llavero de macOS. Nexo Remote solo las usa para conectar con tus servidores. Consulta la [Política de privacidad](privacidad.html#es).

## Limitaciones conocidas

- FTP con TLS (FTPS) no está soportado todavía. Usa SFTP si tu servidor lo permite.
- Amazon S3 y Cloudflare R2: máximo 5 GB por archivo.
- AFP solo está disponible hasta macOS 26. Apple lo quitó en macOS 27.
- NFS solo está disponible en macOS 26 o superior.
