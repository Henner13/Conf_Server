# Montar el laboratorio

Esta guía describe un laboratorio mínimo para practicar todo el contenido de `Conf_Server`.

## Máquinas virtuales

| VM | Sistema | Función | Recursos mínimos |
|:--|:--|:--|:--|
| `srv-linux` | Ubuntu Server (LTS) | Servidor de servicios en Linux | 1-2 vCPU, 2 GB RAM, 20 GB |
| `srv-rhel` | RHEL (o Rocky/AlmaLinux) | Servidor de servicios en RHEL | 2 vCPU, 2-4 GB RAM, 20 GB |
| `srv-windows` | Windows Server (versión de evaluación) | Servidor de servicios en Windows | 2 vCPU, 4 GB RAM, 40 GB |
| `cliente` | Ubuntu Desktop o Windows 10/11 | Equipo para probar los servicios | 1-2 vCPU, 2-4 GB RAM |

## Red

- **Red interna** (`intnet` en VirtualBox): todas las VM conectadas entre sí y aisladas del exterior.
- **Adaptador NAT** opcional en cada VM, para descargar paquetes y actualizaciones.

Direccionamiento de ejemplo para la red interna:

| Equipo | IP | Máscara |
|:--|:--|:--|
| `srv-linux` | 192.168.10.10 | 255.255.255.0 |
| `srv-rhel` | 192.168.10.30 | 255.255.255.0 |
| `srv-windows` | 192.168.10.20 | 255.255.255.0 |
| `cliente` | por DHCP, rango 192.168.10.100-200 | 255.255.255.0 |

> Cambia estos valores si coinciden con tu red real, y mantenlos iguales en todas las guías para que sean coherentes.

## Nota sobre RHEL

Para practicar con RHEL puedes usar la suscripción gratuita para desarrollo de Red Hat (consulta las condiciones actuales en su web). Si prefieres no registrarte, **Rocky Linux** o **AlmaLinux** son compatibles con RHEL y las guías valen igual.

## Antes de empezar

- Haz una **instantánea** (*snapshot*) de cada VM tras la instalación limpia, para poder volver atrás.
- Actualiza los sistemas.
- Anota usuarios y contraseñas del laboratorio **solo en local**; nunca los subas al repositorio.
