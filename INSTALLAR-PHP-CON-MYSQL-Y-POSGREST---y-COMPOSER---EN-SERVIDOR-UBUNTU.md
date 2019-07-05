`conectar se por ssh `
`sudo apt-get update `
`sudo apt-get upgrade`
`ubuntu@ip-172-31-23-0:~$ sudo apt-get install php7.0 php7.0-mysql php7.0-pgsql`
`luego isntallar composer`
`php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`
`php -r "if (hash_file('sha384', 'composer-setup.php') === '48e3236262b34d30969dca3c37281b3b4bbe3221bda826ac6a9a62d6444cdb0dcd0615698a5cbe587c3f0fe57a54d8f5') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"`
`php composer-setup.php`
`php -r "unlink('composer-setup.php');"`
 `ahi podemos compiar los codigos https://getcomposer.org/download/`

`hacer globalmentes el composer `
`ubuntu@ip-172-31-23-0:~$ sudo mv composer.phar /usr/local/bin/composer`
`para verificar ejecutamos`
`ubuntu@ip-172-31-23-0:~$ composer`
   `______`
  `/ ____/___  ____ ___  ____  ____  ________  _____`
 `/ /   / __ \/ __ `__ \/ __ \/ __ \/ ___/ _ \/ ___/`
`/ /___/ /_/ / / / / / / /_/ / /_/ (__  )  __/ /`
`\____/\____/_/ /_/ /_/ .___/\____/____/\___/_/`
