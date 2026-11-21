# Instalación del entorno para el servidor Web

Configuración inicial para la máquina virtual Ubuntu Server y Docker.

---
## 1. Instalación inicial de Ubuntu Server
* **Versión:** Ubuntu Server 26.04.1 LTS
* **Datos del usuario:**
  * Nombre: `John`
  * Usuario: `johnbarrero`
  * Nombre del servidor: `johnserver`

* **Importante:** Marcar la casilla para instalar **OpenSSH Server** durante el asistente.

## 2. Configurar IP estática con Netplan
  #### Modificar el archivo de configuración de red:
```bash
   sudo nano /etc/netplan/00-installer-config.yaml
```
```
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
```

  #### Aplicar los cambios
```
sudo netplan apply
```

#### Comprobar que los cambios se han aplicado en el terminal fuera de VMWare
```
 ssh johnbarrero@192.168.147.130
```
## 3. Instalación de Docker
[Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)  

 **Eliminar versiones previas**
```
    sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```
 ####  Configurar el repositorio APT oficial de Docker


Añade la clave GPG oficial de Docker:
```
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

 Añadir el repositorio a las fuentes de Apt:
```
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Actualizar la lista de paquetes para indexar Docker:
   ```bash
   sudo apt update
   ```

---

## Instalación nginx

Crear la estructura de carpetas y acceder al directorio del proyecto:

```bash
sudo mkdir -p /opt/nginx-server/html
cd /opt/nginx-server
```
Desde el directorio: cd /opt/nginx-server crear el archivo de configuración docker-compose.yml:

```
mkdir -p html
```

Crear el archivo docker-compose.yml 
```
nano docker-compose.yml
```
```
services:
  web:
    image: nginx:latest
    container_name: nginx-web
    ports:
      - "80:80"
      - "443:443"
    restart: always
    volumes:
      - ./html:/usr/share/nginx/html
```
**Importante:** Asignar los permisos de la carpeta `html` al usuario para poder modificar los archivos:

 ```bash
 sudo chown -R johnbarrero:johnbarrero /opt/nginx-server/html
 ```
Iniciar los servicios de Docker
```
docker compose up -d
```
### Comprobación y subida de archivos (WinSCP)

Para verificar la conexión y subir contenido web al servidor mediante SFTP:

1. Conectarse por **SFTP** a la IP del servidor con el usuario y contraseña.
2. Navegar a la ruta: `/opt/nginx-server/html/`
3. Subir un archivo html para comprobar que se transfieren los archivos y se aplican los permisos correctamente.

## Instalación Portainer

### 1. Crear la carpeta y entrar
```bash
sudo mkdir -p /opt/portainer
```
```bash
cd /opt/portainer
```
---

### 2. Configuración de Docker Compose

Creación del archivo de definición del servicio:

```bash
sudo nano docker-compose.yml
```

Dentro del `docker-compose.yml`:

> ```yaml
> services:
>   portainer:
>     image: portainer/portainer-ce:latest
>     container_name: portainer
>     restart: always
>     ports:
>       - "9443:9443"
>       - "8000:8000"
>       - "9000:9000"
>     volumes:
>       - /var/run/docker.sock:/var/run/docker.sock
>       - portainer_data:/data
>
> volumes:
>   portainer_data:
>     driver: local
> ```
---

### Desplegar
```bash 
sudo docker compose up -d
```

Cuando entre en el servicio de Portainer ```(ip+puerto)``` Pedirá un token.
```bash
docker logs portainer | grep setup_token
```

Para acceder al portainer escribir la direccion y el host: 

```bash
http://192.168.147.130:9000
```
---
## Instalación MySQL y phpMyAdmin

### 1. Crear la carpeta y entrar
```bash
sudo mkdir -p /opt/mysql
```
```bash
cd /opt/mysql
```
---
### 2. Configuración de Docker Compose

Creación del archivo de definición del servicio:

```bash
sudo nano docker-compose.yml
```

Dentro del `docker-compose.yml`:
```yaml
  services:
    mysql:
      image: mysql:latest
      container_name: mysql-container
      restart: always
      environment:
        MYSQL_ROOT_PASSWORD: la_teva_contrasenya_root_molt_segura
        MYSQL_DATABASE: my_database
        ports:
          - "3306: 3306"
        volumes:
          - mysql_data:/var/lib/mysql

  volumes:
    mysql_data:
```
Desplegar el servicio de Docker y comprobar que esta el contenedor en Portainer
`Home > local > Containers`
(Debería salir el contenedor en el menu de contenedores)
### Conexión de red entre contenedores (MySQL y phpMyAdmin)

*   Para que los contenedores puedan comunicarse entre sí deben estar dentro de la misma red virtual.
*   Se puede crear la red manualmente desde la interfaz de Portainer y luego indicarle al archivo de configuración (`.yaml`) que la utilice conectando ambos servicios a ella.

```yaml
  services:
    mysql:
      image: mysql:latest
      container_name: mysql-container
      restart: always
      environment:
        MYSQL_ROOT_PASSWORD: contraseña
        MYSQL_DATABASE: my-database
      ports:
        - "3306:3306"
      volumes:
        - mysql_data:/var/lib/mysql
    phpmyadmin:
      image: phpmyadmin/phpmyadmin
      container_name: phpmyadmin
      restart: always
      environment:
        PMA_HOST: mysql
        PMA_PORT: 3306
      ports:
        - "8080:80"
  volumes:
    mysql_data
```

Comprobar que se levanta el contenedor de phpmyadmin haciendo docker compose up -d

