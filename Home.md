# Práctica 3 (Unidad 3) - Sistemas Operativo I

**Integrantes:**<br/>
* Yadira Nataly Merchan Cedillo
* Jimmy Antonio Alvarez Molina

**Resumen**<br/>
En este Wiki de repositorio se documenta una práctica de administración de sistemas en un entorno Linux, específicamente en Ubuntu. Se desarrolló un script en Bash que permite gestionar usuarios y grupos, así como obtener información relevante sobre ellos. Además, se realizó la transferencia de un archivo de logs a un servidor remoto, seguido de un filtrado de datos utilizando herramientas como awk. Finalmente, se generó un archivo CSV que se puede abrir en Excel, facilitando la visualización de la información. Esta práctica proporciona una comprensión práctica de la gestión de usuarios y grupos en sistemas Linux, así como de la manipulación de datos en archivos de texto.

**Abstract**<br/>
In this Repository's Wiki presents a system administration practice in a Linux environment, specifically on Ubuntu. A Bash script was developed to manage users and groups, as well as to obtain relevant information about them. Additionally, a log file was transferred to a remote server, followed by data filtering using tools like awk. Finally, a CSV file was generated that can be opened in Excel, facilitating the visualization of the information. This practice provides a practical understanding of user and group management in Linux systems, as well as data manipulation in text files.

***

# Introducción

La administración de sistemas es una disciplina esencial en el ámbito de la informática, especialmente en entornos basados en Linux. La capacidad de gestionar usuarios y grupos es fundamental para garantizar la seguridad y el control de acceso a los recursos del sistema. En este contexto, el uso de scripts en Bash se convierte en una herramienta poderosa que permite automatizar tareas repetitivas y simplificar la administración del sistema. Bash, que es un acrónimo de "Bourne Again SHell", es un intérprete de comandos que proporciona un entorno de línea de comandos para interactuar con el sistema operativo. A través de scripts en Bash, los administradores pueden ejecutar una serie de comandos de manera secuencial, lo que facilita la gestión de usuarios, la configuración del sistema y la manipulación de archivos.

Una de las herramientas más versátiles y potentes disponibles en el entorno Unix/Linux es awk. Esta herramienta de procesamiento de texto permite realizar análisis y transformaciones de datos de manera eficiente. awk es un lenguaje de programación diseñado para la manipulación de datos en archivos de texto, lo que lo convierte en una opción ideal para filtrar, formatear y extraer información relevante de grandes volúmenes de datos. Su capacidad para trabajar con patrones y expresiones regulares permite a los usuarios realizar tareas complejas de manera sencilla y concisa. En esta práctica, se utilizará awk para filtrar datos de un archivo de logs, extrayendo información única sobre usuarios, eventos y direcciones IP.

El objetivo de esta práctica es desarrollar un script en Bash que no solo gestione usuarios y grupos en un sistema Linux, sino que también integre la manipulación de datos utilizando awk. A través de un menú interactivo, el script permitirá a los usuarios listar, validar y obtener información sobre usuarios y grupos existentes. Además, se explorará la transferencia de archivos a un servidor remoto y la generación de informes en formato CSV, lo que facilitará la visualización de datos en herramientas como Microsoft Excel.

En resumen, esta práctica no solo proporciona una comprensión práctica de la gestión de usuarios y grupos en sistemas Linux, sino que también destaca la importancia de las herramientas de scripting y procesamiento de datos en la administración de sistemas. Al finalizar, se espera que los participantes adquieran habilidades valiosas que les permitan optimizar sus tareas administrativas y mejorar su eficiencia en el manejo de sistemas Linux.

***

## Objetivo General

* Desarrollar un script en Bash que permita gestionar usuarios y grupos en un sistema Linux, así como manipular y filtrar datos de archivos de logs, facilitando la administración y visualización de la información.

### Objetivos Específicos

* Implementar un menú interactivo en Bash que permita listar usuarios y grupos existentes en el sistema.
* Validar la existencia de usuarios y grupos antes de realizar operaciones sobre ellos.
* Transferir un archivo de logs a un servidor remoto utilizando SCP.
* Filtrar datos del archivo de logs para obtener información única sobre usuarios, eventos y direcciones IP.
* Generar un archivo CSV a partir de los datos filtrados, que sea compatible con Excel.

