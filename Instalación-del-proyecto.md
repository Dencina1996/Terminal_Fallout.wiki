# Instalación

1. Descargamos el fichero de la última release.
2. Una vez descargado, lo extraemos en la carpeta de nuestro servidor PHP:
   * **Linux**: /var/www/html
   * **Windows (XAMPP)**: /C:/xampp/htdocs
3. En linux desde terminal en la carpeta hacemos estas dos comandos para dar permisos de escritura a records.txt:
* sudo chown www-data txt/recordsEasy.txt
* sudo chown www-data txt/recordsNormal.txt
* sudo chown www-data txt/recordsHard.txt
* sudo chmod 775 txt/recordsEasy.txt
* sudo chmod 775 txt/recordsNormal.txt
* sudo chmod 775 txt/recordsHard.txt
4. Abrimos un navegador y accedemos a la dirección de nuestro servidor PHP junto con la carpeta **Terminal_Fallout**.  
**Ejemplo**: localhost/Terminal_Fallout

# Método rápido

1. Descargamos el fichero de la última release.
2. Abrimos una terminal en nuestro sistema y ejecutamos el siguiente comando: 
**php -S localhost:8000** 
3. Abrimos un navegador web y accedemos a la dirección que el servidor web que hemos ejecutado.