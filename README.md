#  Proyecto de Automatización Ansible - VPN Full-Mesh (Fase 1)

**Autores:** Gonzalo Bastias Sebastian Cruces Giovanny Herrera

#Descripción General
Este proyecto automatiza el despliegue de una infraestructura de red segura utilizando **Ansible** sobre routers virtuales Cisco IOSv en GNS3. 

La arquitectura de red se divide en dos capas:
1. **Underlay:** Enrutamiento dinámico mediante **OSPF** (Área 0) para garantizar la conectividad entre los enlaces físicos.
2. **Overlay:** Red superpuesta utilizando **túneles GRE** en una topología **Full-Mesh** (todos contra todos), asegurados y cifrados mediante políticas **IPSec**.

#Requisitos Previos (Configuración Base)
Para que Ansible pueda ejecutar el Playbook exitosamente, los routers deben contar con una configuración inicial manual mínima para permitir la conexión:
- Direccionamiento IP vía DHCP en la interfaz de gestión (`GigabitEthernet0/0`).
- Usuario con privilegios y contraseña (`admin`).
- Configuración de `hostname`, `ip domain-name` y generación de llaves `crypto key generate rsa`.
- Habilitación de acceso remoto mediante SSHv2.

#Estructura y Modularidad del Proyecto
El código está estructurado dividiendo las tareas en **Roles** y separando la lógica de las variables de entorno. Se hizo uso del módulo oficial `cisco.ios.ios_config`, garantizando la **idempotencia** de las tareas.

Este es el árbol de directorios exacto del proyecto:

```text
proyecto_ansible_bch/
├── ansible.cfg          # Archivo de configuración principal de Ansible
├── hosts.ini            # Inventario con las IPs de gestión de los routers
├── site.yml             # Playbook maestro que ejecuta los roles
├── README.md            # Documentación del proyecto
├── group_vars/
│   └── all.yml          # Archivo cifrado (ansible-vault) con la clave IPSec
├── host_vars/
│   ├── R1.yml           # Variables específicas (IPs, vecinos) de R1
│   ├── R2.yml           # Variables específicas (IPs, vecinos) de R2
│   └── R3.yml           # Variables específicas (IPs, vecinos) de R3
└── roles/
    ├── config_base/
    │   └── tasks/
    │       └── main.yml # Tareas: interfaces físicas y loopbacks
    ├── ospf/
    │   └── tasks/
    │       └── main.yml # Tareas: proceso OSPF y anuncio de redes
    └── vpn/
        └── tasks/
            └── main.yml # Tareas: criptografía IPSec y túneles GRE

##Ejecución del Playbook
Para iniciar el despliegue automatizado, posiciónese en el directorio raíz del proyecto y ejecute el siguiente comando. 
*(Nota: El sistema le solicitará la contraseña del Vault para desencriptar la clave IPSec).*

```bash
ansible-playbook site.yml --ask-vault-pass
