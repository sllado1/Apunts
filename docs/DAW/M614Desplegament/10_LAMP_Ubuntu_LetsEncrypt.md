# Bloc 10: Muntar un servidor LAMP a Ubuntu i activar HTTPS

En aquest bloc muntarem pas a pas un servidor web senzill en una màquina Ubuntu. Al final, Apache servirà una aplicació PHP, MySQL guardarà dades i el domini tindrà un certificat HTTPS de Let's Encrypt.

> **Abans de començar**
>
> Cal una màquina Ubuntu amb una adreça IP pública, un usuari amb permisos `sudo` i un domini o subdomini que puguem configurar. Per obtenir el certificat, el domini ha de resoldre cap a aquesta màquina i els ports 80 i 443 han de ser accessibles des d'Internet. Per a una pràctica, es pot fer servir una màquina virtual; per publicar a Internet, cal tenir en compte les actualitzacions, els permisos, les còpies de seguretat i la protecció del servidor.

## 1. Què vol dir LAMP?

LAMP és el nom d'una combinació de tecnologies habituals per servir aplicacions web:

| Lletra | Component | Quina feina fa? |
| --- | --- | --- |
| L | Linux | Sistema operatiu del servidor. En aquesta pràctica, Ubuntu. |
| A | Apache | Servidor web: rep peticions HTTP/HTTPS i envia pàgines i fitxers. |
| M | MySQL | Sistema gestor de bases de dades relacionals. Desa dades de l'aplicació. |
| P | PHP | Llenguatge que executa la lògica de l'aplicació al servidor. |

**phpMyAdmin no forma part de l'acrònim LAMP.** És una aplicació web opcional que permet administrar MySQL des del navegador. La farem servir per aprendre i inspeccionar la base de dades, però no és necessària perquè una aplicació PHP es connecti a MySQL.

El recorregut d'una petició dinàmica és:

```mermaid
flowchart LR
  B[Navegador] -->|HTTP o HTTPS| A[Apache]
  A --> P[PHP executa l'aplicació]
  P -->|consulta o actualitza| M[(MySQL)]
  M --> P --> A --> B
```

Apache i PHP processen la petició; MySQL desa i recupera les dades. phpMyAdmin és una eina d'administració que també arriba al navegador a través d'Apache i PHP.

## 2. Preparar Ubuntu i la xarxa

Connecta't per SSH i actualitza la llista de paquets i el sistema:

```bash
sudo apt update
sudo apt upgrade
```

Abans de continuar, comprova al proveïdor del servidor o a la configuració de la màquina virtual:

- Quina és la IP pública del servidor.
- Que els registres DNS `A` (IPv4) i, si s'utilitza, `AAAA` (IPv6) del domini apunten a aquest servidor.
- Que els ports TCP 80 i 443 estan permesos al tallafoc del proveïdor o de la xarxa.
- Que el port TCP 22 continua accessible per SSH abans d'activar UFW.

Si configures UFW al servidor, permet SSH, HTTP i HTTPS abans d'activar-lo. No activis el tallafoc sense una regla SSH o podries perdre l'accés remot:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

Obrir el port en UFW no substitueix les regles del proveïdor cloud: si n'hi ha, també cal permetre-hi els mateixos ports.

## 3. Instal·lar Apache i comprovar-lo

Instal·la Apache des dels repositoris d'Ubuntu:

```bash
sudo apt install apache2
sudo systemctl status apache2
```

`systemctl status` hauria d'indicar que el servei està actiu. Des del navegador, visita `http://IP_DEL_SERVIDOR`. La pàgina per defecte d'Apache confirma que el servidor respon per HTTP.

Apache desa la pàgina inicial a `/var/www/html`. Aquesta carpeta és el `DocumentRoot` per defecte: el directori des del qual Apache serveix els fitxers web. Més endavant configurarem un VirtualHost perquè un domini concret apunti a una carpeta pròpia.

## 4. Instal·lar MySQL i crear una base de dades

Instal·la el servidor MySQL:

```bash
sudo apt install mysql-server
sudo systemctl status mysql
```

En Ubuntu, l'administració local inicial es pot fer amb `sudo mysql`. Crea una base de dades i un usuari propi per a l'aplicació. No configuris l'aplicació perquè es connecti com a `root`:

```bash
sudo mysql
```

A la consola de MySQL, executa les ordres següents i substitueix la contrasenya per una de segura:

