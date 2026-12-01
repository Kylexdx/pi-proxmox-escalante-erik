# Ficha inicial

| Campo | Contenido |
|---|---|
| Nombre del alumno | Erik Escalante Domenech |
| URL del repositorio GitHub | https://github.com/Kylexdx/pi-proxmox-escalante-erik/ |
| Acceso docente comprobado | PENDIENTE: comprobar que el profesor puede abrir el repositorio |
| Entorno previsto | Proxmox VE en una VM de VirtualBox, en el PC de clase `PC777` (modalidad virtual) |
| Equipo anfitrión | `PC777`, Ubuntu 22.04.5 LTS: Intel Core i3-12100 (4 núcleos, 8 hilos), 15 GiB de RAM, SSD SATA de 476,9 GiB con 60 GiB libres en `/`. Medido el 01/12/2026 (ver [inventario](01-inventario-hardware.md)) |
| VirtualBox | 7.2.4 ([captura](../evidencias/inv-virtualbox-version.png)) |
| Recursos previstos para la VM Proxmox | 4 vCPU, 6 GiB de RAM, VDI dinámico de 40 GiB, 2 adaptadores de red (estimación; justificación en el inventario) |
| Nombre del nodo | `pve-escalante` |
| Servicio ASO elegido | Samba |
| Red de laboratorio | Salida: Red NAT `NatNetwork` 10.0.2.0/24, gateway 10.0.2.1, DNS 10.0.2.3. Gestión e invitados: solo-anfitrión 192.168.56.0/24 (`vmbr1` 192.168.56.10). Sin VLAN |
| Riesgos iniciales | solo 60 GiB libres en el SSD del anfitrión, que además es único y sin redundancia; virtualización anidada sin comprobar; no puedo tocar la red del aula |

[Volver al índice](../README.md)
