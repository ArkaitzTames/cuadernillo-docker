# Servicios DOcker

- # Servicios Docker

- [Snapdrop](#snapdrop)
- [Excalidraw](#excalidraw)
- [Apache](#apache)
- [Code Server](#code-server)
- [Portainer](#portainer)
- [Duplicati](#duplicati)
- [Pi-hole](#pi-hole)
- [Uploader](#uploader)
- [Firefox](#firefox)
- [Obsidian](#obsidian)
- [LibreOffice](#libreoffice)
- [Jellyfin](#jellyfin)
- [Alpine](#alpine)

---

## Snapdrop

Snapdrop es una aplicación web para compartir archivos de forma local entre dispositivos sin necesidad de configuración. Funciona de manera similar a AirDrop de Apple pero es multiplataforma.

![alt text](image.png)
```yml
snapdrop:
  image: linuxserver/snapdrop:version-b8b78cc2
  container_name: snapdrop
  environment:
    - PUID=1000
    - PGID=1000
    - TZ=Etc/UTC
  volumes:
    - ./config:/config
  ports:
    - 80:80
    - 443:443
  restart: unless-stopped
```



---

## Excalidraw

Excalidraw es una herramienta de pizarra virtual para crear diagramas y bocetos con aspecto dibujado a mano. Ideal para colaboración y documentación visual.
```yml
excalidraw:
  container_name: excalidraw
  image: excalidraw/excalidraw:latest
  ports:
    - 3030:80
  restart: on-failure
```



---

## Apache

Servidor web Apache para alojar sitios web estáticos o dinámicos.
```yml
apache:
  container_name: apache
  image: httpd:latest
  ports:
    - 8080:80
  volumes:
    - ./html:/usr/local/apache2/htdocs/
  restart: unless-stopped
```



---

## Code Server

Visual Studio Code en el navegador. Permite programar desde cualquier dispositivo con acceso web.
```yml
code:
  container_name: code-server
  image: linuxserver/code-server:latest
  environment:
    - PUID=1000
    - PGID=1000
    - TZ=Europe/Madrid
    - PASSWORD=tupassword
  volumes:
    - ./config:/config
    - ./proyectos:/config/workspace
  ports:
    - 8443:8443
  restart: unless-stopped
```



---

## Portainer

Interfaz gráfica para gestionar contenedores Docker de forma visual y sencilla.
```yml
portainer:
  container_name: portainer
  image: portainer/portainer-ce:latest
  ports:
    - 9000:9000
    - 9443:9443
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock
    - portainer_data:/data
  restart: unless-stopped
```



---

## Duplicati

Sistema de copias de seguridad con cifrado, compresión y soporte para múltiples destinos (cloud, local, FTP, etc.).
```yml
duplicati:
  container_name: duplicati
  image: linuxserver/duplicati:latest
  environment:
    - PUID=1000
    - PGID=1000
    - TZ=Europe/Madrid
  volumes:
    - ./config:/config
    - ./backups:/backups
    - ./source:/source
  ports:
    - 8200:8200
  restart: unless-stopped
```



---

## Pi-hole

Bloqueador de anuncios a nivel de red. Actúa como servidor DNS filtrando dominios publicitarios y de rastreo.
```yml
pihole:
  container_name: pihole
  image: pihole/pihole:latest
  ports:
    - 53:53/tcp
    - 53:53/udp
    - 8053:80/tcp
  environment:
    - TZ=Europe/Madrid
    - WEBPASSWORD=tupassword
  volumes:
    - ./etc-pihole:/etc/pihole
    - ./etc-dnsmasq.d:/etc/dnsmasq.d
  restart: unless-stopped
```



---

## Uploader

Servicio para subir archivos a través de una interfaz web simple.
```yml
uploader:
  container_name: uploader
  image: bloodhunterd/fileuploader:latest
  ports:
    - 8090:80
  volumes:
    - ./uploads:/uploads
  environment:
    - UPLOAD_DIR=/uploads
  restart: unless-stopped
```



---

## Firefox

Navegador Firefox ejecutándose en contenedor, accesible desde el navegador web.
```yml
firefox:
  container_name: firefox
  image: linuxserver/firefox:latest
  environment:
    - PUID=1000
    - PGID=1000
    - TZ=Europe/Madrid
  volumes:
    - ./config:/config
  ports:
    - 3000:3000
  shm_size: "1gb"
  restart: unless-stopped
```



---

## Obsidian

Aplicación de toma de notas basada en Markdown con gráficos de relaciones entre notas.
```yml
obsidian:
  container_name: obsidian
  image: ghcr.io/linuxserver/obsidian:latest
  environment:
    - PUID=1000
    - PGID=1000
    - TZ=Europe/Madrid
  volumes:
    - ./config:/config
    - ./vaults:/vaults
  ports:
    - 3001:3000
  restart: unless-stopped
```



---

## LibreOffice

Suite ofimática completa (procesador de textos, hojas de cálculo, presentaciones) accesible desde el navegador.
```yml
libreoffice:
  container_name: libreoffice
  image: linuxserver/libreoffice:latest
  environment:
    - PUID=1000
    - PGID=1000
    - TZ=Europe/Madrid
  volumes:
    - ./config:/config
    - ./documentos:/documentos
  ports:
    - 3002:3000
  restart: unless-stopped
```



---

## Jellyfin

Servidor multimedia para organizar y reproducir películas, series, música y fotos. Alternativa de código abierto a Plex.
```yml
jellyfin:
  container_name: jellyfin
  image: jellyfin/jellyfin:latest
  environment:
    - PUID=1000
    - PGID=1000
    - TZ=Europe/Madrid
  volumes:
    - ./config:/config
    - ./cache:/cache
    - ./media:/media
  ports:
    - 8096:8096
  restart: unless-stopped
```



---

## Alpine

Contenedor con Alpine Linux, una distribución ligera ideal para pruebas y desarrollo.
```yml
alpine:
  container_name: alpine
  image: alpine:latest
  command: /bin/sh -c "while true; do sleep 3600; done"
  volumes:
    - ./data:/data
  restart: unless-stopped
```



---

## Despliegue completo

Para levantar todos los servicios simultáneamente, crea un archivo `docker-compose.yml` con todos los servicios y ejecuta:
```bash
docker-compose up -d
```

Para detener todos los servicios:
```bash
docker-compose down
```

---