*   **Creación de la red (Portainer):** Antes de levantar este archivo, debe ir al menú lateral **Networks** > **Add network** > Indicar el nombre (ej: `red_db`) > **Create the network**.
*   `networks`: Dentro de cada servicio, especifica a qué red o redes virtuales se va a enchufar ese contenedor al arrancar.
*   `external: true`: Le indica al motor de Docker que esta red ya ha sido creada por fuera (en este caso, por usted en Portainer) y que no debe intentar generarla desde cero, sino simplemente buscarla y usarla. 
*   **Conexion de la red en los contenedores:** Ir a la sección **Containers** en Portainer, entrar en cada contenedor, buscar la sección **Connected networks**, seleccionar la red creada y pulsar **Join network**.

### Instalación y configuración de PHP-FPM

*   Para ejecutar código PHP y conectarlo con MySQL, creamos la estructura de carpetas en `/opt` (`/opt/php` y `/opt/php/src`) y preparamos una imagen que incluya los controladores de base de datos.

```bash
sudo mkdir -p /opt/php/src
cd /opt/php
```

**1. Creación del Dockerfile:**

```dockerfile
FROM php:8.3-fpm
RUN docker-php-ext-install pdo pdo_mysql mysqli
```

**2. Creación y protección del archivo `.env`:**

```bash
sudo nano .env
```

```env
DB_HOST=mysql-container
DB_NAME=my-database
DB_USER=root
DB_PASS=Tebasperro1
```

Restringir permisos de lectura/escritura solo al propietario
```bash
sudo chmod 600 .env
```

**3. Archivo `docker-compose.yml` (en `/opt/php`):**

```yaml
services:
  php:
    build:
      context: .
    container_name: php-fpm
    restart: always
    env_file:
      - .env
    volumes:
      - ./src:/var/www/backend
```

**4. Construcción, despliegue y conexión a la red:**

```bash
sudo docker compose up -d --build
sudo docker network connect red_db php-fpm
```
---

### Integración de NGINX con PHP-FPM

*   Modificamos su `docker-compose.yml` y añadimos su archivo de configuración `default.conf` dentro de `/opt/nginx-server`.

**1. Actualizar volúmenes en `/opt/nginx-server/docker-compose.yml`:**

```yaml
    volumes:
      - ./html:/usr/share/nginx/html:ro
      - ../php/src:/var/www/backend:ro
      - ./default.conf:/etc/nginx/conf.d/default.conf:ro
```

**2. Crear el archivo `/opt/nginx-server/default.conf`:**

```bash
cd /opt/nginx-server
sudo nano default.conf
```

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        alias /var/www/backend/;
        try_files $uri =404;

        location ~ \.php$ {
            fastcgi_pass php-fpm:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $request_filename;
        }
    }
}
```

**3. Aplicar los cambios y recrear el contenedor:**

```bash
sudo docker compose up -d --force-recreate
```


### Despliegue y pruebas de la aplicación de ejemplo

*   Para verificar que NGINX, PHP-FPM y MySQL funcionan correctamente en conjunto, desplegamos una aplicación de prueba con sistema de inicio de sesión (`pagina exemple`).

**1. Transferencia de archivos al servidor:**

*   Mediante **WinSCP** (protocolo `SFTP`, puerto `22`), subimos la carpeta descomprimida `pagina exemple` desde Windows a nuestro directorio personal en Ubuntu (`/home/johnbarrero/`).

**2. Distribución del frontend y backend en `/opt`:**

```bash
sudo cp -r ~/"pagina exemple"/frontend/* /opt/nginx-server/html/
sudo cp -r ~/"pagina exemple"/backend/* /opt/php/src/
```

**3. Importación de la base de datos y creación de usuario:**

*   Editamos el archivo `init.sql` para apuntar a nuestra base de datos (`` `my-database` ``) y añadimos un `INSERT` con nuestras credenciales de usuario (utilizando un hash `bcrypt` en `password_hash`).
*   Accedemos a **phpMyAdmin** (`http://192.168.147.130:8080`) e importamos el archivo `init.sql` desde la pestaña **Importar**.

```bash
# Comando opcional para generar un hash bcrypt desde el contenedor PHP
sudo docker exec php-fpm php -r "echo password_hash('TuContraseña', PASSWORD_BCRYPT) . PHP_EOL;"
```

**4. Verificación del login:**

*   Accedemos a `http://192.168.147.130/` en el navegador e iniciamos sesión con el usuario recién creado para confirmar que PHP valida las credenciales contra MySQL y muestra el mensaje de bienvenida.

**Anotaciones y configuración:**

*   **Subida previa con WinSCP:** Se transfiere primero a `/home/johnbarrero/` y luego se copia con `sudo` porque la carpeta `/opt` pertenece a `root` y WinSCP no tiene permisos de escritura directa allí.
*   **Comillas invertidas en SQL:** Como el nombre `my-database` contiene un guion medio, es obligatorio envolverlo entre comillas invertidas (`` `my-database` ``) dentro de `init.sql` para evitar errores de sintaxis (`#1064`).
*   **Contraseñas con hash:** La tabla `usuarios` no admite contraseñas en texto plano; PHP las valida mediante `password_verify()` contra un hash `bcrypt` (`$2y$...`).
*   **Reconexión de red:** Si al recrear `nginx-web` se desconecta de `red_db` y entra en bucle (`host not found in upstream "php-fpm"`), se soluciona deteniéndolo (`docker stop nginx-web`), conectándolo (`docker network connect red_db nginx-web`) y arrancándolo de nuevo (`docker start nginx-web`).