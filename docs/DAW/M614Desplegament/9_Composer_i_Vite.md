# Bloc 9: Desplegar una aplicació amb Composer i Vite

Moltes aplicacions web combinen codi PHP amb recursos del navegador: JavaScript, CSS, imatges o tipus de lletra. Composer prepara les dependències de PHP; Vite prepara els recursos del frontend. El desplegament ha d’incloure el resultat de tots dos processos.

## 1. Composer: dependències de PHP

El manual de [Dinahosting sobre la instal·lació de Composer](https://dinahosting.com/ayuda/que-es-ya-como-instalo-composer-en-mi-hosting/) descriu també un àlies opcional per no escriure tota l’ordre. La ruta de PHP i la ubicació de `composer.phar` depenen del compte; no copiïs l’exemple de l’àlies sense adaptar-les. Desa el fitxer fora del directori públic i no exposis `composer.phar` a través del web.

Adapta la ruta de `composer.phar` a la ubicació real. Utilitza `composer install` i conserva `composer.lock`: així s’instal·len les versions fixades pel projecte. `--no-dev` omet dependències de desenvolupament en producció. Abans, comprova que la versió de PHP i les extensions disponibles al hosting compleixin els requisits del projecte. No executis `composer update` en el servidor de producció perquè pot canviar les versions resoltes.

## 2. Node.js i Vite

[Node.js](https://nodejs.org/) és un entorn que permet executar JavaScript fora del navegador. En un projecte web s’utilitza sovint per executar eines de desenvolupament i compilació. `npm` s’instal·la habitualment amb Node.js i gestiona els paquets descrits a `package.json`; `package-lock.json` fixa les versions concretes.

[Vite](https://vite.dev/) és una eina de desenvolupament i compilació del frontend. Durant el desenvolupament ofereix un servidor local ràpid. Per publicar, transforma els fitxers font en recursos optimitzats i preparats perquè els serveixi el servidor web. Amb la configuració habitual, el resultat es desa a `dist/`; en aplicacions PHP pot configurar-se perquè es generi a `public/build/`.

Node.js no és necessàriament el servidor que atendrà les peticions de la web. En un desplegament PHP tradicional, Vite s’executa durant la compilació i Apache o Nginx serveix després els fitxers generats. Si l’aplicació necessita un procés Node.js en producció, per exemple un servidor SSR, cal desplegar i mantenir també aquest procés; no n’hi ha prou amb copiar els fitxers estàtics.

## 3. Preparar i compilar el projecte

Des de l’arrel del projecte, instal·la les dependències JavaScript amb les versions del lockfile i genera el bundle de producció:

```bash
npm ci
npm run build
```

### `npm ci` o `npm install`?

Totes dues ordres instal·len les dependències declarades a `package.json`, però tenen usos diferents:

| Ordre | Comportament | Ús habitual |
| --- | --- | --- |
| `npm install` (`npm i`) | Instal·la dependències i pot actualitzar `package-lock.json` si cal resoldre o afegir paquets. | Desenvolupament: quan s’afegeix o s’actualitza una dependència. Després, revisa i versiona els canvis del lockfile. |
| `npm ci` | Fa una instal·lació neta exactament segons `package-lock.json`. Elimina abans `node_modules/` i falla si el lockfile no concorda amb `package.json`; no modifica el lockfile. | CI i desplegament, per obtenir una instal·lació reproduïble. |

Per tant, al desplegament fem `npm ci` i després `npm run build`. Si s’ha canviat `package.json`, primer s’ha de resoldre i versionar el lockfile en desenvolupament; `npm ci` no el corregeix. El script `build` ha d’estar definit a `package.json` i normalment executa `vite build`. Comprova la carpeta de sortida configurada al projecte abans de publicar-la.

Exemple simplificat de scripts a `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  }
}
```

En una aplicació PHP, la plantilla ha de carregar els fitxers generats i no les fonts de desenvolupament. Frameworks com Laravel poden utilitzar un manifest per relacionar els noms lògics dels recursos amb els fitxers compilats amb hash. Cal publicar tant el bundle com el manifest que l’aplicació espera.

## 4. Flux de desplegament

Un flux habitual és:

1. Desenvolupar i provar els canvis localment.
2. Actualitzar les dependències quan calgui i versionar `composer.json`, `composer.lock`, `package.json` i `package-lock.json`.
3. Crear una compilació de producció amb `npm ci` i `npm run build`.
4. Instal·lar les dependències PHP amb `composer install --no-dev --optimize-autoloader`.
5. Publicar el codi, `vendor/` i la carpeta de recursos generats al servidor, o executar-hi els passos de compilació si l’entorn ho permet.
6. Comprovar que el document root apunta a la carpeta pública de l’aplicació, que el manifest i els recursos hi són, i que les rutes dels recursos funcionen.

En un hosting compartit sense Node.js disponible o adequat per a la compilació, compila Vite en local o en CI i puja els fitxers resultants. No cal pujar `node_modules/`, que és gran i es pot regenerar. Si la carpeta compilada està inclosa a `.gitignore`, decideix el flux de publicació de manera explícita: puja-la com a artefacte de desplegament o ajusta el procés de CI. No forcis a Git fitxers generats sense comprovar què inclous.

## 5. Què cal tenir en compte en producció

- **Versions i lockfiles:** conserva `composer.lock` i `package-lock.json` al repositori perquè les instal·lacions siguin repetibles. Fes servir les versions de PHP i Node.js compatibles amb el projecte.
- **Configuració d’entorn:** secrets, credencials i fitxers `.env` són propis de cada entorn; no els incorporis al bundle ni al repositori públic.
- **Rutes dels recursos:** comprova el `base` de Vite, el domini o subdirectori de publicació i les referències que genera l’aplicació. Una compilació correcta amb rutes incorrectes pot produir errors 404 de CSS o JavaScript.
- **Fitxers públics:** publica només els recursos finals necessaris i el manifest requerit. Mantén les fonts, `node_modules/` i eines de desenvolupament fora del directori públic.
- **Permisos i dades:** l’usuari del servidor web necessita lectura dels fitxers; només directoris que l’aplicació hagi d’escriure, com ara memòria cau o pujades, han de tenir permisos d’escriptura.
- **Ordre del desplegament:** evita deixar el lloc en un estat parcial. Quan sigui possible, prepara els fitxers en una carpeta nova i canvia la versió activa només quan codi, dependències i recursos estiguin llestos.
- **Caché:** després de publicar, esborra o renova les memòries cau de l’aplicació si el framework les utilitza. Els noms amb hash dels bundles faciliten que el navegador rebi la versió nova.

## 6. Resum

Composer resol i instal·la dependències PHP. Node.js proporciona l’entorn per executar eines JavaScript, i Vite compila els recursos del frontend. Per desplegar, cal publicar el codi PHP amb les dependències adequades i el bundle de producció amb el manifest i les rutes correctes. El servidor web serveix la part pública; les eines de compilació no han de quedar exposades.

## 7. Automatitzar el desplegament amb un hook de Git

Aquest exemple amplia el hook `post-receive` del [bloc 8](8_Git_Hooks_Publicacio.md): quan rep un `push` a `main`, materialitza el codi, instal·la les dependències PHP i compila els recursos amb Vite. S'executa al servidor amb els permisos de l'usuari que rep el `push`.

Abans, crea el directori de destinació i comprova les rutes reals del repositori, del projecte i de `composer.phar`. El projecte ha de tenir `composer.json`, `composer.lock`, `package.json` i `package-lock.json`. Aquest exemple també pressuposa que el hosting té Node.js/npm disponibles per SSH. Si no, compila Vite localment o en CI i adapta el hook perquè publiqui el bundle ja generat.

El repositori ha de contenir `.env.example`, però no el `.env` real. Inclou `.env` al `.gitignore`. Si el hook no troba `.env` a la destinació, en farà una còpia de `.env.example` i avisarà que cal editar els valors de producció perquè l'aplicació funcioni. Les publicacions següents conservaran el `.env` existent i no el tornaran a copiar ni sobreescriure.

Desa aquest script a `hooks/post-receive` del repositori bare:

```sh
#!/bin/sh

# Atura el hook si una ordre de desplegament falla.
set -e

# Adapta aquestes rutes a l'estructura del compte.
REPO="$HOME/repositoris/projecte.git"
DEST="$HOME/www/projecte"
PHP_BIN="$HOME/.bin/php"
COMPOSER_PHAR="$HOME/composer.phar"

# post-receive rep una línia per cada branca o etiqueta actualitzada.
while read -r oldrev newrev refname
do
    # Només publiquem la branca main.
    if [ "$refname" = "refs/heads/main" ]; then

        # Crea la carpeta de publicació si encara no existeix.
        mkdir -p "$DEST"

        # Actualitza els fitxers segons el commit de main.
        git --git-dir="$REPO" \
            --work-tree="$DEST" \
            read-tree --reset -u main

        # Crea la configuració local a partir de la plantilla
        # només en el primer desplegament. No sobreescriguis
        # els valors privats en les publicacions següents.
        if [ ! -f "$DEST/.env" ]; then
            if [ ! -f "$DEST/.env.example" ]; then
                echo "No existeix $DEST/.env ni $DEST/.env.example; no es pot preparar la configuració." >&2
                exit 1
            fi
            cp "$DEST/.env.example" "$DEST/.env"
            chmod 600 "$DEST/.env"
            echo "S'ha creat $DEST/.env a partir de .env.example. Edita-hi els valors de producció perquè l'aplicació funcioni." >&2
        fi

        # Instal·la dependències PHP a partir de composer.lock.
        # El paràmetre disable_functions és la particularitat descrita
        # al punt 11 del bloc 8 per a l'entorn de Dinahosting.
        cd "$DEST"
        "$PHP_BIN" -d disable_functions= "$COMPOSER_PHAR" install --no-interaction

        # Instal·la les dependències JavaScript de manera reproduïble
        # i crea el bundle optimitzat de producció amb Vite.
        npm ci
        npm run build

        echo "Desplegament completat a $DEST"
    fi
done
```

Dona permís d'execució al hook:

```bash
chmod 700 "$HOME/repositoris/projecte.git/hooks/post-receive"
```

Quan el hook crea `.env` des de la plantilla, connecta't per SSH i edita els valors de producció. Per exemple:

```bash
cd "$HOME/www/projecte"
nano .env
chmod 600 .env
```

Introdueix-hi els valors de producció, com ara les credencials de la base de dades i les claus de l'aplicació. El `.env` no ha d'estar versionat ni dins de `public/`. La còpia de la plantilla no esborra els valors que falten ni genera secrets automàticament: cal completar-la abans que l'aplicació pugui funcionar correctament. El hook continua amb Composer i Vite després de crear-la; si cal tornar a executar aquestes ordres després d'editar la configuració, fes-ho des de la carpeta del projecte per SSH.

Després, publica amb:

```bash
git push web main
```

Si `npm ci` o `npm run build` no existeixen a l'allotjament, el hook fallarà i informarà de l'error al `push`. En aquest cas, genera el bundle en una màquina de compilació i publica la carpeta configurada per Vite, juntament amb el manifest. No treguis `set -e`: una compilació fallida no hauria d'acabar informant que el desplegament ha anat bé.

`read-tree --reset -u` pot deixar fitxers antics no seguits per Git a la destinació. Fes servir un directori dedicat i no hi desis pujades, secrets ni dades persistents. Per a una aplicació amb dades d'usuari, mantén aquestes dades fora de la carpeta que el hook actualitza.
