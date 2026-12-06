# 🖥️ Conf_Server

Guía práctica y en español para **configurar y administrar los servicios esenciales** de un servidor en **Ubuntu Server**, **RHEL** y **Windows Server**. Pensada para estudiantes, técnicos y aficionados que quieren practicar en un laboratorio real.

![License](https://img.shields.io/badge/license-MIT-00f0ff?style=flat-square&labelColor=0d0221)
![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-0d0221?style=flat-square&logo=ubuntu&logoColor=00f0ff)
![RHEL](https://img.shields.io/badge/RHEL-0d0221?style=flat-square&logo=redhat&logoColor=00f0ff)
![Windows Server](https://img.shields.io/badge/Windows_Server-0d0221?style=flat-square&logo=windows&logoColor=ff2a6d)
![Docs](https://img.shields.io/badge/docs-ES-ff2a6d?style=flat-square&labelColor=0d0221)

---

## 📑 Índice

- [Objetivo](#-objetivo)
- [Servicios cubiertos](#-servicios-cubiertos)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Cómo usar esta guía](#-cómo-usar-esta-guía)
- [Requisitos](#-requisitos)
- [Laboratorio recomendado](#-laboratorio-recomendado)
- [Hoja de ruta](#-hoja-de-ruta)
- [Contribuciones](#-contribuciones)
- [Licencia](#-licencia)
- [Contacto](#-contacto)

## 🎯 Objetivo

Adquirir práctica real con los servicios de red más habituales, entendiendo **qué hace cada uno, cómo se configura, cómo se comprueba que funciona y cómo se protege**, tanto en Linux como en Windows. Cada guía es reproducible en máquinas virtuales.

## 🧩 Servicios cubiertos

Leyenda: ✅ completo · 🚧 en curso · ⬜ pendiente

> Esta tabla es el panel de estado del proyecto. Actualízala cada vez que termines una guía.

| Servicio | Ubuntu Server | RHEL | Windows Server |
|:--|:--:|:--:|:--:|
| DHCP | [✅](linux/ubuntu/dhcp/) | [⬜](linux/rhel/dhcp/) | [⬜](windows/dhcp/) |
| DNS | [✅](linux/ubuntu/dns/) | [⬜](linux/rhel/dns/) | [⬜](windows/dns/) |
| FTP | [🚧](linux/ubuntu/ftp/) | [⬜](linux/rhel/ftp/) | [⬜](windows/ftp/) |
| Correo (SMTP, POP3, IMAP) | [🚧](linux/ubuntu/mail/) | [⬜](linux/rhel/mail/) | [⬜](windows/mail/) |
| Web (Apache, Nginx / IIS) | [⬜](linux/ubuntu/web/) | [⬜](linux/rhel/web/) | [⬜](windows/web-iis/) |
| SSH | [⬜](linux/ubuntu/ssh/) | [⬜](linux/rhel/ssh/) | [⬜](windows/ssh/) |
| Firewall y NAT | [⬜](linux/ubuntu/firewall-nat/) | [⬜](linux/rhel/firewall-nat/) | [⬜](windows/firewall-nat/) |
| Recursos compartidos (Samba, NFS / SMB) | ⬜ | ⬜ | ⬜ |

Más detalle en los índices de [`linux/`](linux/) ([Ubuntu](linux/ubuntu/), [RHEL](linux/rhel/)) y [`windows/`](windows/).

## 🗂️ Estructura del repositorio

```text
Conf_Server/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── docs/
│   └── lab-setup.md          # Cómo montar el laboratorio
├── templates/
│   └── SERVICE_TEMPLATE.md   # Plantilla para cada guía de servicio
├── linux/
│   ├── README.md
│   ├── ubuntu/
│   │   └── dhcp/  dns/  ftp/  mail/  web/  ssh/  firewall-nat/
│   └── rhel/
│       └── dhcp/  dns/  ftp/  mail/  web/  ssh/  firewall-nat/
└── windows/
    ├── README.md
    └── dhcp/  dns/  ftp/  mail/  web-iis/  ssh/  firewall-nat/
```

Cada carpeta de servicio contiene su propio `README.md` con el paso a paso, y puede incluir:

- `capturas/` con imágenes del proceso (ya usado en DHCP, DNS, FTP y correo).
- `config/` con ficheros de configuración de ejemplo.
- `scripts/` con la automatización del proceso (cuando exista).

## 🧭 Cómo usar esta guía

1. Monta el laboratorio siguiendo [`docs/lab-setup.md`](docs/lab-setup.md).
2. Elige el sistema (`linux/ubuntu/`, `linux/rhel/` o `windows/`) y el servicio que quieres practicar.
3. Sigue la guía paso a paso y realiza las **comprobaciones** del final.
4. Prueba también el apartado de **seguridad** y de **resolución de problemas**.

## ✅ Requisitos

- Conocimientos básicos de redes (direccionamiento IP, máscaras, puertas de enlace).
- Soltura con la línea de comandos: Bash, CMD y PowerShell.
- Un entorno de pruebas: **VirtualBox** o **VMware**.

## 🧪 Laboratorio recomendado

Resumen (detalle en [`docs/lab-setup.md`](docs/lab-setup.md)):

- 1 VM **Ubuntu Server** y 1 VM **Windows Server**.
- 1 VM cliente (Linux o Windows) para probar los servicios.
- Red interna aislada con direccionamiento fijo y, opcionalmente, un adaptador NAT para acceso a Internet.

## 🛣️ Hoja de ruta

- [x] Guías base de servicios en Linux y Windows
- [x] Estructura por servicio con plantilla común
- [ ] Guías equivalentes para RHEL (con SELinux y firewalld)
- [ ] Sección de seguridad y *hardening* en cada servicio
- [ ] Scripts de instalación en Bash y PowerShell
- [ ] Comprobaciones y resolución de problemas por servicio
- [ ] Playbooks de Ansible para la parte de Linux
- [ ] Revisión automática de scripts y documentación (CI)
- [ ] Recursos adicionales: documentación oficial, vídeos y libros recomendados

## 🤝 Contribuciones

Las contribuciones son bienvenidas: errores, mejoras o servicios nuevos. Lee [`CONTRIBUTING.md`](CONTRIBUTING.md) y abre un *issue* o un *pull request*.

## 📄 Licencia

Distribuido bajo licencia **MIT**. Consulta el fichero [`LICENSE`](LICENSE).

## 📬 Contacto

Dudas o sugerencias: abre un [issue](../../issues) o escríbeme por [LinkedIn](https://www.linkedin.com/in/henner-martin-jaschke).
