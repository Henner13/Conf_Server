# HTTP/HTTPS (Apache y Nginx) en RHEL

> 🛠️ Esta guía está en construcción.

**Notas previstas (diferencias respecto a Ubuntu):**

- Apache: paquete `httpd`; Nginx: paquete `nginx`
- `firewalld`: servicios `http` y `https`
- SELinux: contexto `httpd_sys_content_t` para el contenido web
- Certificados TLS

Estructura prevista: sigue la plantilla [`SERVICE_TEMPLATE.md`](../../../templates/SERVICE_TEMPLATE.md).
