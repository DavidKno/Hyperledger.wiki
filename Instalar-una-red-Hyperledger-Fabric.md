
## Instalación de requisitos
Este manual está creado mediante una máquina con ubuntu 16.04.

Primero debemos instalar go y establecer su ruta en el path para que sea accesible, para esto, primero instalamos con:

`sudo apt-get install golang-go`

Incluimos en el path, y creamos una variable que apunte a su directorio:

`export GOPATH=$HOME/go`

`export PATH=$PATH:$GOPATH/bin`

Los smart contrats de Hyperledger pueden estar escritos en nodejs y python, instalaremos estas dependencias:

`sudo apt-get install curl`

`curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`

`sudo apt-get install nodejs`

`sudo apt-get install npm`

`sudo apt-get install python`

### Instalar Docker

Necesitamos instalar docker, para desplegar Hyperledger. 

Primero añadiremos la clave GPG del repositorio de docker:



`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

`sudo add-apt-repository “deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable”`

Actualizamos la base de datos de paquetes e instalamos Docker:

`sudo apt-get update`

`sudo apt-get install -y docker-ce`
`sudo apt-get install docker-compose`
`sudo apt-get upgrade`

