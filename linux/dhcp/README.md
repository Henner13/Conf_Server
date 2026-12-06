**Nota:** La siguiente actividad está sacada de máquinas virtuales, y esta primera parte es una explicación de como preparamos una tarjeta de red.
![dhcp 1](capturas/dhcp_1.png)
Para comenzar nos pondremos como usuario root:
```bash
sudo su
```

Después para ver nuestra ip usaremos el comando
```bash
ip addr
```
Para la configuración usaremos siempre el enp0s8 que es la ip de la red interna y ahora mismo no hay ip asignada.

Para asignar una ip debemos ir a la carpeta `netplan`.

```bash
cd /etc/netplan
ls -l
```

![dhcp 2](capturas/dhcp_2.png)

Aquí usaremos un editor como `nano` para editar el archivo 50-cloud-init.yaml.

![dhcp 3](capturas/dhcp_3.png)
 Vamos a usar una 
![dhcp 4](capturas/dhcp_4.png)
Una vez hecho esto hay que aplicarlo con 
```bash
netplan apply
```
Y comprobamos con 
```bash
ip addr show enp0s8
```

![dhcp 5](capturas/dhcp_5.png)
## *Servicio DHCP*

Para empezar este servicio es necesario primero actualizar el sistema operativo.
```bash
sudo apt-get update && sudo apt-get upgrade
```

Una vez actualizado hay que instalar el paquete del servicio DHCP
```bash
sudo apt-get install isc-dchp-server
```
![dhcp 6](capturas/dhcp_6.png)
Ahora, como lo que quiero es dar servicio DHCP con mi adaptador interno, y no con mi router, es decir, con `enp0s8` vamos a ir al siguiente directorio y listarlo .

```bash
cd /etc/default
ls -l
```

![dhcp 7](capturas/dhcp_7.png)
Configuraremos el archivo `isc-dhcp-server` con `nano`.
Es muy simple, solo hay que poner nuestro nombre de interface en el tipo de IP que vayamos a usar, en nuestro caso `enp0s8`.
![dhcp 8](capturas/dhcp_8.png)
Pulsamos `Ctrl + X ` para guardar.

Ahora lo que tenemos que hacer es configurar el servicio. Para ello vamos a ir a l directorio `dhcp`

```bash
cd dhcp
ls -l
```
![dhcp 9](capturas/dhcp_9.png)
Entramos en la carpeta con `nano`
![dhcp 10](capturas/dhcp_10.png)
Aquí habilitamos quitando `#`.
Lo primero es indicar la subnet que vayamos a usar junto con la máscara de red.
Después el rango sobre el que actuará nuestro servicio DHCP.
Seguido del DNS que pondremos siempre la IP de nuestro servidor para a futuro establecer este servicio, es decir si uso otro servidor pondré la IP de ese servidor.

Después el tiempo de concesión que es el tiempo en que mantiene una IP.
Y el max es el tiempo máximo que un dispositivo tendrá la IP. (Todo en segundos)
![dhcp 11](capturas/dhcp_11.png)
Por último tenemos el host fantasia para establecer un IP concreta al equipo que queramos, para eso hay que poner la MAC y la IP que queramos reservar. Podemos hacerlo las veces que queramos copiando y pegando el código y cambiando los datos.
En este caso guardamos para un cliente Ubuntu Linux la IP 192.168.100.100.

Después para ver el estado del servicio tenemos dos posibles comandos:

```bash
sudo systemctl status isc-dhcp-server
```

```bash
sudo service isc-dhcp-server status
```

Cualquiera sirve.

![dhcp 12](capturas/dhcp_12.png)
Para evitar fallos antes usaremos los comando `stop` y `start`
```bash
sudo service isc-dhcp-server stop
```

```bash
sudo service isc-dhcp-server start
```

```bash
sudo service isc-dhcp-server status
```

Si todo ha ido bien, debería salir que está activado en verde como en la imagen.


Comprobamos en el cliente Ubuntu que habíamos reservado la dirección 192.168.100.100
![dhcp 13](capturas/dhcp_13.png)

Demostramos que el DHCP automático está activado.
![dhcp 14](capturas/dhcp_14.png)

Ahora comprobamos con un cliente Windows 7
Demostramos que está el servicio DHCP activado
![dhcp 15](capturas/dhcp_15.png)

Vemos que ha cogido nuestra primera IP 192.168.100.66
![dhcp 16](capturas/dhcp_16.png)
