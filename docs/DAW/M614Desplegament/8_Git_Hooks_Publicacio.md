# Publicar amb Git Hooks

En aquesta guia seguirem el procés d’una aplicació web que es publica al servidor quan hi fem `git push`. Ho farem amb un **repositori bare** al servidor i un hook anomenat `post-receive`.

> **Idea clau**
> Git rep i desa les versions; el hook executa un script després de rebre un `push`; Apache serveix els fitxers que el script ha publicat.

Les comandes i rutes són exemples pedagògics. Cal substituir l’usuari, el servidor i les carpetes pels valors reals de l’allotjament. Aquestes instruccions expliquen una pràctica: no són ordres per executar en un servidor sense adaptar-les.

## 1. El recorregut abans de tocar les comandes

En una publicació manual, una persona copia fitxers al servidor. Amb aquest mètode, envia els commits a un repositori remot i un script actualitza la carpeta publicada.

![Flux de publicació amb Git Hooks: el push arriba a un repositori bare i el hook publica la branca a l'entorn corresponent](images/hooks/git_hooks_publicacio.svg)

Hi intervenen quatre peces:

| Peça | Funció |
| --- | --- |
| **Repositori local** | Conté el projecte i els commits que volem publicar. |
| **Repositori bare remot** | Guarda les dades de Git al servidor. No té una carpeta de treball amb els fitxers llestos per servir. |
| **Hook `post-receive`** | Script que Git executa després d’acceptar les referències rebudes amb un `push`. |
| **Carpeta publicada** | Conté els fitxers que Apache serveix, o bé el punt d’entrada que apunta a aquests fitxers. |

El repositori bare i la carpeta publicada tenen finalitats diferents. El primer desa l’historial de Git; la segona conté els fitxers visibles al web.

## 2. Crear el repositori bare al servidor

Connecta’t per SSH. En l’exemple, `usuari` i `servidor` són valors de mostra:

```bash
ssh usuari@servidor
```

Crea un directori per als repositoris i inicialitza’n un de bare:

```bash
mkdir -p "$HOME/repositoris/projecte.git"
git init --bare "$HOME/repositoris/projecte.git"
```

Un repositori **bare** es crea amb `git init --bare`. No té una còpia dels fitxers preparada per editar: desa els objectes, les branques i les etiquetes de Git. Això el fa adequat com a destinació d’un `push`.

La terminació `.git` és una convenció útil per reconèixer el repositori remot. Desa el camí complet que has creat; el necessitaràs per configurar el remot local.

## 3. Connectar-hi el projecte local (Terminal de Visual Studio Code)

Des de la carpeta del projecte, afegeix un remot, segurament ja tens l'origin que connecta amb Github, ara n'has de fer un altre. La forma general és `usuari@servidor:ruta`:

```bash
git remote add web usuari@servidor:/ruta/completa/repositoris/projecte.git
git remote -v
```
!!! warning "Ruta completa"
    La ruta ha de permetre arribar al directori amb l'usuari de ssh. Un exemple seria `dawcendrassos@dawcendrassos.cat:~/repositoris/p3.git` Perquè la ruta comença a la carpeta de l'usuari, si es poses `dawcendrassos@dawcendrassos.cat:/repositoris/p3.git` voldia dir que la carpeta repositoris es troba a l'arrel del linux i no és veritat

Si el projecte ja té commits i la branca principal es diu `main`, envia-la així:

```bash
git push -u web main
```

`-u` configura el seguiment de la branca remota perquè, més endavant, sovint n’hi hagi prou amb `git push`. Si encara no has creat cap commit, primer registra els fitxers amb `git add` i `git commit`.

Abans de configurar cap hook, aquest `push` només desa els commits al repositori bare. Encara no actualitza la web.

## 4. Què és un hook de Git?

Un **hook** és un programa que Git executa en un moment concret d’una operació. Els hooks del servidor són al directori `hooks` del repositori bare. Git hi crea fitxers d’exemple amb el sufix `.sample`; aquests exemples no s’executen automàticament.

Farem servir `post-receive`:

- `post` vol dir que s’executa **després** de l’operació.
- `receive` fa referència a la recepció de referències enviades pel client.
- s’executa quan el servidor ja ha acceptat el `push`.

Entra al directori dels hooks:

```bash
cd "$HOME/repositoris/projecte.git/hooks"
ls -l
```![Ruta del fitxer hooks al servidor](ruta_hooks.png)


El hook que crearem s’ha d’anomenar exactament `post-receive`, sense `.sample`, i ha de tenir permís d’execució. El permís `700` permet que l’usuari propietari el llegeixi, l’editi i l’executi.

```bash
touch post-receive
chmod 700 post-receive
```

## 5. Primera versió: publicar sempre `main`

Un hook `post-receive` rep per l’entrada estàndard una línia per cada referència actualitzada. Cada línia conté tres camps separats per espais:

| Camp | Què vol dir? |
| --- | --- |
| `oldrev` | Identificador del commit anterior de la referència. |
| `newrev` | Identificador del commit nou. |
| `ref` | Nom complet de la referència, per exemple `refs/heads/main`. |

En una primera demostració podem fer que cada `push` desplegui `main` a la carpeta del lloc web:

```sh
#!/bin/sh

git -c core.bare=false \
    --git-dir="$HOME/repositoris/p3.git" \
    --work-tree="$HOME/p3dev" \
    read-tree --reset -u main

```

Cal adaptar les dues rutes. `--git-dir` indica on hi ha el repositori bare, i `--work-tree` on volem materialitzar els fitxers. `read-tree --reset -u main` prepara l’índex amb el contingut de `main` i actualitza la carpeta de treball. No canvia la branca `HEAD` del repositori bare.

Desa el contingut al fitxer `post-receive` i comprova que sigui executable:

```bash
ls "$HOME/repositoris/projecte.git/hooks/post-receive*"
```
Si l'usuari que es connecta per ssh no té permisos total se li han de donar.
```bash
chmod 700 "$HOME/repositoris/projecte.git/hooks/post-receive"
```

**Límit d’aquesta primera versió:** desplega `main` després de qualsevol `push`, fins i tot si el que s’ha enviat és una altra branca. Per això, no és adequada quan volem separar producció i proves. La següent versió identifica les branques rebudes.

Comprova si s'script funciona
```bash
bash "$HOME/repositoris/p3.git/hooks/post-receive"
```

Fes el desplegament amb el push (push al remot)

```bash
push web main
```

## 6. Triar l’entorn segons la branca

Suposem que volem aquesta regla:

| Branca rebuda | Destinació |
| --- | --- |
| `main` | Producció: `$HOME/www` |
| `develop` | Proves: `$HOME/staging` |
| Qualsevol altra branca | No es publica. |

Crea prèviament les carpetes de destinació i assegura’t que l’usuari que executa el hook hi pot escriure:

```bash
mkdir -p "$HOME/www" "$HOME/staging"
```

Ara substitueix el contingut de `post-receive` per aquest script:

```sh
#!/bin/sh

# Finalitza l'execució del script si una ordre falla,
# excepte en contextos de control com les condicions dels if.
set -e

# Ruta del repositori bare que rep els canvis.
REPO="$HOME/repositoris/p3.git"

# Ruta del directori públic on es desplegarà el projecte.
DEST="$HOME/www/p3"

# post-receive rep per l'entrada estàndard una línia
# per cada referència actualitzada pel push. Cada línia
# conté oldrev, newrev i refname, separats per espais.
# read assigna aquests tres camps a les variables; -r
# evita que interpreti les barres inverses com escapes.
# El while torna a executar read per processar cada línia
# i s'acaba quan ja no queda més entrada per llegir.
while read -r oldrev newrev refname
do
    # Comprova si la referència actualitzada és la branca main.
    # Només es desplegaran els canvis d'aquesta branca.
    if [ "$refname" = "refs/heads/main" ]; then

        # Comprova si la branca main existeix al repositori.
        # --git-dir: indica la ubicació del repositori bare.
        # show-ref: consulta les referències del repositori.
        # --verify: exigeix una coincidència exacta.
        # --quiet: evita mostrar informació per pantalla.
        # !: nega el resultat de l'ordre.
        if ! git --git-dir="$REPO" show-ref \
            --verify --quiet refs/heads/main; then

            # Si la branca main no existeix, per exemple perquè
            # s'ha eliminat, passa a la següent iteració.
            continue
        fi

        # Crea el directori de destinació si no existeix.
        # -p: crea els directoris intermedis necessaris
        # i no genera un error si el directori ja existeix.
        mkdir -p "$DEST"

        # Desplega els fitxers de la branca main.
        # --git-dir: indica on es troba el repositori bare.
        # --work-tree: estableix el directori de treball extern.
        # read-tree: carrega l'arbre de fitxers a l'índex.
        # --reset: reinicialitza l'índex segons l'arbre indicat.
        # -u: actualitza també els fitxers del directori de treball.
        # main: branca que es vol desplegar.
        git --git-dir="$REPO" \
            --work-tree="$DEST" \
            read-tree --reset -u main

        # Mostra un missatge de confirmació del desplegament.
        # Aquest missatge també és visible al client
        # que ha executat el git push.
        echo "Desplegament completat a $DEST"

    # Finalitza la condició que comprova la branca.
    fi

# Finalitza el bucle que processa les referències actualitzades.
done
```

Desa’l i assegura’t que conserva el permís d’execució:

```bash
chmod +x "$HOME/repositoris/projecte.git/hooks/post-receive"
```

### Llegim el script per parts

1. **L’entrada del hook i el `while`.** Després d’acceptar un `push`, Git executa `post-receive` i li envia per l’entrada estàndard una línia per cada referència actualitzada. Una referència pot ser una branca o una etiqueta. Per exemple, si el `push` actualitza dues branques, el hook rep dues línies.

   A cada passada, `read -r oldrev newrev refname` llegeix una línia i reparteix els seus tres camps: el valor antic, el nou i el nom complet de la referència. El `while` és necessari perquè el hook processi totes les línies, no només la primera. Quan `read` arriba al final de l’entrada, retorna un codi que fa acabar el bucle. L’opció `-r` evita interpretar les barres inverses; com que Git separa els camps amb espais, `read` els assigna a les tres variables en aquest ordre.

2. **`oldrev`, `newrev` i `refname`.** Git proporciona aquests tres valors per a cada actualització (branca). Aquest script només consulta `refname` per decidir què publicar. `oldrev` i `newrev` es llegeixen perquè formen part de cada línia, però aquí no s’utilitzen.
3. **La condició sobre `refname`.** El script continua només quan el nom és exactament `refs/heads/main`. Per tant, les actualitzacions d’altres branques o etiquetes no despleguen res.
4. **La comprovació amb `show-ref`.** Verifica que `main` encara existeix al repositori. Si no hi és, `continue` salta la resta d’aquesta passada i el `while` llegeix la referència següent.
5. **`mkdir -p`.** Crea la carpeta de destinació i les carpetes intermèdies si cal; si ja existeixen, no ho considera un error.
6. **`read-tree --reset -u main`.** Prepara l’índex a partir de `main` i, amb `-u`, actualitza també els fitxers de la carpeta indicada per `--work-tree`. Aquesta ordre no canvia la branca `HEAD` del repositori bare.
7. **`set -e` i el missatge final.** `set -e` fa que el script acabi si falla una ordre que no s’està comprovant expressament en una condició. Si el desplegament s’executa correctament, `echo` mostra un missatge que el client pot veure en la sortida del `git push`. Una errada del hook `post-receive` no desfà el `push`: les referències del repositori ja s’han actualitzat.

El nom complet `refs/heads/main` identifica exactament la branca `main`. Comparar-lo sencer evita confondre-la amb altres referències que puguin acabar amb el mateix nom.

!!! warning "Protegeix les carpetes de publicació"
    `read-tree --reset -u` pot sobreescriure fitxers seguits per Git a la carpeta de destinació. Utilitza directoris dedicats al desplegament; no hi guardis pujades dels usuaris, fitxers de configuració locals ni dades que no es puguin regenerar. El hook també s’executa amb els permisos de l’usuari que ha rebut el `push`: no li donis permisos d’escriptura més amplis dels necessaris.

## 7. Fer una publicació i comprovar-la

Envia la branca que vols publicar:

```bash
git push web main
```

Per desplegar a proves, envia `develop`:

```bash
git push web develop
```

En la sortida de `git push`, busca els missatges del remot, com ara `Desplegament completat a`. Després comprova la web al navegador. Si el hook no deixa missatges, revisa que el fitxer es digui exactament `post-receive`, sigui executable, i que les rutes siguin correctes.

### Què ha passat en cada pas?

1. El client Git ha enviat objectes i referències per SSH.
2. El repositori bare ha actualitzat la referència de la branca, per exemple `refs/heads/main`.
3. Git ha executat `post-receive` i li ha passat les referències rebudes per l’entrada estàndard.
4. L’script ha triat una carpeta i hi ha materialitzat el commit nou.
5. Apache ha servit els fitxers d’aquella carpeta quan el navegador els ha demanat.

`git push` envia els commits; no envia un missatge del tipus «publica aquesta carpeta». És el hook qui converteix la referència rebuda en fitxers al directori de publicació.

## 8. Problemes habituals

| Símptoma | Què revisar? |
| --- | --- |
| `Permission denied` en fer `push` | L’accés SSH, la clau i els permisos del directori del repositori. |
| El `push` funciona, però els fitxers no canvien | Nom i permís executable del hook, errors que imprimeix i ruta de `--work-tree`. |
| Es publica a la carpeta equivocada | Les rutes reals del servidor i el `DocumentRoot` configurat a Apache. |
| `main` funciona però `develop` no | Que la branca remota existeixi, que la referència sigui `refs/heads/develop` i que `$HOME/staging` existeixi i sigui accessible. |
| La web mostra `403` | Permisos de lectura dels fitxers i d’accés als directoris per a Apache. Consulta [Permisos en Linux](3_Permisos_Linux_Desplegament.md). |
| La web mostra `404` o una web antiga | Que la carpeta desplegada coincideixi amb el `DocumentRoot` i que el domini apunti al servidor. Consulta [Apache mínim](4_Apache_minim.md) i [DNS i dominis](6_DNS.md). |
| El `push` informa d’un error del hook, però la branca hi és | És el comportament possible d’un error `post-receive`: la referència ja s’ha actualitzat. Revisa els fitxers i torna a desplegar corregint el problema. |

## 9. Particularitats d’un allotjament compartit

Les notes de Dinahosting inclouen altres tasques que depenen del pla d’allotjament i de la configuració del domini. Són passos separats del funcionament del hook:

- **Directori públic:** el codi del projecte pot viure fora de `www`, i el servidor pot servir una subcarpeta com `public` mitjançant un enllaç simbòlic. Cal que el proveïdor l’hagi configurat i que Apache tingui accés als directoris.
- **Dependències PHP:** si el projecte utilitza Composer, les dependències s’han d’instal·lar per a la versió de PHP disponible al servidor. L’ordre de les notes (`php ../composer.phar install`) és específica de la seva estructura; no la copiïs sense comprovar les rutes i la versió.
- **Versió de PHP:** les notes indiquen que es pot seleccionar des del panell de l’allotjament. Comprova quina versió necessita el projecte abans d’instal·lar dependències o publicar-lo.
- **Dependències JavaScript:** si l’allotjament no ofereix Node.js/npm, es pot generar el bundle localment i publicar els fitxers de producció versionats. `git add -f` només força l’afegit d’un fitxer ignorat; abans, comprova que no sigui una dependència local, una clau o una altra dada que no s’ha de publicar.
- **HTTPS:** activa el certificat del domini amb les opcions que ofereixi el panell actual de l’allotjament i comprova que el domini resol al servidor.

La disponibilitat de SSH, Git, Composer, enllaços simbòlics i altres funcions depèn del servei contractat. Consulta el panell i la documentació vigent del proveïdor abans de planificar el desplegament.




