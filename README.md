# Análisis Forense de Phishing Bancario (Suplantación de Marca vía Cuenta Comprometida)

Este repositorio documenta el análisis estático, forense de cabeceras e inteligencia de amenazas (OSINT) realizado sobre una muestra real de correo electrónico fraudulento (.eml) que suplantaba la identidad de **Produbanco** para robar credenciales bancarias (*Credential Harvesting*).

> **Aviso de seguridad y privacidad:** Todos los Indicadores de Compromiso (IoCs) han sido desarmados ([.]) para evitar visitas accidentales. Asimismo, el archivo .eml original y los datos personales tanto del destinatario como de la cuenta institucional comprometida fueron sanitizados antes de publicar este informe.

---

## 1. Resumen Ejecutivo

* **Vector de ataque:** Correo electrónico (*Phishing* dirigido con ingeniería social de urgencia).
* **Asunto:** SUSPENDIMOS TUS PRODUCTOS
* **Marca suplantada:** Produbanco (Ecuador).
* **Técnica destacada:** Envío desde una cuenta gubernamental legítima comprometida (a***@educacion.gob.ec) a través de servidores oficiales de Microsoft 365, logrando superar controles de autenticación SPF y DKIM (Pass).
* **Infraestructura de destino:** Sitio estático alojado gratuitamente en surge[.]sh (hxxp://produbanco-credit[.]surge[.]sh), actualmente dado de baja (HTTP 404 - project not found) y marcado como **Phishing / Malicioso** por múltiples motores de seguridad.

---

## 2. Metodología y Herramientas Utilizadas

* **Entorno aislado:** Máquina virtual Kali Linux (VMware).
* **Análisis de integridad y cabeceras:** sha256sum, md5sum, grep.
* **Decodificación MIME y extracción de enlaces:** Python 3 (librería estándar email).
* **Reconocimiento de infraestructura:** dig, curl -I (petición solo de cabeceras HTTP).
* **OSINT y reputación:** VirusTotal y urlscan.io.

---

## 3. Hallazgos Técnicos

### A. Análisis de Cabeceras y Autenticación (Bypass de SPF/DKIM)
Al inspeccionar los encabezados del correo (evidencia/cabeceras_identidad.txt y evidencia/rutas_autenticacion.txt), se identificó una discrepancia clara entre el nombre visible y el remitente real:
* **From visible:** INICIO PRODUBANCO <a***@educacion.gob.ec>
* **Date:** Mon, 13 Oct 2025 19:41:53 -0500
* **Message-ID:** <SSsCdAcRlJvkks1ehzrA8SOWHrjgyNcWSxMUn1YzWtQ@DESKTOP-MOC0AV9> (evidencia envío desde un cliente de escritorio).
* **Autenticación (SPF / DKIM):** Ambos arrojaron Pass desde outbound.protection.outlook.com (52[.]101[.]46[.]129), demostrando que el atacante utilizó credenciales robadas de una cuenta real de Microsoft 365 perteneciente al dominio educacion.gob.ec en lugar de falsificar el dominio del banco.

### B. Estructura MIME e Ingeniería Social
Mediante decodificación en Python (evidencia/estructura_mime.txt), se comprobó que el archivo (129,5 KiB) no contenía ejecutables adjuntos (attachment), sino **9 imágenes embebidas en Base64** (embed0 a embed8) con logotipos oficiales para evadir el bloqueo de imágenes remotas.

En el cuerpo HTML (evidencia/contexto_boton_phishing.txt), el atacante incluyó enlaces legítimos a las redes sociales del banco como camuflaje, concentrando el ataque en el botón **"Habilitar Mi Cuenta"** dirigido a hxxp://produbanco-credit[.]surge[.]sh.

### C. Infraestructura Maliciosa y OSINT
* **Resolución DNS y HTTP (curl -I):** El subdominio apunta a infraestructura de DigitalOcean (159[.]203[.]50[.]177) y actualmente responde HTTP/1.1 404 Not Found (project not found), reflejando el ciclo de vida corto típico de páginas descartables en plataformas gratuitas.
* **VirusTotal:** Detectado como **Phishing** por **7/93** motores (entre ellos Fortinet, BitDefender, Google Safe Browsing y Sophos).
* **urlscan.io:** Confirmó una redirección automática HTTP 307 hacia HTTPS mediante el certificado comodín de Surge y etiqueta activa de sitio malicioso en Google Safe Browsing.

---

## 4. Indicadores de Compromiso (IoCs)

| Tipo | Indicador Desarmado | Contexto |
| :--- | :--- | :--- |
| **SHA256 (Muestra .eml)** | e75a6f73922a8f8d8bb987a0a6cae226a1c358d28ff07a185f7a2640b22611a0 | Huella digital del correo analizado |
| **MD5 (Muestra .eml)** | d9bbcb47b37411b57bcd98221df2297c | Huella digital alternativa |
| **URL Maliciosa** | hxxp://produbanco-credit[.]surge[.]sh/ | Página falsa de robo de credenciales |
| **Dominio / Subdominio** | produbanco-credit[.]surge[.]sh | Alojamiento gratuito abusado |
| **IPs Asociadas (Hosting)** | 159[.]203[.]50[.]177 / 188[.]166[.]132[.]94 | Infraestructura DigitalOcean (AS14061) |
| **IP Saliente SMTP** | 52[.]101[.]46[.]129 | Servidor Microsoft 365 de cuenta comprometida |

---

## 5. Recomendaciones Defensivas (Blue Team / SOC)

1. **Bloqueo preventivo en proxy/correo:** Monitorear y alertar sobre enlaces en correos entrantes que combinen nombres de entidades financieras con plataformas gratuitas de despliegue estático (*.surge[.]sh, *.netlify[.]app, *.pages[.]dev).
2. **Detección de discrepancia de marca (Display Name Spoofing):** Configurar reglas de transporte en el gateway de correo para marcar como sospechosos mensajes externos cuyo nombre visible contenga marcas bancarias (Produbanco) pero provengan de dominios no relacionados.
3. **Respuesta ante cuentas comprometidas:** Notificar al equipo de respuesta a incidentes (CSIRT) del dominio afectado para forzar el restablecimiento de credenciales, revocar sesiones activas y habilitar MFA.

---

## 6. Estructura del Repositorio

    ├── README.md
    ├── capturas/          # Evidencias visuales del análisis en terminal, VirusTotal y urlscan.io
    └── evidencia/         # Salidas sanitizadas de cabeceras, estructura MIME, DNS y URLs extraídas
