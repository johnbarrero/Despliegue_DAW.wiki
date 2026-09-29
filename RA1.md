 # Instalar del entorno por el servidor Web

* Instalar Ubuntu Server (Ubuntu 26.04.1 LTS)
* Configurar el usuario
  * Nombre: John
  * Usuario: johnbarrero
  * Nombre del servidor: johnserver

* **MARCAR CASILLA PARA INSTALAR OPEN SSH SERVER**

* Configurar la IP estática por Netplan: sudo nano /etc/netplan/00-installer-config.yaml
  * Modificar el archivo

network:
  ethernets:
    ens33:
      dhcp4: false
      dhcp6: false
      match:
        macaddress: 00:0c:29:fa:3b:21
      set-name: ens33
      addresses:
        - 192.168.147.129/24
      routes:
        - to: default
          via: 192.168.147.2
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
  version: 2

  * Aplicar los cambios: sudo netplan apply

* Comprobar que los cambios se han aplicado en el terminal fuera de VMWare: ssh johnbarrero@192.168.147.129

* Instalar Docker: https://docs.docker.com/engine/install/ubuntu/
  * Eliminar los archivos no oficiales o versiones antiguas de Docker

