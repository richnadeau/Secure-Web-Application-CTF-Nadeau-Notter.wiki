This a guide for how we set up our Base Ubuntu image before configuring exploits.

After first boot up, we will want to update the server using `sudo apt update`.

After that is done. We can install apache and make sure it starts on start up.

`sudo apt install apache2`

`sudo systemctl start apache2`

`sudo systemctl enable apache2`

Next, we will install the MySQL server part of the base image.

`sudo apt install mysql-server`

Then we have to do secure installation to set the root password.

`sudo mysql_secure_installation`
