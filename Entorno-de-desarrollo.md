Para llevar a cabo este proyecto, todos los miembros del equipo han utilizado el entorno de desarrollo Visual Studio Code, con la versión 1.52.1 en sus ordenadores. Por otro lado, gestionamos el despliegue de la aplicación mediante una máquina virtual de Ubuntu, con la versión 20.04.1. También hemos usado Putty, con la versión 0.74, que es un cliente SSH que usaremos para conectarlo con la máquina virtual. Lo usamos porque nos facilita la introducción de comandos en la terminal y una conexión más segura con el protocolo Secure SHell con la carpeta compartida que tengamos en nuestro equipo de trabajo.

Para poder desplegar la aplicación deberemos tener instalado Ubuntu y cumplir una serie de pasos para que funcione el sistema al completo.

Visual Studio Code solamente servirá para realizar cambios en la página.

Los enlaces de descarga son:
* **Visual Code Studio:** [https://code.visualstudio.com/](https://code.visualstudio.com/)
* **Ubuntu:** [https://ubuntu.com/download/desktop](https://ubuntu.com/download/desktop)
* **Putty:** [https://www.putty.org/](https://www.putty.org/)

### Inicio

1. Configuramos el reenvío de puertos de la máquina virtual. Añadiremos una regla de reenvío de puertos, con el puerto 8001 como puerto anfitrión e invitado.
2. Creamos una carpeta compartida en la ruta que deseemos, marcando la casilla de automontar.
3. Descargamos el repositorio de GitHub (https://github.com/alemandor1/decide-single-guarrizas-postprocesado), que contiene el código de la aplicación, en la carpeta compartida que hemos creado anteriormente con la máquina virtual.
4. Arrancamos la máquina virtual y ponemos los siguientes comandos:
      * python3 -m venv entornoGuarrizas o python -m venv entornoGuarrizas
      * source entornoGuarrizas/bin/activate
      * sudo su - postgres
      * psql -c "create user guarrizas with password 'guarrizas'"
      * psql -c "create database guarrizasdb owner guarrizas"
      * exit
Con esos comandos, creamos un entorno virtual llamado entornoGuarrizas y lo activamos. Después, cambiamos al usuario postgres, para crear un usuario que se llamará guarrizas y tendrá de contraseña guarrizas también. Tras realizar ese comando, creamos una base de datos llamada guaarrizasdb, cuyo propietario será el usuario guarrizas, anteriormente creado.
5. Nos metemos dentro de la carpeta compartida. Ahí, entramos en /decide-single-guarrizas-postprocesado, donde pondremos el comando: pip3 install requirements.txt o pip install requirements.txt, según tu máquina virtual, para que instalen los paquetes necesarios para el funcionamiento de la aplicación.

Este es el contenido de nuestro requirements.txt:

[![Captura.png](https://i.postimg.cc/s2wt1S2Q/Captura.png)](https://postimg.cc/sBGnNM7s))

6. Entramos en /decide-single-guarrizas-postprocesado/decide y ponemos el comando: python3 ./manage.py createsuperuser o python ./manage.py createsuperuser, una vez dentro, nos pedirá un nombre de usuario, un correo y una contraseña; meteremos los siguientes valores:
      * username: guarrizas
      * email: guarrizas@us.es
      * password: egc202021

Este comando sirve para crear un superusuario, que podrá iniciar sesión en la página con las credenciales introducidas.

### Despliegue

1. Nos metemos en /decide-single-guarrizas-postprocesado/decide
2. Como el sistema se basa en Django, pondremos el siguiente comando para desplegar la aplicación: python3 ./manage.py runserver 0:8001
3. La aplicación estará desplegada y lista para su uso, entrando en http://localhost:8001/admin. Ahí, podremos entrar con el usuario creado anteriormente guarrizas:egc202021 o, con un usuario que hayamos creado posteriormente.

Una vez hayamos hecho todos estos pasos, cuando queramos desplegar la aplicación de nuevo, solamente tendremos que realizar los pasos del apartado ‘Despliegue’.

Si tenemos conflicto con el puerto 8001 o simplemente deseamos escoger otro por algún motivo, podemos cambiarlo editando el archivo local_settings.py, que se encuentra en la ruta /decide-single-guarrizas-postprocesado/decide/, para el que recomendamos usar Visual Studio Code, aunque se podría editar con cualquier programa de edición de fichero. El cambio consistiría en modificar la línea que pone: BASEURL = 'http://localhost:8001'; deberemos poner BASEURL = 'http://localhost:puertoQueDeseo’.

Tras realizar el cambio, ahora se accederá a la página entrando en la URL nueva, que será: http://localhost:puertoQueDeseo/admin.

Por otro lado, la aplicación la podemos desplegar con **Docker**, que automatiza el despliegue de aplicaciones dentro de contenedores de software. El despliegue se podría hacer también con **Podman**, en lugar de Docker, si quisiéramos. Hemos aprendido a desplegar la aplicación con **Docker** en la práctica 4.

Para poder hacerlo, previamente realizamos su instalación siguiendo los siguientes pasos:
* Desinstalamos versiones antiguas: sudo apt-get remove docker docker-engine docker.io containerd runc
* sudo apt-get update
* Instalamos las dependencias: sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
* Instalamos la llave de cifrado: curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
* Añadimos el repositorio: sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
* sudo apt-get update
* Instalamos Docker: sudo apt-get install docker-ce docker-ce-cli containerd.io
* Instalamos Docker-compose: sudo apt-get install docker-compose
* Añadimos el usuario a docker: sudo usermod -aG docker $USER

Posteriormente a la instalación de Docker, configuramos nuestro proyecto para lanzarlo con la herramienta, para ello seguimos los siguientes pasos:
* Accedemos a la carpeta Docker: /decide-single-guarrizas-postprocesado/docker
* Creamos el archivo Dockerfile, donde quedan reflejados los pasos a seguir para configurar el despliegue. En él se define las dependencias a instalar, se clona el repositorio y se instala los requisitos, y por último, volcamos el contenido de local_settings.py en el archivo docker-settings.py

[![Captura2222.png](https://i.postimg.cc/hjwTZMSq/Captura2222.png)](https://postimg.cc/hzLXfLzC))

* Modificamos el contenido del archivo docker-compose.yml donde quedan definidos los contenedores que vamos a lanzar.
* Para finalizar, lanzamos la aplicación con Docker con el comando: docker-compose up
* Accedemos a la URL: 'http://localhost:puertoEscogido” en nuestro caso, 'http://localhost:8000”