```sql
CREATE DATABASE webapp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'webapp_user'@'localhost' IDENTIFIED BY 'CANVIA_AQUESTA_CONTRASENYA';
GRANT ALL PRIVILEGES ON webapp.* TO 'webapp_user'@'localhost';
EXIT;
```

La base de dades `webapp` és l'espai de dades de l'aplicació. `webapp_user` només té permisos sobre aquesta base, no sobre totes les bases del servidor. Desa les dades de connexió en la configuració privada de l'aplicació (per exemple, el seu `.env`), mai en el codi públic.

Per a aquesta pràctica, podem fer que PHP es connecti a MySQL pel mateix servidor (`localhost`). No cal obrir el port de MySQL a Internet.

## 5. Instal·lar PHP i el connector MySQL

Instal·la PHP, el mòdul perquè Apache executi PHP i l'extensió perquè PHP parli amb MySQL:

```bash
sudo apt install php libapache2-mod-php php-mysql
```

Comprova la versió i reinicia Apache perquè carregui el mòdul:

```bash
php --version
sudo systemctl restart apache2
```

Per fer una comprovació breu, crea un fitxer PHP:

```bash
echo '<?php echo "PHP funciona"; ?>' | sudo tee /var/www/html/prova.php
```

En aquesta ordre, `echo` escriu el text del fitxer a la sortida estàndard (la terminal). La barra vertical `|` envia aquesta sortida com a entrada de l'ordre següent. `tee` rep el text, el mostra també per pantalla i el desa al fitxer indicat. Per tant, aquí `sudo` s'aplica a `tee`, que és el programa que obre i escriu `/var/www/html/prova.php`, una ruta que l'usuari normalment no pot modificar directament.

Una alternativa és la redirecció `>`:

```bash
echo 'Hola' > fitxer.txt
```

`>` envia la sortida d'una ordre a un fitxer, però qui obre el fitxer és el shell actual abans d'executar l'ordre. Per això, `sudo echo '...' > /var/www/html/prova.php` acostuma a fallar: `echo` s'executaria com a administrador, però la redirecció la faria el shell de l'usuari. En canvi, `sudo tee fitxer` executa `tee` amb permisos d'administrador i pot escriure-hi.

Les diferències pràctiques són:

| Forma | Què fa amb la sortida | Permisos i ús |
| --- | --- | --- |
| `ordre > fitxer` | Desa la sortida al fitxer i el crea o el buida abans d'escriure. | Redirecció gestionada pel shell; pràctica quan l'usuari ja té permís d'escriptura. |
| `ordre >> fitxer` | Afegeix la sortida al final del fitxer. | També la gestiona el shell; no substitueix els permisos necessaris. |
| `ordre | tee fitxer` | Desa la sortida al fitxer i també la mostra per pantalla. | `tee` s'executa amb els permisos de l'usuari actual. |
| `ordre | sudo tee fitxer` | Desa la sortida amb permisos elevats i la mostra per pantalla. | Útil per escriure fitxers protegits, perquè `sudo` s'aplica al programa que obre el fitxer. |

Per afegir text al final del fitxer amb `tee`, s'utilitza `-a` (per exemple, `ordre | tee -a fitxer`). Sense `-a`, `tee` sobreescriu el contingut anterior, igual que `>`. Per evitar que `tee` mostri també el text a la terminal, es pot redirigir la seva sortida a `/dev/null` (`ordre | sudo tee fitxer > /dev/null`). Per a aquest exemple curt no cal ocultar-la.

Visita `http://IP_DEL_SERVIDOR/prova.php`. Hauries de veure el missatge `PHP funciona`. Després elimina el fitxer de prova:

```bash
sudo rm /var/www/html/prova.php
```

No deixis fitxers de diagnòstic com `phpinfo()` publicats: poden revelar informació de configuració del servidor.

## 6. Configurar el domini amb un VirtualHost

Substitueix `exemple.cat` pel domini real. Crea una carpeta per al lloc i una carpeta `public` per als fitxers que es poden servir al navegador:

```bash
sudo mkdir -p /var/www/exemple.cat/public
sudo chown -R "$USER":www-data /var/www/exemple.cat
sudo find /var/www/exemple.cat -type d -exec chmod 2750 {} +
sudo find /var/www/exemple.cat -type f -exec chmod 0640 {} +
```

