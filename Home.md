# ISCD website

This github repository is mainly used as a backup for the custom theme powering the [iscd.upmc.fr](http://iscd.upmc.fr) website, but also provides usage instruction about the website usage for administrators, news system, further theme development... etc.

## Backup

The servers hosting the ISCD website are located at the IP adress **134.157.15.2**, on MeSU infrastructure.

Access to this server is possible via the virtual machine software installed on the servers ([proxmox](https://134.157.137.252:8006)), or by a ssh connection, as the user **icsadm**

In case of something (bad) happening on the servers, a wordpress update, or a reinstallation on another machine, this theme should be restored as follows.


#### 1 - Theme restoration
```
ssh icsadm@134.157.15.2
sudo -i
cd /var/www/html/wp-content/themes/
git clone https://github.com/ISCDtoolbox/wordpress.git ISCD
```

From the [admin panel](http://iscd.upmc.fr/wp-admin), navigate to _Appareance -> Themes_, and activate the newly available theme which should be called **ISCD**.


#### 2 - Theme recustomization

From the [admin panel](http://iscd.upmc.fr/wp-admin), navigate to _Appareance -> Customize_ and reset the site title (ISCD) as well as the header image, currently set to [http://iscd.upmc.fr/wp/wp-content/uploads/2016/11/header-1.png](http://iscd.upmc.fr/wp/wp-content/uploads/2016/11/header-1.png).

The behaviour should be back to normal

#### 3 - Content (pages and news) restoration

The file "iscd.backup.xml" contains a backup of the website pages. It can be re-imported if the wordpress installation has been corrupted on a new wordpress installation, by navigating to _Tools -> Import_ and choosing the wordpress importer.

#### 4 - Media restoration

A backup of the media present on the website exist in the ISCD synology file station (Projets -> Wordpress).
To restore this data to the wordpress installation, simply copy (scp) the full folder to /var/www/html/wp-content/ and rename the transfered folder as **uploads**.
