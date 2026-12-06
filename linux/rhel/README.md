# 🎩 Servicios en Red Hat Enterprise Linux (RHEL)

Guías de configuración de servicios en **RHEL**. Valen también para **Rocky Linux** y **AlmaLinux**, compatibles con RHEL.

Las guías nuevas siguen la plantilla [`SERVICE_TEMPLATE.md`](../../templates/SERVICE_TEMPLATE.md).

> En RHEL, **SELinux** y **firewalld** vienen activos por defecto. Cada guía incluye cómo configurarlos en lugar de desactivarlos.

| Carpeta | Servicio | Estado |
|:--|:--|:--:|
| [`dhcp/`](dhcp/) | DHCP | ⬜ |
| [`dns/`](dns/) | DNS | ⬜ |
| [`ftp/`](ftp/) | FTP | ⬜ |
| [`mail/`](mail/) | Correo electrónico (SMTP, POP3, IMAP) | ⬜ |
| [`web/`](web/) | HTTP/HTTPS (Apache y Nginx) | ⬜ |
| [`ssh/`](ssh/) | SSH | ⬜ |
| [`firewall-nat/`](firewall-nat/) | Firewall y NAT | ⬜ |
| `file-sharing/` | Samba y NFS | ⬜ |

Leyenda: ✅ completo · 🚧 en curso · ⬜ pendiente