La primera ordre crea la carpeta i els directoris intermedis que faltin. La segona canvia el propietari de tot el projecte a l'usuari actual i el grup `www-data`, que és el grup del servidor web d'Ubuntu. Les dues ordres `find` recorren el projecte: `-type d` selecciona només directoris i `-type f` només fitxers. Amb `-exec ... {} +`, `find` executa `chmod` sobre els camins trobats; `{}` representa aquests camins i `+` els agrupa en una o més crides eficients.

`chmod` estableix els permisos. En `2750`, el primer dígit `2` activa **setgid** al directori; els dígits `750` estableixen els permisos habituals: el propietari pot llegir, escriure i entrar-hi (`7`), el grup pot llegir i entrar-hi (`5`), i la resta no hi té permisos (`0`). En directoris, «entrar» vol dir poder travessar-los i accedir als elements si també tenen els permisos necessaris. El bit setgid fa que els fitxers i subdirectoris nous heretin el grup del directori pare (`www-data` aquí), en lloc del grup principal de l'usuari que els crea. Això ajuda Apache a llegir els fitxers nous sempre que els seus permisos de grup també ho permetin.

En `0640`, el `0` inicial indica que no s'activa cap bit especial; `640` vol dir que el propietari pot llegir i escriure (`6`), el grup només pot llegir (`4`) i la resta no té permisos (`0`). No donem permís d'execució als fitxers normals.

Per veure el setgid amb `ls -l`, consulta el directori mateix amb `-d`:

```bash
ls -ld /var/www/exemple.cat /var/www/exemple.cat/public
```

La cadena de permisos d'un directori amb setgid s'assembla a `drwxr-s---`. La `s` minúscula ocupa la posició d'execució del grup: indica que el grup té permís d'entrada (`x`) i que setgid està activat. Si hi veiessis una `S` majúscula (`drwxr-S---`), setgid estaria activat però faltaria el permís d'entrada del grup; aquest directori no seria travessable pels membres del grup. Sense setgid, en aquesta posició hi hauria `x` o `-`, per exemple `drwxr-x---`.

Per a una aplicació real, ajusta propietari i permisos segons el flux de desplegament i les necessitats d'escriptura. No donis permisos d'escriptura globals (`777`). El servidor web només necessita llegir el codi; dona escriptura a Apache només en directoris concrets que l'aplicació necessiti, com ara pujades de documents o imatges.

Crea un fitxer HTML per provar el domini:

```bash
echo '<h1>El meu lloc funciona</h1>' | sudo tee /var/www/exemple.cat/public/index.html
```

Crea el VirtualHost d'Apache:

```bash
sudo nano /etc/apache2/sites-available/exemple.cat.conf
```

Introdueix aquesta configuració, canviant el domini:

```apache
<VirtualHost *:80>
    ServerName exemple.cat
    ServerAlias www.exemple.cat
    DocumentRoot /var/www/exemple.cat/public

    <Directory /var/www/exemple.cat/public>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/exemple.cat-error.log
    CustomLog ${APACHE_LOG_DIR}/exemple.cat-access.log combined
</VirtualHost>
```

### Llegim el VirtualHost

Un VirtualHost és un bloc de configuració que indica a Apache com respondre per a un lloc web. En aquest cas defineix la versió HTTP del lloc, que escolta al port 80:

- **`<VirtualHost *:80>`** obre el bloc per a les peticions que arriben al port 80. `*` vol dir que Apache accepta peticions adreçades a qualsevol de les seves interfícies de xarxa. `</VirtualHost>` tanca el bloc.
- **`ServerName exemple.cat`** defineix el nom de domini principal que ha de coincidir amb la petició del navegador.
- **`ServerAlias www.exemple.cat`** afegeix un altre nom que servirà el mateix lloc. El DNS de `www.exemple.cat` també ha d'apuntar al servidor.
- **`DocumentRoot /var/www/exemple.cat/public`** és la carpeta que Apache exposa com a arrel del lloc. Per exemple, una petició a `/imatge.png` busca el fitxer `public/imatge.png`. Per això s'hi posa `public`, i no l'arrel sencera del projecte, que pot contenir codi o configuració privada.
- **`<Directory ...>`** aplica regles a aquesta carpeta del sistema de fitxers. El camí ha de coincidir amb el `DocumentRoot`.
- **`AllowOverride All`** permet que fitxers `.htaccess` dins d'aquesta carpeta defineixin algunes regles d'Apache. És útil amb aplicacions que necessiten reescriptura d'URL, però si no es fan servir `.htaccess`, es pot desactivar (`AllowOverride None`).
- **`Require all granted`** permet que les peticions web accedeixin als fitxers d'aquest directori, sempre respectant també els permisos de Linux.
- **`ErrorLog`** indica on Apache desa els errors d'aquest lloc. **`CustomLog`** indica on desa el registre de peticions i respostes. `${APACHE_LOG_DIR}` és una variable definida per la configuració d'Ubuntu; normalment apunta a `/var/log/apache2`.

