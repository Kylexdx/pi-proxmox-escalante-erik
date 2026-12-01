# Inventario investigado y viabilidad

## Contexto de la observación

- Fecha y sistema utilizado: 01/12/2026, terminal del anfitrión `PC777` con Ubuntu 22.04.5 LTS ([captura](../evidencias/inv-hostname-os-release.png)).
- Modalidad: **virtualizada**. Equipo anfitrión: `PC777`, el PC de clase que usaré durante todo el proyecto. Proxmox VE se instalará en una VM de VirtualBox, no sobre el disco físico.
- Equipo de trabajo único: este documento solo estudia `PC777`. Las capturas del 13/10/2026 de otro PC común del aula no se utilizan como datos de mi equipo.
- Versión de VirtualBox: 7.2.4 ([captura](../evidencias/inv-virtualbox-version.png)).
- Versión de Proxmox prevista: 9.3-1, con la ISO `proxmox-ve_9.3-1.iso`. Sustituye a la `proxmox-ve_9.2-1-arm64.iso` del intento del 10/11, que no sirve para este PC x86_64. PENDIENTE: contrastar el SHA-256 de la ISO con el publicado por Proxmox.
- Qué se observó: el sistema anfitrión real. `systemd-detect-virt` devuelve `none` ([captura](../evidencias/inv-systemd-detect-virt.png)). La VM Proxmox todavía no existe.

## Inventario inicial del anfitrión

