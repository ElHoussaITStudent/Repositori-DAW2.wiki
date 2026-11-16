# **INDEX DE CONTINGUTS**

* [RA1.1](url)
* * [Practica 5](https://github.com/ElHoussaITStudent/Repositori-DAW2/wiki/RA1#pt5---installar-portainer)
* * [Practica 6](https://github.com/ElHoussaITStudent/Repositori-DAW2/wiki/RA1#pt6---installació-de-mysql--phpmyadmin)
* [RA1.2](url)
* [RA1.3](url)
* [RA1.4](url)
* [RA1.5](url)

***
# **RA1**
## Pt3 - Instal·lar de l'entorn pel servidor Web:

Pas 1: Configuració inicial a VMware
A VMware creem una nova màquina virtual, hem d'especificar el nom, on es guardarà el disc dur, quina ISO volem utilitzar (Ubuntu Server) i les característiques de la màquina (RAM, emmagatzematge, processadors, etc...)

Pas 2: Instal·lació del sistema operatiu
Després de configurar la màquina correctament, l'obrim i ens demanarà instal·lar el sistema operatiu d'Ubuntu Server, durant la instal·lació ens suggereix habilitar el servei SSH, la qual cosa és necessària (si no l'hem instal·lat prèviament, podem fer-ho amb aquesta comanda: "sudo apt install openssh-server -y") 
També ens demanarà el nom d'usuari, el nom del servidor i la contrasenya

Pas 3: Configuració de la xarxa
Ja tenim el nostre Ubuntu Server operatiu. Ara hem de configurar la xarxa; és imprescindible tenir connexió a internet, si no és el cas, hem de configurar l'arxiu de Netplan (utilitzant l'editor de text "nano") que està ubicat a "/etc/netplan/", una vegada configurat, guardem els canvis i executem "sudo netplan apply"

Pas 4: Preparació per a Docker
Ara el que queda és instal·lar Docker dins del servidor, prèviament hem de tenir els paquets de certificats instal·lats i afegir el repositori oficial de Docker al servidor amb les comandes següents:
1. sudo apt-get install ca-certificates curl
2. sudo install -m 0755 -d /etc/apt/keyrings
3. sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
4. sudo chmod a+r /etc/apt/keyrings/docker.asc
5. echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
6. sudo apt-get update

Pas 5: Instal·lació de Docker
Finalment, instal·lem Docker amb la comanda següent: "sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y"


***

## Pt4 - Instal·lar servidor web Nginx  
### Pas 1:
* Instalem i confugurem Nginx, creem el directori Nginx en /opt/nginx-server i donem permisos amb chmod 777
### Pas 2:
* Creem l'arxiu de configuracio docker-compose.yml dins de la carpeta anteriorment creada amb les seguents comandes:  
<img width="330" height="177" alt="Captura desde 2026-10-05 16-23-45" src="https://github.com/user-attachments/assets/f99687d2-dcfc-47ae-9bc1-06b76d0fb76c" />  

### Pas 3:
* Una vegada confugurat correctament Nginx, creem una carpeta per posar contingut per pugar a docker
* Creem la carpeta /opt/nginx-server/html amb un index.html dins, editem el index.html amb nano  
### Pas 4:
* Pugem el contingut amb la comanda sudo docker compose up -d
* Per comprovar si ha funcionat correctament, posem la adresa ip del servidor amb un navagador amb el port 80 obert
<img width="651" height="174" alt="Captura desde 2026-10-05 16-04-57" src="https://github.com/user-attachments/assets/dd7d8c86-c5df-4134-a7b9-428475f29e30" />

## Pt5 - Instal·lar Portainer

### Pas 1:
- Instal·lem i configurem Portainer, creem el directori en `/opt/portainer` i ens movem a dins amb `cd /opt/portainer`

### Pas 2:
- Creem l'arxiu de configuració `docker-compose.yml` dins de la carpeta anteriorment creada amb la següent configuració:

<img width="440" height="369" alt="Captura desde 2026-10-19 17-28-21" src="https://github.com/user-attachments/assets/b9ca95b2-027e-4af3-a62e-886451973fa2" />

### Pas 3:
- Pugem el contingut amb la comanda `sudo docker compose up -d`
- Executem la següent comanda per poder buscar el token de seguretat que ens demanarà després al navegador: `sudo docker logs portainer | grep setup_token`

### Pas 4:
- Busquem en el navegador l'adreça IP amb el port 9443 i comprovem que funciona:

<img width="590" height="295" alt="Captura desde 2026-10-19 17-32-11" src="https://github.com/user-attachments/assets/5c4afa34-d9c3-425a-ad92-1c79a192d33d" />


## Pt6 - Instal·lació de MySQL + phpMyAdmin

### Pas 1:
- Instal·lem i configurem MySQL, creem el directori mysql i ens movem a dins
- Creem l'arxiu de configuració "docker-compose.yml" dins de la carpeta anteriorment creada amb la següent configuració:
<img width="679" height="346" alt="Captura desde 2026-11-13 15-54-01" src="https://github.com/user-attachments/assets/d7e5b774-8639-4778-a5a6-ee0d3c7ce731" />

### Pas 2:
- Pugem el contingut amb la comanda "sudo docker compose up -d"

### Pas 3:
- Entrem a Portainer des del navegador (https://"IP del servidor":9443), anem a l'apartat Networks i creem una nova xarxa amb el driver bridge:
<img width="600" height="600" alt="Captura desde 2026-11-09 20-46-18" src="https://github.com/user-attachments/assets/440bfdbe-97b1-4baa-924c-f22f99678de5" />


### Pas 4:
- Instal·lem i configurem phpMyAdmin, creem el directori phpmyadmin i ens movem a dins
- Creem l'arxiu de configuració "docker-compose.yml" dins de la carpeta anteriorment creada amb la següent configuració:

<img width="389" height="214" alt="Captura desde 2026-11-13 15-59-49" src="https://github.com/user-attachments/assets/82a7a421-8b61-4d7a-9981-8419abba817b" />


- Pugem el contingut amb la comanda "sudo docker compose up -d"

### Pas 5:
- Afegim els contenidors de MySQL, NGINX i phpMyAdmin a la xarxa utilitzant la comanda "docker network connect":
  - sudo docker network connect --alias mysql xarxa-mysql mysql-container
  - sudo docker network connect xarxa-mysql nginx-web
  - sudo docker network connect xarxa-mysql phpmyadmin

### Pas 6:
- Busquem en el navegador l'adreça IP amb el port 8080 (http://"Ip del servidor":8080), iniciem sessió amb l'usuari root i comprovem que funciona:
<img width="400" height="400" alt="Captura desde 2026-11-09 21-02-49" src="https://github.com/user-attachments/assets/494b12e8-00f4-4eca-a7c1-fae1d7cee181" />
<br>
<img width="800" height="600" alt="Captura desde 2026-11-09 21-22-28" src="https://github.com/user-attachments/assets/a24a7052-192b-4ad9-a182-c95fada236f7" />
