# Bitácora de sesiones

La bitácora es el registro cronológico del trabajo. Añade una entrada al final
de cada sesión y conserva las anteriores. Escribe datos comprobables y enlaza
las evidencias útiles; evita frases generales como "he trabajado en Proxmox".

## Sesión 01 - PENDIENTE: FECHA

- Objetivo: iniciar GitHub y la documentación Markdown.
- Acciones realizadas: crear el repositorio y publicar README, `.gitignore`, ficha inicial y bitácora.
- Decisiones y motivos: PENDIENTE: completar con lo que se decidió en la sesión.
- Pruebas y resultados: PENDIENTE: comprobar enlaces del README y primer commit en GitHub.
- Documentos o evidencias: [Ficha inicial](00-ficha-inicial.md).
- Incidencias y solución o estado pendiente: PENDIENTE.
- Siguiente paso: inventario del equipo.

## Sesión 02 - 13/10/2026

- Objetivo: analizar el hardware y la compatibilidad con Proxmox (fase 1).
- Acciones realizadas:
  - Obtención de especificaciones con `lscpu`, `free -h`, `lsblk`, `ip -br addr`, `lspci -nnk` y `systemd-detect-virt` en un PC común del aula (`PC5115`), que no es el equipo que usaré en el proyecto.
  - Consulta de los requisitos de Proxmox y redacción de la primera versión del inventario.
- Decisiones y motivos: dictamen inicial "apto con condiciones" para ese PC.
- Pruebas y resultados: `systemd-detect-virt` devolvió `none` en ese PC.
- Documentos o evidencias: capturas de ese PC en [evidencias](../evidencias/). Ya no se usan como datos del equipo definitivo.
- Incidencias y solución o estado pendiente: los datos eran de otro PC y mezclaban dos equipos. Se corrige en la sesión 03.
- Siguiente paso: diseñar la red.

## Trabajo del 10/11/2026 (VM de VirtualBox, primer intento)

- Objetivo: empezar la fase 3 creando la VM `proxmox` en VirtualBox.
- Acciones realizadas: creación de la VM y revisión de sus ajustes ([capturas](../evidencias/)). Configuración que aparece en ellas: ISO `proxmox-ve_9.2-1-arm64.iso`, 8192 MB de RAM, 4 CPU, VDI de 80 GB con "Reservar completamente", el adaptador 1 en NAT y paravirtualización KVM.
- Decisiones y motivos: ninguna documentada en ese momento.
- Pruebas y resultados: no hay capturas del arranque del instalador ni del panel de Proxmox.
- Documentos o evidencias: [intento previo en la fase 3](03-instalacion-proxmox.md#intento-previo-del-10112026-no-completado).
- Incidencias y solución o estado pendiente: la configuración no coincide con el [reparto del inventario](01-inventario-hardware.md) (6 GiB, 4 vCPU y 40 GiB) y el nombre de la ISO indica arquitectura `arm64` (ya sustituida por `proxmox-ve_9.3-1.iso`). Pendiente rehacer la VM.
- Siguiente paso: comprobar la ISO y recrear la VM con el reparto del inventario.

## Sesión 03 - 01/12/2026

- Objetivo: corregir las fases 1 y 2 tras la revisión del profesor (nota de seguimiento hasta la fase 4: 2,4/10) y medir el PC definitivo.
- Acciones realizadas:
  - Medición de `PC777` (Ubuntu 22.04.5 LTS) con `hostname`, `os-release`, `lscpu`, `free -h`, `lsblk`, `df -h`, `VBoxManage --version` y `systemd-detect-virt` ([capturas](../evidencias/)).
  - Reescritura del [inventario](01-inventario-hardware.md) con un único equipo y la modalidad virtualizada. Se retiraron los datos de otros PC.
  - Nuevo reparto de recursos para la VM Proxmox: 4 vCPU, 6 GiB de RAM y VDI dinámico de 40 GiB.
  - Rediseño de la [red](02-diagrama-red.md) con `NatNetwork` y solo-anfitrión, según la guía de la asignatura.
  - Preparación del documento de [instalación](03-instalacion-proxmox.md) para las fases 3 y 4.
- Decisiones y motivos:
  - Trabajo con `PC777` y VirtualBox, el montaje habitual del proyecto.
  - Los contenedores LXC serán `srv-aso` y `cli-linux` por su bajo consumo y porque la virtualización anidada no está confirmada.
  - ISO definitiva: `proxmox-ve_9.3-1.iso`. La del 10/11 (`9.2-1-arm64`) se descarta.
  - Sin adaptador puente: el aula tiene un número limitado de IP, así que la red es NAT (`NatNetwork`) más solo-anfitrión. Mi usuario no tiene `sudo` en el anfitrión.
- Pruebas y resultados: `lscpu` indica 8 hilos y VT-x; `free -h` indica 15 GiB de RAM; `df -h` indica 60 GiB libres en `/`. Sobre el nodo todavía no hay pruebas y las cifras del reparto son estimaciones.
- Documentos o evidencias: [inventario](01-inventario-hardware.md), [red](02-diagrama-red.md).
- Incidencias y solución o estado pendiente: no hay instalación de Proxmox publicada; la VM del 10/11 está mal configurada. Pendiente: SHA-256 de la ISO, servidor DHCP de `vboxnet0` y existencia de `NatNetwork`, virtualización anidada.
- Siguiente paso: medir la red del anfitrión y recrear la VM con el reparto del inventario.

[Volver al índice](../README.md)
