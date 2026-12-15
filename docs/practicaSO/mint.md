# Linux Mint
Linux Mint es una distribución amigable derivada del Debian. Tiene el propio escritorio que se llama Cinnamon.

## Instalación del Linux Mint
La instalación fue bastante sencilla, sin la nesecidad de ir al terminal.
![image](mint1.png)
Aquí actualizo el apt.
![image](mint2.png)
![image](mint3.png)

## Instalación de aplicaciones
### Instalación de FileZilla desde la tienda de aplicaciones
![image](mint4.png)
![image](mint5.png)
### Instalación de Visual Studio Code mediante apt
He usado estos comandos:
```
sudo apt-get install wget gpg
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
rm -f packages.microsoft.gpg
 
 
sudo apt install apt-transport-https
sudo apt update
sudo apt install code
```
![image](mint6.png)
![image](mint7.png)
![image](mint8.png)

### Instalación de OBS mediante flatpak
![image](mint9.png)
![image](mint10.png)
![image](mint11.png)
![image](mint12.png)



