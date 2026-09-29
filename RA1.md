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
  * Eliminar los archivos no oficiales o versiones antiguas de Docker: 
    sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)

 * Instalar usando el repositorio apt
  * Configuración del repositorio apt de Docker.

# Añade la clave GPG oficial de Docker:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Añadir el repositorio a las fuentes de Apt:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

