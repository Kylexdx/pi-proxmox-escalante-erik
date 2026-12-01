# Memoria tecnica: nodo Proxmox individual

La memoria presenta el resultado tecnico por temas. Debe explicar como esta
construido el laboratorio, por que se tomaron las decisiones y con que pruebas
se demostro su funcionamiento. Usa la bitacora como fuente, pero no copies el
diario completo: resume la configuracion final, los resultados y las
limitaciones que sigan abiertas.

## Resumen

Se construye un laboratorio Proxmox VE dentro de una VM de VirtualBox en el PC de clase, con dos contenedores LXC (`srv-aso` con Samba y `cli-linux`) para el alumno que lo administra. El resultado esperado es un laboratorio que se puede administrar, automatizar con Bash y Ansible, y restaurar desde una copia comprobada. Este resumen se revisará al cerrar el proyecto.

## Necesidad y objetivos

Necesidad que atiende el laboratorio: practicar la administración de un servicio ASO sobre un hipervisor con los recursos limitados de un PC de clase, y demostrar que se puede recuperar.

- Objetivo comprobable 1: el panel de Proxmox es accesible desde el anfitrión y el nodo tiene salida a Internet.
- Objetivo comprobable 2: `cli-linux` accede a un recurso de `srv-aso` (acceso permitido y otro denegado).
- Objetivo comprobable 3: una copia real del servicio se restaura y se recupera un dato de prueba.

## Alcance y criterios de aceptacion

Incluye: inventario, diseño de red, instalación de Proxmox en VirtualBox, plantilla Linux, dos contenedores, servicio Samba, dos scripts Bash, un playbook Ansible, copia y restauración, rendimiento y seguridad. Queda fuera: el Proxmox del centro, un clúster y la instalación en un equipo dedicado. Cada resultado se acepta con una prueba guardada en `evidencias/` y explicada en su documento.

## Modalidad e inventario

[Inventario](01-inventario-hardware.md)

## Diseno de red

[Diagrama y direccionamiento](02-diagrama-red.md)

## Instalacion y configuracion de Proxmox

[Procedimiento](03-instalacion-proxmox.md)

## Plantilla Linux y despliegue

[Plantilla](04-plantilla-linux.md) y [VMs/LXC](05-vms-lxc.md)

## Servicio ASO

[Instalacion y pruebas](06-servicio-aso.md)

## Automatizacion con Bash y Ansible

[Automatizacion](07-automatizacion.md)

## Copias y restauracion

[Procedimiento y validacion](08-copias-restauracion.md)

## Rendimiento y seguridad

[Resultados](09-rendimiento-seguridad.md)

## Incidencias y decisiones

[Bitacora](00-bitacora.md)

## Presupuesto y sostenibilidad

## Conclusiones

## Fuentes y anexos

[Evidencias](../evidencias/README.md) y [volver al indice](../README.md)
