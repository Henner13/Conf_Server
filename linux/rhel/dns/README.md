# DNS en RHEL

> 🛠️ Esta guía está en construcción.

**Notas previstas (diferencias respecto a Ubuntu):**

- Paquete: `bind` (servicio `named`)
- Configuración: `/etc/named.conf` y ficheros de zona
- `firewalld`: abrir el servicio `dns`
- Contextos de SELinux para los ficheros de zona (`restorecon`)

Estructura prevista: sigue la plantilla [`SERVICE_TEMPLATE.md`](../../../templates/SERVICE_TEMPLATE.md).
