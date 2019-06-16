# instalacion de nginx
ubuntu@ip-172-31-23-0:~$sudo apt-get update
ubuntu@ip-172-31-23-0:~$sudo apt-get upgrade
ubuntu@ip-172-31-23-0:~$ sudo apt-get install nginx
# instalacion de mysql
ubuntu@ip-172-31-23-0:~$sudo apt-get install mysql-server-5.7 
 confirmar con y
 
password para el root :sistemas2
# como conectarse a mysql 
ubuntu@ip-172-31-23-0:~$ mysql -u root -p
# # c rear un usuario en mysql 
mysql>CREATE USER 'admin'@'%' IDENTIFIED BY '123';
agregar privilegios al usuario creado 
mysql>GRANT ALL PRIVILEGES ON *.* TO 'admin'@'%';
# # guardar usuario creado
mysql> FLUSH PRIVILEGES;
mysql>exit
ahora nos conectamos con el usuario creado
ubuntu@ip-172-31-23-0:~$ mysql -u admin -p
enter password: 123
mysql> exit
perfecto listo 
# # conectarse de manera remota 
ubuntu@ip-172-31-23-0:~$ sudo nano  /etc/mysql/mysql.conf.d/mysql.cnf
luego reiniciar el servidor mysql
ubuntu@ip-172-31-23-0:~$ sudo service mysql restart
luego probar en el mysql workbeanch con usuario admin pass 123 y la ip del la instancia
# # install postgresql
ubuntu@ip-172-31-23-0:~$  sudo apt-get install postgresql
para verificar si esta instalado
ubuntu@ip-172-31-23-0:~$ psql


