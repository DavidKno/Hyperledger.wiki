
## Instalación de requisitos
Este manual está creado mediante una máquina con Ubuntu 16.04.

Primero debemos instalar go y establecer su ruta en el path para que sea accesible, para esto, primero instalamos con:

`sudo apt-get install golang-go`

Incluimos en el path, y creamos una variable que apunte a su directorio:

`export GOPATH=$HOME/go`

`export PATH=$PATH:$GOPATH/bin`

Los smart contrats de Hyperledger pueden estar escritos en nodejs y python, instalamos estas dependencias:

`sudo apt-get install curl`

`curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`

`sudo apt-get install nodejs`

`sudo apt-get install npm`

`sudo apt-get install python`

### Instalar Docker

Necesitamos instalar docker, para desplegar Hyperledger. 

Primero añadiremos la clave GPG del repositorio de docker:

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"`

Actualizamos los paquetes e instalamos Docker:

`sudo apt-get update`

`sudo apt-get install docker-ce`

`sudo apt-get install docker-compose`

Verificamos que esta arrancado el servicio

`sudo systemctl status docker`

Nos mostrará una salida como esta:

![UP](https://drive.google.com/file/d/10pKtOR0zoeX62oGdgeyoto90ePMFZ4yB/view?usp=sharing)


### Descargar Hyperledger Fabric

Ejecutamos el comando:

`sudo curl -sSL https://goo.gl/6wtTN5 | sudo bash`

## Levantar red de pruebas

Para verificar que todo se ha instalado correctamente vamos ha ejecutar una red de pruebas que trae Fabric por defecto. 

Para empezar accedemos a la carpeta donde se encuentra la red por defecto y la generamos.

`cd fabric-samples/first-network`

`./byfn.sh generate`

Arrancamos la red

`./byfn.sh up`

Confirmamos que queremos inicar la red ejecutando el siguiente comando para enumerar todos los contenedores de Docker en ejecucion.

`docker ps -a`

