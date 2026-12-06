# Correo electrónico (SMTP, POP3, IMAP) en RHEL

> 🛠️ Esta guía está en construcción.

**Notas previstas (diferencias respecto a Ubuntu):**

- Paquetes: `postfix` y `dovecot`
- `firewalld`: servicios `smtp`, `imap` y `pop3`
- SELinux: comprobar denegaciones con `ausearch -m avc`

Estructura prevista: sigue la plantilla [`SERVICE_TEMPLATE.md`](../../../templates/SERVICE_TEMPLATE.md).
