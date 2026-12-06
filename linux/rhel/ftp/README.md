# FTP en RHEL

> 🛠️ Esta guía está en construcción.

**Notas previstas (diferencias respecto a Ubuntu):**

- Paquete: `vsftpd`
- Configuración: `/etc/vsftpd/vsftpd.conf`
- `firewalld`: abrir el servicio `ftp`
- Booleanos de SELinux (`getsebool -a | grep ftp`)

Estructura prevista: sigue la plantilla [`SERVICE_TEMPLATE.md`](../../../templates/SERVICE_TEMPLATE.md).
