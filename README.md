# Nube Privada con OpenStack

## Descripción
Este proyecto consiste en el despliegue de una nube privada utilizando **OpenStack** a través de **DevStack**.  
El objetivo fue implementar un entorno funcional con servicios de cómputo, red y almacenamiento, siguiendo buenas prácticas de ITIL en gestión de configuración y disponibilidad.  

La infraestructura desplegada se diseñó con tres nodos principales:  
- **Controller**: Servicios centrales de OpenStack (Keystone, Glance, Cinder, Neutron, Nova, Horizon, Placement, RabbitMQ, MySQL, Apache).  
- **Compute**: Nodo de cómputo con Nova.  
- **Balanceador de carga**: HAProxy y Horizon para alta disponibilidad.  

El acceso a la nube se realiza mediante **VPN con Wireguard**, asegurando privacidad y control de acceso.

## Tecnologías utilizadas
- **OpenStack (DevStack)**
- **VMWare** (virtualización de nodos)  
- **Wireguard (PiVPN en Raspberry Pi 4)**  
- **DuckDNS** (DNS dinámico)  
- **HAProxy** (balanceador de carga)  
- **Apache, MySQL, RabbitMQ**

## Funcionalidades principales
- Despliegue de nube privada con acceso seguro vía VPN.  
- Alta disponibilidad mediante balanceo de carga y nodos redundantes.  
- Escalabilidad vertical y horizontal de la infraestructura.  
- Monitorización básica mediante logs y el dashboard de Horizon.  

## Ejecución
1. Clonar el repositorio de **DevStack**:  
   ```bash
   git clone https://opendev.org/openstack/devstack
   ```
2. Configurar los parámetros en `local.conf` según la infraestructura.  
3. Ejecutar el script de instalación:  
   ```bash
   ./stack.sh
   ```
4. Acceder al panel de administración a través de **Horizon** vía VPN.  

## Scripts relevantes
- [stack.sh](https://opendev.org/openstack/devstack/src/branch/master/stack.sh)  
- [unstack.sh](https://opendev.org/openstack/devstack/src/branch/master/unstack.sh)  
- [clean.sh](https://opendev.org/openstack/devstack/src/branch/master/clean.sh)  
