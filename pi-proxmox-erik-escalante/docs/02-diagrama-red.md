# 02 · Diagrama de red

**Proyecto intermodular · 2º ASIR · Erik Escalante Domenech**

Este diseño es una propuesta para Proxmox en una VM de VirtualBox en el PC de clase. Se valida en la fase 4 con las salidas reales del nodo. Usa el direccionamiento de referencia de la asignatura. Comprobado con `ip -br addr` de `PC777`: la red del aula es `10.112.7.77/26` y `vboxnet0` ya usa `192.168.56.1/24`, así que no hay choque con `10.0.2.0/24` ni con `192.168.56.0/24`. PENDIENTE: añadir la captura.

## 1. Diagrama

```mermaid
flowchart TD
    HOST["Anfitrión · PC777<br/>navegador y SSH<br/>solo-anfitrión 192.168.56.1"] --> SOLO["Red solo-anfitrión · 192.168.56.0/24"]
    SOLO --> VMBR1

    subgraph PVE["VM VirtualBox · nodo pve-escalante · Proxmox VE"]
        VMBR1["vmbr1 · gestión e invitados<br/>192.168.56.10/24 · adaptador 2"]
        VMBR1 --- SRV["CT 120 · srv-aso<br/>192.168.56.20/24"]
        VMBR1 --- CLI["CT 130 · cli-linux<br/>192.168.56.30/24"]
        CLI -.->|"Samba 445/tcp"| SRV
        VMBR1 ---|"Reenvío IP + NAT MASQUERADE"| VMBR0["vmbr0 · salida<br/>10.0.2.15/24 · adaptador 1"]
    end

    VMBR0 --> NAT["Red NAT NatNetwork<br/>gateway 10.0.2.1 · DNS 10.0.2.3"]
    NAT --> NET["Salida autorizada a Internet"]
```

**Lectura del esquema**

- Adaptador 1 de la VM: Red NAT `NatNetwork` (`10.0.2.0/24`). Es la única salida del nodo y lleva el gateway por defecto.
- Adaptador 2 de la VM: red solo-anfitrión (`192.168.56.0/24`). Sirve para abrir el panel `https://192.168.56.10:8006` desde el navegador del PC y para SSH y Ansible.
- Los contenedores están en `vmbr1` y salen a Internet a través del nodo, que reenvía y aplica NAT con la IP de `vmbr0`.
- No se usa adaptador puente: la red del aula no se toca.

## 2. Tabla de direccionamiento

| Elemento | Nombre | IP | Función | Recursos |
|---|---|---|---|---|
| Anfitrión (interfaz solo-anfitrión) | `PC777` | 192.168.56.1/24 | Navegador, SSH y Ansible hacia el laboratorio | 15 GiB de RAM en total |
| Nodo Proxmox (salida) | `pve-escalante` · `vmbr0` | 10.0.2.15/24 | Salida a Internet; lleva el gateway por defecto | 4 vCPU, 6 GiB de RAM y VDI de 40 GiB (toda la VM) |
| Nodo Proxmox (gestión) | `pve-escalante` · `vmbr1` | 192.168.56.10/24 | Panel web, gateway y NAT de los invitados | Incluido en el nodo |
| Servidor ASO | `srv-aso` · CT 120 | 192.168.56.20/24 | Servicio principal (Samba) | 2,0 GiB de RAM y 6 GiB de disco |
| Cliente | `cli-linux` · CT 130 | 192.168.56.30/24 | Pruebas | 1,0 GiB de RAM y 4 GiB de disco |

**Parámetros de red**

- Subred de gestión e invitados: `192.168.56.0/24`, sin VLAN.
- Gateway de `srv-aso` y `cli-linux`: `192.168.56.10`.
- Gateway del nodo: `10.0.2.1`. DNS: `10.0.2.3` (nodo y contenedores).
- La red solo-anfitrión no debe tener servidor DHCP activo, para usar las IP estáticas de la tabla. Si ya existe uno, se desactiva o se confirma antes que no solapa con `.10`, `.20` y `.30`.

## 3. Puertos necesarios

| Puerto | Protocolo | Origen → Destino | Uso |
|---|---|---|---|
| 8006 | TCP | Anfitrión → nodo (`192.168.56.10`) | Panel web de Proxmox |
| 22 | TCP | Anfitrión / Ansible → nodo y contenedores | SSH |
| 445 | TCP | `cli-linux` → `srv-aso` | Samba (SMB) |
| 139 | TCP | `cli-linux` → `srv-aso` | NetBIOS, solo si hace falta |
| 53 | UDP/TCP | Nodo y contenedores → `10.0.2.3` | Resolución de nombres |
| 80 y 443 | TCP | Nodo y contenedores → Internet | Repositorios y actualizaciones |

## 4. Medidas de aislamiento

- Los contenedores solo están en la red solo-anfitrión: nadie del aula puede llegar a ellos. La red es visible solo desde mi PC.
- El nodo hace NAT solo de salida. No hay redirecciones de puertos hacia los contenedores.
- Samba se limita a `192.168.56.30` → `192.168.56.20`.
- El panel `:8006` solo se usa desde el anfitrión.
- Acceso por SSH con clave y sin login directo de root en los contenedores.
- Contenedores LXC sin privilegios.
- El firewall de Proxmox no es obligatorio en el proyecto. Si se activa, primero se preparan las reglas y el acceso por consola de VirtualBox, y después se comprueba que sigo administrando el nodo.

El NAT es traducción de direcciones, no una política de aislamiento completa. Las reglas se validarán en las pruebas de seguridad (fase 11).

## 5. Configuración de red propuesta del nodo

Se integra en el `/etc/network/interfaces` existente sin duplicar bridges ni rutas. Los nombres `nic0` y `nic1` se sustituyen tras relacionar cada MAC con su adaptador de VirtualBox (`ip -br link`). Se aplica desde la consola de VirtualBox con `ifreload -a`, no por una única sesión SSH.

```text
auto lo
iface lo inet loopback

iface nic0 inet manual
iface nic1 inet manual

auto vmbr0
iface vmbr0 inet static
    address 10.0.2.15/24
    gateway 10.0.2.1
    dns-nameservers 10.0.2.3
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0

auto vmbr1
iface vmbr1 inet static
    address 192.168.56.10/24
    bridge-ports nic1
    bridge-stp off
    bridge-fd 0
    post-up iptables -w -t nat -C POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE 2>/dev/null || iptables -w -t nat -A POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE
    post-down if iptables -w -t nat -C POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE 2>/dev/null; then iptables -w -t nat -D POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE; fi

source /etc/network/interfaces.d/*
```

El reenvío de IP se mantiene con `/etc/sysctl.d/91-pi-forward.conf` (`net.ipv4.ip_forward = 1`). La regla de NAT se prueba primero de forma temporal y se hace persistente después de validarla, con aprobación del profesor.

## 6. Validación prevista

- Nodo: `ip route` muestra `default via 10.0.2.1 dev vmbr0` y `192.168.56.0/24 dev vmbr1`.
- Nodo: `hostname -f` y `getent hosts pve-escalante.lab.test` resuelven a `192.168.56.10`.
- Anfitrión: abre `https://192.168.56.10:8006`.
- `srv-aso` y `cli-linux`: ruta por defecto por `192.168.56.10`, DNS y acceso a repositorios.
- Entre contenedores: ping y acceso Samba de `cli-linux` a `srv-aso`.
- Tras reiniciar el nodo: la gestión y el NAT siguen funcionando.

[Volver al índice](../README.md)
