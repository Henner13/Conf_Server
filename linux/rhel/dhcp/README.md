# DHCP en RHEL

> 🛠️ Esta guía está en construcción.

**Notas previstas (diferencias respecto a Ubuntu):**

- Paquete: `dhcp-server` (servicio `dhcpd`)
- Configuración: `/etc/dhcp/dhcpd.conf`
- Red con NetworkManager (`nmcli`) en lugar de Netplan
- `firewalld`: abrir el servicio `dhcp`

Estructura prevista: sigue la plantilla [`SERVICE_TEMPLATE.md`](../../../templates/SERVICE_TEMPLATE.md).
