* composer create-project --prefer-dist laravel/laravel blog
* instalar la dependencia mb string 
` ubuntu@ip-172-31-23-0:~$ sudo apt-get install php7.0-mbstring`
ls 
eliminar  la carpeta
`ubuntu@ip-172-31-23-0:~$ rm -r blog/`
luego yes
isntallar dependencia xm pero nos sale con dom
`ubuntu@ip-172-31-23-0:~$ sudo  apt-get install php7.0-dom`
instalar dependencia zip
`ubuntu@ip-172-31-23-0:~$ sudo  apt-get install php7.0-zip`
php artisan serve --host=0.0.0.0 --port=8000