***

# Desarrollo

### Paso 1: Creamos el archivo del script
* Ya dentro de nuestra distribución de Ubuntu, abrimos el terminal y creamos un nuevo archivo _sh_:

```bash
sudo touch alvarez.sh
```



Una vez creado el archivo, entramos para editarlo ya sea con `nano` o con `vim`. En nuestro caso usamos `vim` para tener una gestión de los códigos y los comandos más detallada y profesional.

```bash
sudo vim alvarez.sh
```

### Paso 2: Escribimos el script en el archivo _sh_
Una vez dentro del archivo empezamos con la primera línea de inicio.

1. En la primera línea, indicamos que el script debe ejecutarse con el interpréte de **bash**:

```bash
#!/bin/bash
```

2. Sección para listar los usuarios:
En sección primera, pedimos al script que liste los usuarios que se encuentran dentro del sistema usando `cut` para extraer el primer campo del archivo:  `/etc/passwd`:
```bash
listar_usuarios() {
	echo "Usuarios existentes en el sistema de Ubuntu:"
	cut -d: -f1 /etc/passwd
}
```

3. Sección para listar los grupos:
En esta siguiente sección, listamos los grupos existentes en el sistema de CentOS de manera similiar que el anterior pero desde el archivo `etc/group`:
```bash
listar_grupos() {
	echo "Grupos existentes en el sistema de Ubuntu:"
	cut -d: -f1 /etc/group
}
```

4. Sección para listar los terminales existentes
Mostramos las terminales disponibles utilizando `who` y `awk` para extraer el primer, segundo y tercer campo.
```bash
listar_terminales() {
	echo "Terminales disponibles en el sistema:"
	who -T | awk '{print $1, $2, $3}' | sort | uniq
}
```

5. Sección para mostrar los grupos de un usuario
Aquí en esta sección pedimos el nombre de un usuario de tal manera que nos muestre los grupos a los que pertenece usando el comando `groups`:
```bash
grupos_de_usuario() {
	read -p "Ingrese el nombre del usuario: "  usuario
	if id "$usuario" &>/dev/null; then
		echo "Grupos a los que pertenece el usuario $usuario:"
		groups "$usuario"
	else
		echo "Error: el usuario '$usuario' no existe."
	fi
}
```
6. Sección para mostrar los usuarios de un grupo


***

# Conclusiones

La práctica realizada permitió adquirir habilidades en la administración de usuarios y grupos en un sistema Linux. El desarrollo del script en Bash demostró ser una herramienta efectiva para gestionar información de manera eficiente. Además, la transferencia de archivos y el filtrado de datos tilizando awk proporcionaron una comprensión más profunda de cómo manipular datos en archivos de texto. La generación de un archivo CSV compatible con Excel facilitó la visualización de la información, lo que es crucial para la toma de decisiones informadas en la administración de sistemas.

# Recomendaciones

* Continuar practicando la administración de sistemas en entornos Linux para fortalecer las habilidades adquiridas.
* Explorar otras herramientas y lenguajes de scripting que puedan complementar el uso de Bash, como Python o Perl.
* Implementar medidas de seguridad adicionales al gestionar usuarios y grupos, como la auditoría de accesos y la gestión de permisos.
* Realizar copias de seguridad periódicas de los archivos de logs y otros datos importantes para evitar la pérdida de información.

# Referencias Bibliográficas

* Linux Documentation Project. (n.d.). Bash Guide for Beginners. Retrieved from https://tldp.org/LDP/Bash-Beginners-Guide/html/
* GNU Operating System. (n.d.). awk - A Pattern Scanning and Processing Language. Retrieved from https://www.gnu.org/software/gawk/manual/gawk.html
* OpenSSH. (n.d.). SSH Secure Shell. Retrieved from https://www.openssh.com/
* Ubuntu Documentation. (n.d.). User Management. Retrieved from https://help.ubuntu.com/community/UserManagement






