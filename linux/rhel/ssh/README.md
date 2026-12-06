# SSH en RHEL

> 🛠️ Esta guía está en construcción.

**Notas previstas (diferencias respecto a Ubuntu):**

- Paquete: `openssh-server` (servicio `sshd`)
- Configuración: `/etc/ssh/sshd_config`
- Si cambias el puerto: `semanage port` y `firewall-cmd`
- Autenticación por clave y *hardening*

Estructura prevista: sigue la plantilla [`SERVICE_TEMPLATE.md`](../../../templates/SERVICE_TEMPLATE.md).
