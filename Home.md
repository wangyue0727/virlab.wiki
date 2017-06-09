Steps to create a new instance (assuming that there are already some indexes in the system)

login to virlab.eecis.udel.edu
ssh youreceusername@virlab.eecis.udel.edu

change to user www
sudo -iu www

go to /var/www/html

clone a brandnew virlab

git clone https://github.com/Peilin-Yang/virlab.git

change the users group in conf/conf.php.

create a symbolink for the indexes.

ln -s /var/www/html/UDEXT17/index /var/www/html/virlab/index

sync users folder.
rsync -az /var/www/html/UDSummer17/users/0 /var/www/html/virlab/users/
rsync -az /var/www/html/UDSummer17/users/1 /var/www/html/virlab/users/
Write permission change.
chmod -R g+w /var/www/html/virlab