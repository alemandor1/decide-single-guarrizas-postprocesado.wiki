Para llevar a cabo este proyecto, todos los miembros del equipo han utilizado el entorno de desarrollo Visual Studio Code, con la versión 1.52.1 en sus ordenadores. Por otro lado, gestionamos el despliegue de la aplicación mediante una máquina virtual de Ubuntu, con la versión 20.04.1. También hemos usado Putty, con la versión 0.74, que es un cliente SSH que usaremos para conectarlo con la máquina virtual. Lo usamos porque nos facilita la introducción de comandos en la terminal.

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

Django==2.0
numpy==1.19.5
pycryptodome==3.6.6
djangorestframework==3.7.7
django-cors-headers==2.1.0
requests==2.18.4
django-filter==1.1.0
psycopg2-binary==2.7.4
django-rest-swagger==2.2.0
coverage==4.5.2
django-nose==1.4.6
jsonnet==0.12.1
django-heroku
gunicorn
