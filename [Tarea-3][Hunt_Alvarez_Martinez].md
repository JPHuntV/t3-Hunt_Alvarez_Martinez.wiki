# [Tarea 3][Hunt_Alvarez_Martinez]
## Descripción de la actividad
El siguiente es el repositorio correspondiente a la tarea 3 del curso de Desarrollo de aplicaciones para dispositivos móviles del Instituto Tecnológico de Costa Rica, y fue desarrollada por:
* Jean Hunt
* Keila Alvarez
* Keilor Martinez

La tarea consistia en crear un RESTful API con PostgreSQL en un ambiente de desarrollo Linux(Ubuntu) haciendo uso de NodeJS y Express.

## Instalación de los requerimientos
### NodeJS
Para instalar NodeJS se deben de seguir los siguientes pasos:
1. Abrir la terminal presionando las teclas Ctrl+Alt+T
2. Escribir el siguiente comando en la terminal:
`sudo apt install nodejs` 
3. Una vez instalado, verificar la correcta instalación con el siguiente comando:
`node -v`

> `v14.16.1`

4.Instalar el gestor de paquetes de Node (npm):
`sudo apt install npm`

5.Verificar la correcta instalación: `npm -v`
> `v6.14.12`

### Express

Una vez instalado NodeJS se debe de crear una carpeta que vaya a funcionar como directorio del proyecto. Para ello se deben de seguir los siguientes pasos:

1.Abrir la terminal presionando las teclas Ctrl+Alt+T 

2.Crear una nueva carpeta y abirla en la terminal:
 `mkdir tarea`, `cd tarea` 

3.Inicializar el proyecto: 
`npm init` 

4.Intruducir los datos que se le van a solicitar como nombre del proyecto etc... 

5.Instalar Express: 
`npm install express --save` 

### PostgreSQL

PostgreSQL es un sistema de administración de bases de datos relacionales que proporciona una implementación del lenguaje de consulta SQL. Para instalar postgreSQL siga los siguientes pasos:
1.Abrir la terminal presionando las teclas Ctrl+Alt+T 

2.Instale el paquete de postgresql con el siguiente comando: `sudo apt install postgresql`

3.Cree un nuevo rol(usuario) con el siguiene comando: `sudo -u postgres createuser --interactive` y complete los datos que se le solicitan.

4. PostgreSQL siempre intentará conectar a un usuario con una base de datos con el mismo nombre, por lo que se debe de crear en caso de que no exista:
`sudo -u postgres createdb jean`

5. Por último, añadir el modulo node-postgres para poder trabajar con NodeJS: `npm install pg`

## Creación de la base de datos
La api va a consumir datos de una base de datos llamada estudiantes a la que se debe conectar el usuario, para ello se ejecutó la siguiente secuencia de comandos:

1.Entrar al sistema gestor de base de datos: `psql`

2.Crear la base de datos: `Create database estudiantes`

3.Conectarse a la base de datos:`\c estudiantes` 

4.Crear el esquema de la base de datos desde un script sql: `\i home/jean/desktop/t3-Hunt_Alvarez_Martinez/scripts/Estudiantes.sql`

**importante**:el script existe de manera local por lo que la ruta a ingresar varia segun la maquina

5.Puede verificar que la estructura se haya creado de manera correcta con: `\dt`

**Nota**:El script utilizado para la creación de la base de datos viene incluido en el repositorio en la ruta /t3-Hunt_Alvarez_Martinez/scripts/Estudiantes.sql

## Ejecución de pruebas
Para la inserción, lectura, modificación y eliminación de datos se utilizó la herramienta CURL. Para ello viene incluido un archivo `/t3-Hunt_Alvarez_Martinez/test.sh` con las pruebas solicitadas, dicho archivo es ejecutable por lo que puede ejecutar las pruebas con el comando `./test.sh` o puede ejecutarlas una por una copiándolas y pegándolas en la terminal

### Material de referencia
Puede hacer uso de los siguientes enlaces como material de apoyo adicional:

[Instalación nodeJS](https://www.geeksforgeeks.org/installation-of-node-js-on-linux/) 

[Instalación express](https://expressjs.com/es/starter/installing.html) 

[Instalación PostgreSQL](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-20-04-es)





