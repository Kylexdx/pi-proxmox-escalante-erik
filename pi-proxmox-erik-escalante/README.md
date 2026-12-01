# Proyecto Intermodular: nodo Proxmox individual

Alumno: Erik Escalante Domenech

URL GitHub: https://github.com/Kylexdx/pi-proxmox-escalante-erik/

## Objetivo

Construir en mi equipo de trabajo un laboratorio con un nodo Proxmox VE, un
servidor Linux con un servicio ASO (Samba) y un cliente Linux. El laboratorio
debe poder administrarse, automatizarse con Bash y Ansible, y recuperarse a
partir de una copia de seguridad real. Cada fase se demuestra con pruebas
propias guardadas en `evidencias/`.

## Modalidad

Virtualizada: Proxmox VE se instala dentro de una VM de VirtualBox en el PC de
clase `PC777`, sin borrar el sistema anfitrión. Es el montaje habitual del proyecto y
no necesito un ordenador dedicado. El Proxmox del centro no se utiliza.
La justificación con datos del equipo está en el [inventario](docs/01-inventario-hardware.md).

## Índice de documentación

- [Ficha inicial](docs/00-ficha-inicial.md)
- [Bitácora de sesiones](docs/00-bitacora.md)
- [Inventario](docs/01-inventario-hardware.md)
- [Diagrama de red](docs/02-diagrama-red.md)
- [Instalación y configuración base de Proxmox](docs/03-instalacion-proxmox.md)
- [Plantilla Linux](docs/04-plantilla-linux.md)
- [VMs y LXC](docs/05-vms-lxc.md)
- [Servicio ASO](docs/06-servicio-aso.md)
- [Automatización Bash y Ansible](docs/07-automatizacion.md)
- [Copias y restauración](docs/08-copias-restauracion.md)
- [Rendimiento y seguridad](docs/09-rendimiento-seguridad.md)
- [Memoria técnica](docs/10-memoria-tecnica.md)
- [Evidencias](evidencias/README.md)

## Estado

- [x] GitHub creado y primer commit publicado
- [ ] URL entregada y acceso docente comprobado
- [x] Modalidad indicada
- [x] Inventario (medido en `PC777`; quedan pendientes la red y la virtualización anidada)
- [x] Diagrama de red (propuesta; se valida en la fase 4)
- [ ] Instalación Proxmox
- [ ] Plantilla Linux
- [ ] VMs/LXC
- [ ] Servicio ASO
- [ ] Scripts Bash
- [ ] Ansible
- [ ] Copias y restauración
- [ ] Rendimiento y seguridad
- [ ] Memoria final
