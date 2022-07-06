# Welcome to the mywiki wiki!
### My SAP ABAP learning journey | How to get Certification SAP | Got passing grade 85% | Become a real SAP Developer

### How to install wikipedia on docker
1. Install docker
2. Run command "docker run --name some-mediawiki -p 8080:80 -d mediawiki" or "docker run --name some-mediawiki -d mediawiki"
3. Complete your installation and get the "localSettings.php"
4. Copy and paste "localSettings.php" into container (mediawiki) using this command "docker cp c:\path\localSettings.php container-name:/var/www/html/
5. At last enter your wiki

### Noted
* 1. some-mediawiki must your rename first like user-mediawiki
* 1. try using sqlite (recommended)

### Reference
[mediawiki doc](https://hub.docker.com/_/mediawiki)