| Componente o requisito | Dato del equipo y evidencia | Requisito consultado y fuente | Cumple, no cumple o pendiente |
|---|---|---|---|
| CPU, arquitectura y núcleos/hilos | Intel Core i3-12100 de 12.ª generación, x86_64, 4 núcleos con 2 hilos cada uno (8 CPU), máximo de 4,3 GHz. [`lscpu`](../evidencias/inv-lscpu-1.png) | CPU de 64 bits Intel 64 o AMD64 con virtualización ([requisitos de Proxmox](https://pve.proxmox.com/wiki/System_Requirements)) | Cumple |
| Soporte de virtualización y configuración | `lscpu` indica `Virtualización: VT-x` y el indicador `vmx`; no aparece ninguna línea `VMX disabled` ([1](../evidencias/inv-lscpu-1.png), [2](../evidencias/inv-lscpu-2.png)) | VirtualBox usa VT-x del anfitrión para invitados de 64 bits; la virtualización anidada se activa por VM ([manual VirtualBox 7.2](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/AdvancedTopics.html)) | Cumple a falta de confirmar al arrancar la VM. La virtualización anidada está pendiente |
| RAM | 15 GiB totales, 2,5 GiB usados y 12 GiB disponibles con el sistema en marcha; 511 MiB de swap. [`free -h`](../evidencias/inv-free-h.png) | Mínimo de 2 GB para el sistema y servicios de Proxmox, más la memoria de los invitados (Proxmox, requisitos) | Cumple |
| Almacenamiento | SSD SATA SPCC de 476,9 GiB, `ROTA=0`, con particiones separadas. `/` está en `/dev/sda7`: 198 GiB, 129 GiB usados, **60 GiB libres (69 % de uso)**. [`lsblk`](../evidencias/inv-lsblk.png) y [`df -h`](../evidencias/inv-df-h.png) | Proxmox recomienda SSD para el almacenamiento de invitados (Proxmox, requisitos) | Cumple con condiciones: el límite real es el espacio libre, 60 GiB |
| Red | `ip -br addr`: interfaz del aula UP con `10.112.7.77/26` y `vboxnet0` DOWN con `192.168.56.1/24`. PENDIENTE: añadir la captura de `ip -br addr` | Una interfaz de red para gestión (Proxmox, requisitos). VirtualBox 7.2, [redes](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html) | Cumple. Ninguna red del anfitrión choca con `10.0.2.0/24` ni con `192.168.56.0/24`. No puedo modificar la red del aula |
| Plataforma, firmware y arranque | `systemd-detect-virt` = `none`: el anfitrión es físico. El sistema monta `/boot/efi` y `efivarfs`, así que arranca en modo UEFI ([`df -h`](../evidencias/inv-df-h.png)). Secure Boot: no comprobado | VirtualBox sobre anfitrión físico con VT-x disponible | Cumple. Estado de Secure Boot pendiente |

## 1. ¿Puedo instalar Proxmox en este equipo?

- **¿Puedo instalar y arrancar Proxmox?** Sí. La CPU es x86_64 con VT-x, hay 15 GiB de RAM y la VM de unos 6 GiB supera con holgura el mínimo de 2 GB de Proxmox. La comprobación definitiva es arrancar la VM; si VirtualBox no arranca un invitado de 64 bits, se consulta al profesor antes de tocar la BIOS.
- **¿Puedo ejecutar el proyecto completo, con servidor ASO y cliente?** Sí, con condiciones. Hay recursos para `srv-aso` y `cli-linux` como contenedores LXC. Que Proxmox pueda además ofrecer KVM a VMs completas depende de la virtualización anidada, que aún no está comprobada. Si no funciona, se valida LXC con el profesor.
- **Comprobaciones pendientes:** SHA-256 de la ISO; arranque de la VM; activar la virtualización anidada con la VM apagada y comprobarla (`grep -c vmx /proc/cpuinfo` dentro de la VM Proxmox); red del anfitrión; Secure Boot.

## 2. ¿Qué limitaciones tendré con este hardware?

### Reparto de recursos

Datos medidos: 15 GiB de RAM, 8 hilos de CPU y 60 GiB libres en `/`. El reparto es una **estimación** que se ajustará al instalar.

**VM Proxmox en VirtualBox**:

| Elemento | CPU/vCPU | RAM prevista | Disco previsto (dentro del VDI) | Justificación |
|---|---|---|---|---|
| Proxmox y sus servicios | Las 4 vCPU de la VM | 2,0 GiB | 10 GiB | 2 GB es el mínimo oficial; el disco cubre sistema, swap y registros (estimación) |
| `srv-aso` (LXC con Samba) | Comparte las vCPU, límite de 2 | 2,0 GiB | 6 GiB | Servidor sin entorno gráfico; es la carga principal |
| `cli-linux` (LXC) | Comparte las vCPU, límite de 1 | 1,0 GiB | 4 GiB | Cliente ligero para lanzar pruebas |
| Plantilla, ISOs y copias locales | No aplica | No aplica | 12 GiB | Plantilla ≈ 4 GiB y copias ≈ 8 GiB (estimación) |
| Margen de operación | Sin vCPU extra | 1,0 GiB | 8 GiB | Picos de memoria y crecimiento de los discos thin |
| **Total VM Proxmox** | **4 vCPU** | **6,0 GiB** | **40 GiB (VDI dinámico máximo)** | |

**Cálculos y unidades**

- RAM de la VM: 2,0 + 2,0 + 1,0 + 1,0 = 6,0 GiB. Para el anfitrión quedan 15 − 6 = **9 GiB** (60 %). Medido con el sistema en marcha, ya había 12 GiB disponibles, así que tras arrancar la VM quedarían unos 6 GiB disponibles.
- Disco de la VM: 10 + 6 + 4 + 12 + 8 = 40 GiB. Con 60 GiB libres en `/`, quedan **20 GiB** (33 %) si el VDI llegase a su máximo. La ISO ya está descargada, así que su espacio ya está descontado. Un VDI dinámico solo ocupa lo que usa.
- CPU: la VM recibe 4 de los 8 hilos y el anfitrión conserva los otros 4. Dos hilos de un mismo núcleo no rinden como dos núcleos completos, y las vCPU no son núcleos exclusivos. Los LXC no tienen vCPU propias: se reparten las de la VM.
- Cargas simultáneas: el anfitrión, el nodo, `srv-aso` y `cli-linux` caben a la vez en RAM, CPU y disco. Sin ajustar el reparto no cabría una tercera máquina grande.

### Limitaciones y medidas

| Limitación o dato pendiente | Evidencia o estimación | Consecuencia para el proyecto | Medida y límite que permanece |
|---|---|---|---|
| Espacio libre de 60 GiB en `/` | Medido: [`df -h`](../evidencias/inv-df-h.png) | Un VDI dinámico que crece puede llenar el anfitrión y dejarlo sin espacio | VDI con máximo de 40 GiB y vigilar `df -h`. No hay más espacio en esa partición |
| SSD único y sin redundancia | Medido: [`lsblk`](../evidencias/inv-lsblk.png) | Un fallo del disco pierde laboratorio y copias a la vez si están en el mismo disco | Documentar el riesgo y copiar a otro destino autorizado si existe |
| RAM de 15 GiB compartida entre anfitrión y VM | Medido: [`free -h`](../evidencias/inv-free-h.png) | La VM no puede acaparar la memoria del anfitrión | VM de 6 GiB (ampliable a 8 si hace falta). Evitar ZFS, que consume RAM de caché |
| CPU de 4 núcleos y 8 hilos | Medido: [`lscpu`](../evidencias/inv-lscpu-1.png) | Una copia y una prueba del cliente a la vez compiten por las vCPU | No lanzar tareas pesadas a la vez |
| Virtualización anidada sin confirmar | Pendiente | Puede que la VM Proxmox no ofrezca KVM a los invitados | Usar LXC y validarlo con el profesor |
| Direcciones IP del aula limitadas | Según mi observación en clase, el aula tiene un número limitado de IP | No puedo usar adaptador puente: cada máquina del laboratorio consumiría una IP del aula | NAT y solo-anfitrión. El laboratorio solo es accesible desde el propio PC |
| Acceso de `root` en el anfitrión | Comprobado por mí: mi usuario no tiene `sudo` | No puedo instalar paquetes ni cambiar la configuración del sistema | Trabajar con VirtualBox como usuario y pedir ayuda si hace falta |

## 3. ¿Qué componentes son más críticos en mi servidor y por qué?

| Prioridad y componente | Función en mi servidor | Efecto si es insuficiente | Efecto si falla | Evidencia y justificación de la prioridad |
|---|---|---|---|---|
| 1. Almacenamiento | Guarda el VDI, los contenedores y las copias locales | Es el límite de capacidad: con 60 GiB libres no caben VDI mayores y el anfitrión podría quedarse sin espacio | Mayor impacto en integridad y disponibilidad: se pierden VDI, datos y copias si están en el mismo SSD | SSD de 476,9 GiB, 60 GiB libres en `/` ([`df -h`](../evidencias/inv-df-h.png), [`lsblk`](../evidencias/inv-lsblk.png)) |
| 2. RAM | Memoria del anfitrión, de la VM Proxmox y de los contenedores | Si la VM pasa de unos 8 GiB, el anfitrión empieza a usar swap y se ralentiza | El kernel puede matar procesos (OOM) o apagar la VM de forma imprevista | 15 GiB totales y 12 GiB disponibles ([`free -h`](../evidencias/inv-free-h.png)) |
| 3. CPU | Ejecuta la virtualización y las cargas | Con 4 vCPU compartidas, una copia y las pruebas a la vez se ralentizan | Sin VT-x no arrancaría la VM de 64 bits | i3-12100 con VT-x ([`lscpu`](../evidencias/inv-lscpu-1.png)) |

**Diferencia entre ambos criterios.** Lo que más limita lo que puedo montar es el espacio libre de disco. La RAM y la CPU alcanzan con holgura para el reparto elegido. Lo que más daño causaría si fallara también es el disco, pero por otra razón: concentra el VDI, los datos y las copias, mientras que un fallo de RAM o CPU no destruye datos.

**Qué mejoraría primero.** Añadiría un segundo disco (o un disco externo) para el VDI y las copias. Resuelve a la vez el límite de capacidad y el punto único de fallo, y es más urgente que ampliar la RAM, que hoy sobra. Es una propuesta: no se compra nada en esta fase.

## Fuentes técnicas

| Fuente y URL | Versión/modelo y fecha de consulta | Afirmación respaldada | Aplicación al nodo |
|---|---|---|---|
| Proxmox VE, requisitos del sistema: https://pve.proxmox.com/wiki/System_Requirements | Versión: 9.3-1 (la de la ISO). Fecha: PENDIENTE | CPU de 64 bits con virtualización y 2 GB de RAM mínimos para el sistema | Preguntas 1 y 2 |
| Manual de VirtualBox 7.2, temas avanzados (virtualización anidada): https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/AdvancedTopics.html | VirtualBox 7.2.4. Fecha: PENDIENTE | Cómo exponer VT-x anidado a la VM | Pregunta 1 |
| Manual de VirtualBox 7.2, redes: https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html | VirtualBox 7.2.4. Fecha: PENDIENTE | Alcance de NAT, Red NAT y solo-anfitrión | Diseño de red y pregunta 2 |
| Ficha del fabricante de la CPU (Intel ARK, Core i3-12100) | PENDIENTE: pegar la URL y la fecha | Núcleos, hilos y compatibilidad con VT-x | Preguntas 1 y 3 |
| Ficha del SSD SPCC de `PC777` | PENDIENTE: modelo exacto, URL y fecha | Tipo y capacidad del disco | Pregunta 3 |

Las capturas de `hostname`, `os-release`, `lscpu`, `free -h`, `lsblk`, `df -h`, `VBoxManage --version` y `systemd-detect-virt` son evidencias propias del anfitrión, no fuentes técnicas.

## Dictamen de viabilidad

**Apto con condiciones.**

- **Instalar y arrancar:** viable en una VM de VirtualBox de 6 GiB de RAM, 4 vCPU y un VDI dinámico de 40 GiB.
- **Ejecutar el proyecto:** viable con `srv-aso` y `cli-linux` como contenedores LXC. Las VMs KVM completas dependen de la virtualización anidada.
- **Condiciones pendientes:** comprobar el arranque de la VM y la virtualización anidada; contrastar el SHA-256 de la ISO; vigilar el espacio libre, con solo 60 GiB; documentar la red del anfitrión.

## Evidencias y revisión docente

Capturas de `PC777` en [evidencias](../evidencias/): [`hostname` y `os-release`](../evidencias/inv-hostname-os-release.png), [`lscpu` (1)](../evidencias/inv-lscpu-1.png), [`lscpu` (2)](../evidencias/inv-lscpu-2.png), [`free -h`](../evidencias/inv-free-h.png), [`lsblk`](../evidencias/inv-lsblk.png), [`df -h`](../evidencias/inv-df-h.png), [`VBoxManage --version`](../evidencias/inv-virtualbox-version.png) y [`systemd-detect-virt`](../evidencias/inv-systemd-detect-virt.png).

Pregunta de defensa y respuesta: PENDIENTE (anotar la que haga el profesor).

[Volver al índice](../README.md)
