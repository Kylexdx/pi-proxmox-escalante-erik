# 03 · Instalación y configuración base de Proxmox

Estado: **pendiente de ejecutar**. Este documento cubre las fases 3 y 4. Cada apartado se rellena con la salida real de mi nodo, nunca con valores de ejemplo.

## Objetivo

Instalar Proxmox VE en una VM de VirtualBox del PC de clase, abrir el panel desde el navegador del anfitrión y dejar una base estable (red, almacenamiento, accesos y reparto de recursos) antes de crear las máquinas.

## Procedimiento

### Fase 3: instalación

1. Versión de VirtualBox del anfitrión `PC777`: 7.2.4 ([captura](../evidencias/inv-virtualbox-version.png)). Sistema: Ubuntu 22.04.5 LTS ([captura](../evidencias/inv-hostname-os-release.png)).
2. Creación de la VM `pve-escalante` (4 vCPU, 6 GiB de RAM, VDI dinámico de 40 GiB): PENDIENTE.
3. Adaptador 1 en Red NAT `NatNetwork` y adaptador 2 en solo-anfitrión: PENDIENTE.
4. Virtualización anidada activada con la VM apagada y comprobada: PENDIENTE.
5. ISO: `proxmox-ve_9.3-1.iso` (versión 9.3-1). SHA-256: PENDIENTE, contrastarlo con el publicado por Proxmox.
6. Instalación dentro del VDI, hostname `pve-escalante.lab.test`, IP, gateway y DNS: PENDIENTE.
7. Panel abierto en `https://192.168.56.10:8006` desde el anfitrión: PENDIENTE.
8. Comprobación de KVM para los invitados: PENDIENTE.

### Fase 4: configuración base

**1. Discos y almacenamiento**

| Dispositivo | Tamaño | Particiones o volúmenes | Uso | VDI al que corresponde |
|---|---|---|---|---|
| PENDIENTE | | | | |

| Almacenamiento | Backend | Ruta o pool real | Disco que lo sostiene | Contenido habilitado | Espacio disponible |
|---|---|---|---|---|---|
| `local` | PENDIENTE | | | | |
| `local-lvm` | PENDIENTE | | | | |
| Destino de copias | PENDIENTE | | | Backup | |

Espacio libre del anfitrión tras crear el VDI: PENDIENTE (antes de empezar eran 60 GiB en `/`).

**2. Red.** Comparación de `ip -br addr` e `ip route` con el [diagrama](02-diagrama-red.md): PENDIENTE.

**3. Cuentas y permisos**

| Cuenta | Dónde se utiliza | Rol o permisos | Ámbito | Para qué la necesito |
|---|---|---|---|---|
| `root@pam` | Panel de Proxmox | Administración completa | Instalación | Preparación y recuperación del nodo |

Si solo uso `root@pam`, lo indico y explico que no es una cuenta limitada. Ejercicio de acceso limitado, si se acuerda en clase: PENDIENTE.

**4. Reparto de recursos observado tras instalar**

| Elemento | CPU/vCPU | RAM | Disco | Motivo del reparto |
|---|---|---|---|---|
| Nodo Proxmox | PENDIENTE | | | |
| `srv-aso` | | | | |
| `cli-linux` | | | | |
| Plantillas, ISO, copias y margen | | | | |

## Intento previo del 10/11/2026 (no completado)

Capturas de la primera VM `proxmox` creada en VirtualBox. Muestran la configuración de entonces, no el estado final del laboratorio.

| Captura | Qué muestra | Observación |
|---|---|---|
| [Nombre e ISO](../evidencias/f3-1110-01-nueva-vm-nombre-iso.png) | Asistente de nueva VM: Linux, Debian de 64 bits, ISO `proxmox-ve_9.2-1-arm64.iso` | El nombre de la ISO indica `arm64` y no sirve para este PC x86_64. Se sustituye por `proxmox-ve_9.3-1.iso` |
| [Hardware](../evidencias/f3-1110-02-nueva-vm-hardware.png) | 8192 MB de RAM, 4 CPU, 80 GB de disco, sin EFI | Más de lo previsto en el inventario (6 GiB, 4 vCPU y 40 GiB) |
| [Disco](../evidencias/f3-1110-03-nueva-vm-disco.png) | VDI de 80 GB en formato VDI con "Reservar completamente" | Reservar todo el tamaño ocupa 80 GB desde el principio, y el anfitrión tenía menos de 80 GiB libres (Dolphin muestra 64,6 GiB) |
| [Ajustes de almacenamiento](../evidencias/f3-1110-04-ajustes-almacenamiento.png) y [segunda captura](../evidencias/f3-1110-06-ajustes-almacenamiento-2.png) | ISO en el controlador IDE y `proxmox.vdi` en el SATA | El controlador SATA aparece con tipo `virtio-scsi`; comprobar que es coherente |
| [Aceleración](../evidencias/f3-1110-05-ajustes-aceleracion.png) | Paravirtualización KVM y solo "Nested Paging" en virtualización por hardware | No aparece la casilla VT-x/AMD-V. `lscpu` de `PC777` indica VT-x, así que no basta para concluir nada: se comprueba arrancando la VM |

Conclusión provisional: estas capturas no acreditan una instalación. Hay que corregir ISO, recursos y red (en las capturas solo se ve el adaptador 1 en NAT; el adaptador 2 no aparece) y repetir el procedimiento de la fase 3.

## Comandos usados

Los resultados se guardan en `evidencias/` y se enlazan desde aquí.

```bash
# Anfitrión
VBoxManage --version
df -h

# Consola del nodo Proxmox
hostnamectl
ip -br addr
ip route
pveversion
df -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt /
pvesm status
```

## Evidencias

- Captura del panel Proxmox: PENDIENTE.
- Captura de red y almacenamiento: PENDIENTE.
- Salida de `hostnamectl`, `ip -br addr`, `pveversion` y `df -h`: PENDIENTE.

Cada evidencia se acompaña de una frase que dice qué se ha comprobado y qué queda pendiente.

## Incidencias

PENDIENTE. Si aparece un error de VirtualBox o de virtualización anidada, se guarda el mensaje completo.

## Conclusión

PENDIENTE. La fase está lista cuando el panel es accesible, el nodo tiene la conectividad prevista, los almacenamientos están disponibles y el reparto de recursos deja margen.

[Volver al índice](../README.md)
