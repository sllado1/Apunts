# Publicar amb Git Hooks

En aquesta guia seguirem el procés d’una aplicació web que es publica al servidor quan hi fem `git push`. Ho farem amb un **repositori bare** al servidor i un hook anomenat `post-receive`.

> **Idea clau**
> Git rep i desa les versions; el hook executa un script després de rebre un `push`; Apache serveix els fitxers que el script ha publicat.

Les comandes i rutes són exemples pedagògics. Cal substituir l’usuari, el servidor i les carpetes pels valors reals de l’allotjament. Aquestes instruccions expliquen una pràctica: no són ordres per executar en un servidor sense adaptar-les.

## 1. El recorregut abans de tocar les comandes

En una publicació manual, una persona copia fitxers al servidor. Amb aquest mètode, envia els commits a un repositori remot i un script actualitza la carpeta publicada.

![Flux de publicació amb Git Hooks: el push arriba a un repositori bare i el hook publica la branca a l'entorn corresponent](images/git_hooks_publicacio.svg)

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

## 3. Connectar-hi el projecte local

Des de la carpeta del projecte, afegeix un remot, segurament ja tens l'origin que connecta amb Github, ara n'has de fer un altre. La forma general és `usuari@servidor:ruta`:

```bash
git remote add web usuari@servidor:/ruta/completa/repositoris/projecte.git
git remote -v
```

El nom `web` és un àlies que triem nosaltres; també podria ser `dinahosting`, `servidor` o un altre nom. La ruta ha de correspondre al repositori bare del servidor. Pots consultar-la amb `pwd` mentre hi estàs connectat.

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
```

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

git --git-dir="$HOME/repositoris/projecte.git" \
    --work-tree="$HOME/www" \
    read-tree --reset -u main
```

Cal adaptar les dues rutes. `--git-dir` indica on hi ha el repositori bare, i `--work-tree` on volem materialitzar els fitxers. `read-tree --reset -u main` prepara l’índex amb el contingut de `main` i actualitza la carpeta de treball. No canvia la branca `HEAD` del repositori bare.

Desa el contingut al fitxer `post-receive` i comprova que sigui executable:

```bash
chmod 700 "$HOME/repositoris/projecte.git/hooks/post-receive"
```

**Límit d’aquesta primera versió:** desplega `main` després de qualsevol `push`, fins i tot si el que s’ha enviat és una altra branca. Per això, no és adequada quan volem separar producció i proves. La següent versió identifica les branques rebudes.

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

GIT_DIR="$HOME/repositoris/projecte.git"
PROD_DIR="$HOME/www"
STAGING_DIR="$HOME/staging"
ZERO=0000000000000000000000000000000000000000
result=0

while IFS=' ' read -r oldrev newrev ref
do
    # Una referència eliminada té el commit nou format per zeros.
    if [ "$newrev" = "$ZERO" ]; then
        echo "Referència eliminada ($ref); no es desplega."
        continue
    fi

    # Acceptem només les dues branques que tenen un entorn assignat.
    case "$ref" in
        refs/heads/main)
            workdir="$PROD_DIR"
            env_name="producció"
            ;;
        refs/heads/develop)
            workdir="$STAGING_DIR"
            env_name="proves"
            ;;
        *)
            echo "No es desplega $ref."
            continue
            ;;
    esac

    if [ ! -d "$workdir" ]; then
        echo "No existeix la carpeta de destinació: $workdir"
        result=1
        continue
    fi

    echo "Desplegant $ref a $env_name ($workdir)"
    # Cada carpeta de publicació necessita el seu propi índex de Git.
    if GIT_INDEX_FILE="$GIT_DIR/index-$env_name" \
        git --git-dir="$GIT_DIR" --work-tree="$workdir" \
        read-tree --reset -u "$newrev"
    then
        echo "Desplegament completat a $env_name."
    else
        echo "Error en desplegar $ref a $workdir"
        result=1
    fi
done

exit "$result"
```

Desa’l i assegura’t que conserva el permís d’execució:

```bash
chmod 700 "$HOME/repositoris/projecte.git/hooks/post-receive"
```

### Llegim el script per parts

1. **`while ... read`** llegeix totes les línies que Git envia al hook. Pot haver-hi més d’una referència en un mateix `push`, per això processem l’entrada en un bucle.
2. **`newrev` a zeros** indica que s’ha eliminat una referència. No té sentit desplegar un commit nou en aquest cas.
3. **`case "$ref"`** compara el nom complet de la referència. Així només publiquem `main` i `develop`; una branca com `feature/nova-pantalla` no s’envia per error a producció.
4. **`workdir`** tria la carpeta de destinació i **`env_name`** serveix per mostrar missatges comprensibles.
5. **`read-tree --reset -u "$newrev"`** actualitza els fitxers de la carpeta amb el commit rebut, sense canviar la branca `HEAD` del repositori bare.
6. **`GIT_INDEX_FILE`** manté un índex separat per a producció i proves. Així, desplegar una branca a una carpeta no confon l’estat de l’altra carpeta.
7. **`result`** permet informar d’una errada al final del hook. Com que és un hook `post-receive`, l’errada **no desfà el `push`**: Git ja ha actualitzat les referències al repositori bare.

El PDF d’origen detecta la branca separant el camp `ref` amb `cut -d/ -f3`. Aquí comparem el nom complet (`refs/heads/main`) amb `case`, que és més segur per a branques amb barres al nom i deixa explícites les branques autoritzades a publicar.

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

En la sortida de `git push`, busca els missatges del remot, com ara `Desplegant refs/heads/main a producció`. Després comprova la web al navegador. Si el hook no deixa missatges, revisa que el fitxer es digui exactament `post-receive`, sigui executable, i que les rutes siguin correctes.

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

## 10. Quan és adequat aquest mètode?

Un hook `post-receive` pot ser una solució didàctica i pràctica per a projectes petits amb un flux de publicació senzill. Permet automatitzar una acció després del `push`, però no substitueix un procés complet d’integració i desplegament continus.

Per a projectes importants, cal afegir controls com proves automatitzades, còpies de seguretat, registre de desplegaments i una manera clara de tornar a la versió anterior. També convé evitar que diverses publicacions simultànies modifiquin la mateixa carpeta.

> **Resum**
> `git push` porta els commits al repositori bare. `post-receive` interpreta les referències rebudes i actualitza la carpeta adequada. Apache serveix després aquests fitxers.
