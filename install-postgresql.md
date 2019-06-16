# # install postgresql
ubuntu@ip-172-31-23-0:~$  sudo apt-get install postgresql
para verificar si esta instalado
ubuntu@ip-172-31-23-0:~$ psql -V 
 
 
## crear un usuario
ubuntu@ip-172-31-23-0:~$ sudo   -u postgres psql
psql (9.5.17)
Type "help" for help.

ubuntu@ip-172-31-23-0:~$ sudo   -u postgres psql
psql (9.5.17)
Type "help" for help.

postgres=# CREATE USER admin PASSWORD '123';
CREATE ROLE
postgres=# ALTER ROLE admin WITH SUPERUSER;
ALTER ROLE
postgres=# \du
postgres=#
postgres=# \q
# ahora configuramos nuestro eschucha del psq
abrimos el archivo 
ubuntu@ip-172-31-23-0:~$ sudo nano /etc/postgresql/9.5/main/pg_hba.conf
#luego modificamos esa linea de ipv4
host    all             all             127.0.0.1/32            md5
debe quedar asi
host    all             all             0.0.0.0/0               md5
control O para guardar 
y control x para salir del editor nano

# buscar la linea listening 

#------------------------------------------------------------------------------
# CONNECTIONS AND AUTHENTICATION
#------------------------------------------------------------------------------

# - Connection Settings -

#listen_addresses = 'localhost'         # what IP address(es) to listen on;

debe quedar asi 

 listen_addresses = '*'                  # what IP address(es) to listen on;
control o para guardar y control x para salir
reiniciar el servidor psq
sudo service postgresql restart
luego usar un cliente para probar 