Quan arriba una petició, Apache mira el port i el nom de domini per seleccionar el VirtualHost corresponent. Si no troba cap coincidència, pot respondre el primer lloc habilitat com a predeterminat. Per això cal activar la configuració, comprovar-ne la sintaxi i recarregar Apache.

En aquest punt només hem configurat HTTP, al port 80. Més endavant, quan Certbot instal·li el certificat, afegirà o modificarà la configuració perquè Apache també pugui servir aquest mateix domini per HTTPS, al port 443.

Activa el lloc, comprova la sintaxi i recarrega Apache:

```bash
sudo a2ensite exemple.cat.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

`Syntax OK` vol dir que Apache ha pogut llegir la configuració. Quan el DNS ja apunti al servidor, `http://exemple.cat` hauria de mostrar la pàgina de prova. `ServerName` indica el domini principal; `DocumentRoot` indica quina carpeta se serveix.

## 7. Instal·lar phpMyAdmin (opcional)

phpMyAdmin permet administrar MySQL des d'una interfície web. Com que aquesta interfície és accessible des del web, és una superfície d'atac addicional. Per a un servidor exposat a Internet, és més segur administrar la base per SSH o fer que phpMyAdmin sigui accessible només des d'una VPN o des d'IPs autoritzades. No utilitzis l'usuari `root` per a les tasques habituals.

Instal·la el paquet d'Ubuntu:

```bash
sudo apt install phpmyadmin
```

Durant la configuració interactiva:

1. A la selecció del servidor web, marca **apache2** amb la barra espaiadora i confirma amb Enter. El focus no sempre queda marcat automàticament.
2. Quan pregunti si es vol configurar la base de dades amb `dbconfig-common`, tria que sí i segueix les indicacions.
3. Si no s'ha seleccionat Apache o més endavant obtens un 404 a `/phpmyadmin`, pots repetir la configuració amb `sudo dpkg-reconfigure phpmyadmin`.

Recarrega Apache i obre `http://exemple.cat/phpmyadmin`. Inicia sessió amb l'usuari de MySQL que has creat (`webapp_user`) i la seva contrasenya. Si la configuració del paquet demana un usuari de manteniment de phpMyAdmin, aquest és diferent de l'usuari de l'aplicació.

Per restringir l'accés a phpMyAdmin a una IP concreta, revisa la configuració d'Apache que proporciona el paquet i permet només l'adreça autoritzada. No assumeixis que una URL difícil d'endevinar protegeix aquesta interfície. Un cop feta la pràctica, considera desinstal·lar-la si no és necessària.

## 8. Activar HTTPS amb Let's Encrypt i Certbot

### Què és un certificat?

Un certificat TLS és una credencial digital que vincula un nom de domini (com `exemple.cat`) amb una clau pública i identifica l'autoritat que l'ha emès. El servidor conserva també una **clau privada** corresponent, que ha de mantenir secreta i llegible només pels serveis i usuaris autoritzats. La clau privada no s'envia al navegador.

Quan el navegador obre una connexió HTTPS, Apache presenta el certificat. El navegador comprova que el nom del lloc coincideixi amb el certificat, que aquest sigui vigent i que l'autoritat emissora sigui de confiança. Amb aquesta comprovació feta, navegador i servidor negocien el xifrat de la connexió. Això protegeix les dades mentre viatgen i ajuda a detectar modificacions durant el trajecte. El cadenat del navegador **no** garanteix que el lloc sigui honest o que l'aplicació no tingui errors: indica que la connexió està protegida i que el certificat correspon al domini visitat.

Let's Encrypt és una autoritat de certificació que emet certificats TLS gratuïts. Abans d'emetre'n un, ha de comprovar que controlem el domini. **Certbot** és un client que fa aquesta validació, obté el certificat i pot configurar Apache. En la validació habitual per HTTP, Let's Encrypt comprova que el servidor que respon pel domini pot servir el repte a través del port 80.

