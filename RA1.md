# **INDEX DE CONTINGUTS**

* [RA1.1](url)
* * [Practica 5](https://github.com/ElHoussaITStudent/Repositori-DAW2/wiki/RA1#pt5---installar-portainer)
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