Abans de demanar el certificat, comprova que:

- `exemple.cat` (i `www.exemple.cat`, si el faràs servir) resolen a la IP pública correcta.
- Apache respon per HTTP al domini.
- Els ports TCP 80 i 443 estan oberts tant al servidor com al proveïdor de xarxa.
- El rellotge del servidor està sincronitzat.

Instal·la Certbot i el connector d'Apache seguint el mètode Snap recomanat pel projecte Certbot:

```bash
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/local/bin/certbot
```

Demana el certificat i deixa que Certbot configuri Apache. Indica només els noms que realment apunten al servidor:

```bash
sudo certbot --apache -d exemple.cat -d www.exemple.cat
```

Certbot demanarà una adreça de correu, els termes del servei i si es vol redirigir HTTP a HTTPS. Per una web pública, la redirecció a HTTPS és l'opció habitual. Després prova `https://exemple.cat` al navegador.

En configurar Apache, Certbot habilita un VirtualHost per al port 443 amb les directives TLS i les rutes dels fitxers del certificat i de la clau privada. També pot afegir al VirtualHost del port 80 la redirecció cap a HTTPS. Així, qui entra a `http://exemple.cat` acaba a `https://exemple.cat`. Pots veure els certificats que Certbot gestiona amb:

```bash
sudo certbot certificates
```

No publiquis ni copiïs la clau privada del certificat a Git, a la carpeta `public` o a cap lloc accessible des del navegador. Deixa que Certbot i Apache gestionin els fitxers protegits.

Comprova que la renovació automàtica funcionarà:

```bash
sudo certbot renew --dry-run
```

Els certificats Let's Encrypt tenen una vigència limitada; cal que la renovació automàtica funcioni. La instal·lació de Certbot configura un temporitzador per intentar renovar-los abans que vencin. `renew --dry-run` simula la renovació i ajuda a comprovar que el procés automàtic podrà completar-se. No n'hi ha prou amb obtenir un certificat una vegada. Si el domini o la IP canvien, revisa DNS i la configuració abans de renovar.

## 9. Comprovar els serveis i trobar errors

```bash
sudo systemctl status apache2
sudo systemctl status mysql
sudo apache2ctl configtest
sudo ufw status
```

Algunes pistes per començar a diagnosticar:

| Símptoma | Primeres comprovacions |
| --- | --- |
| No es carrega ni la pàgina per IP | Estat d'Apache, IP pública i regles de xarxa per al port 80. |
| La IP funciona però el domini no | Registres DNS `A`/`AAAA` i `ServerName` del VirtualHost. |
| La pàgina HTML funciona però PHP es descarrega o es mostra com a text | Paquets PHP, mòdul d'Apache i reinici del servei. |
| L'aplicació no es connecta a MySQL | Nom de la base, usuari, contrasenya, host i permisos d'aquest usuari. |
| Certbot no valida el domini | DNS, VirtualHost, port 80 accessible des d'Internet i noms sol·licitats. |
| Apache no arrenca després d'un canvi | Executa `sudo apache2ctl configtest` i consulta `/var/log/apache2/error.log`. |

## 10. Resum del recorregut

1. Linux és el sistema operatiu que allotja els serveis.
2. Apache rep peticions web i selecciona el lloc mitjançant un VirtualHost.
3. PHP executa el codi de l'aplicació i el connector `php-mysql` li permet parlar amb MySQL.
4. MySQL desa les dades; l'aplicació es connecta amb un usuari propi i permisos limitats.
5. phpMyAdmin és una eina opcional per administrar MySQL des del navegador i cal restringir-ne l'accés.
6. DNS envia el domini al servidor; Certbot obté i configura el certificat perquè la web funcioni amb HTTPS.

### Documentació de referència

- [Ubuntu Server: instal·lar Apache](https://ubuntu.com/server/docs/how-to/web-services/install-apache2/)
- [Ubuntu Server: instal·lar PHP i connectar-lo amb MySQL](https://ubuntu.com/server/docs/how-to/web-services/install-php/)
- [Ubuntu Server: instal·lar MySQL](https://ubuntu.com/server/docs/how-to/databases/install-mysql/)
- [Certbot: instruccions per a Ubuntu i Apache](https://certbot.eff.org/instructions?os=snap&tab=standard&ws=apache)
- [Ubuntu Community Help Wiki: phpMyAdmin](https://help.ubuntu.com/community/phpMyAdmin)
