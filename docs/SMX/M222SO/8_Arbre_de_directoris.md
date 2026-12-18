# Bloc 8. L'arbre de directoris i les ordres bàsiques

En un ordinador, els fitxers es guarden dins de directoris (també anomenats **carpetes**). Un directori pot contenir fitxers i altres directoris. Aquesta organització s'assembla a un arbre: hi ha carpetes dins d'altres carpetes i podem seguir els camins per arribar als fitxers.


## 1. Directoris i camins

Imagina les carpetes com capses. Una carpeta pot contenir altres capses i documents. Per trobar un fitxer, indiquem el camí des d'una carpeta fins a la que el conté.

Per exemple, `practica3/pas1/Apunts.txt` vol dir: entra a `practica3`, després a `pas1` i allà trobaràs el fitxer `Apunts.txt`.

- `/` separa els noms de les carpetes d'un camí.
- `.` representa la carpeta actual.
- `..` representa la carpeta superior, és a dir, la carpeta que conté aquella on som.
- `$HOME` és una variable que apunta a la carpeta personal de l'usuari. Per exemple, si l'usuari és `anna`, podria correspondre a `/home/anna`.

Un camí que comença per `/` és **absolut**: indica la ubicació des de l'arrel del sistema. Un camí que no comença per `/` és **relatiu**: s'interpreta des de la carpeta on som ara. En aquesta pràctica, `pas1/Apunts.txt` és un camí relatiu.

## 2. Ordres per treballar amb carpetes i fitxers

| Ordre | Què fa? | Exemple |
| --- | --- | --- |
| `cd camí` | Canvia a la carpeta indicada. | `cd smx1x` entra a `smx1x`. |
| `cd ..` | Puja a la carpeta superior. | Torna a la carpeta que conté l'actual. |
| `pwd` | Mostra el camí complet de la carpeta actual. | Ens ajuda a saber on som. |
| `mkdir nom` | Crea un directori. | `mkdir practica3` crea la carpeta. |
| `touch fitxer` | Crea un fitxer buit si encara no existeix. | `touch Notes.txt` crea el fitxer. |
| `cp origen destí` | Copia un fitxer; l'original es conserva. | `cp Apunts.txt pas2` en desa una còpia dins de `pas2`. |
| `mv origen destí` | Mou un fitxer a un altre lloc. | `mv Notes.txt pas3` el treu de la ubicació original i el posa a `pas3`. |
| `tree` | Mostra en forma d'arbre les carpetes i els fitxers a partir del lloc actual. | Permet veure l'estructura creada. |
| `cat fitxer` | Mostra el contingut d'un fitxer de text. | `cat alumnes.txt` ensenya el text guardat a `alumnes.txt`. |
| `grep text fitxer` | Busca un text i mostra les línies on apareix. | `grep Anna alumnes.txt` mostra les línies que contenen «Anna». |
| `sort fitxer` | Mostra les línies d'un fitxer ordenades alfabèticament. | `sort alumnes.txt` ordena els noms. |

### Pipes: combinar ordres

La **pipe**, que s'escriu amb el símbol `|`, connecta dues ordres: passa el resultat de la primera com a informació d'entrada per a la segona. Així podem combinar ordres. El símbol es pot escriure amb `Alt Gr` + `1` en molts teclats catalans; en altres teclats pot variar.

**Important:** quan escrivim un camí com `pas1/Apunts.txt`, les carpetes del camí han d'existir. Per això, primer crearem `pas1`, `pas2` i `pas3`, i després hi crearem o hi copiarem fitxers.

## 3. Pràctica guiada

Executa les ordres **una per una** i observa què passa. No copiïs els símbols `\` que poden aparèixer al final de les línies: només serveixen per separar les ordres en aquesta llista.

### Pas 1: ves a la carpeta personal

```bash
cd "$HOME"
pwd
```

`cd "$HOME"` ens porta a la carpeta personal de l'usuari. Les cometes permeten que la ruta funcioni encara que el nom de la carpeta contingui espais. Després, `pwd` mostra la ubicació actual.

### Pas 2: crea la carpeta de treball

```bash
mkdir smx1x
cd smx1x
mkdir practica3
cd practica3
```

Primer creem `smx1x` dins de la carpeta personal i hi entrem. Després creem `practica3` dins de `smx1x` i també hi entrem.

Ara som dins de `practica3`. Si escrivim `pwd`, el camí acabarà així:

```text
/home/el-teu-usuari/smx1x/practica3
```

La part `/home/el-teu-usuari` canvia segons el nom del compte i la configuració de l'ordinador.

### Pas 3: puja un nivell i crea tres carpetes

```bash
cd ..
mkdir practica3/pas1
mkdir practica3/pas2
mkdir practica3/pas3
```

`cd ..` ens fa pujar de `smx1x/practica3` a `smx1x`. Per això podem crear les tres carpetes indicant el camí que comença per `practica3/`.

### Pas 4: entra a `practica3` i crea dos fitxers

```bash
cd practica3/
touch pas1/Apunts.txt
touch pas1/Notes.txt
```

Ara tornem a entrar a `practica3`. Les dues ordres `touch` creen fitxers buits dins de `pas1`. El camí `pas1/Apunts.txt` es llegeix «dins de `pas1`, el fitxer `Apunts.txt`».

### Pas 5: copia un fitxer i mou l'altre

```bash
cp pas1/Apunts.txt pas2
mv pas1/Notes.txt pas3
```

`cp` deixa `Apunts.txt` a `pas1` i en crea una còpia a `pas2`. `mv` trasllada `Notes.txt` de `pas1` a `pas3`; per tant, ja no queda dins de `pas1`.

### Pas 6: observa el resultat

```bash
tree
```

Hauries de veure una estructura semblant a aquesta:

```text
.
├── pas1
│   └── Apunts.txt
├── pas2
│   └── Apunts.txt
└── pas3
    └── Notes.txt
```

El punt `.` representa la carpeta actual (`practica3`). Les branques mostren quines carpetes i fitxers hi ha dins. L'original `Apunts.txt` continua a `pas1` i la còpia és a `pas2`; `Notes.txt` ara és a `pas3`.

!!! tip "Si `tree` no funciona"
    Pot ser que l'ordre `tree` no estigui instal·lada. En aquest cas, demana al professorat si la pots instal·lar amb el gestor de paquets explicat al bloc anterior. També pots consultar el contingut amb `ls -R`, que mostra recursivament les carpetes i els fitxers.

## 4. Enllaços durs i simbòlics

Un **enllaç** permet accedir a un fitxer des d'un altre nom o camí. A Linux hi ha dos tipus principals:

- **Enllaç dur (hard link):** és un altre nom per al mateix contingut del fitxer. Tots dos noms apunten a les mateixes dades. Si esborrem un dels noms, el contingut continua accessible des de l'altre. Es crea amb `ln origen enllaç`.
- **Enllaç simbòlic o tou (soft link):** és un fitxer especial que guarda el camí cap a un altre fitxer o directori. Es crea amb `ln -s destí enllaç`. Si es mou o s'esborra el destí, l'enllaç pot deixar d'apuntar a un element existent.

Exemple: des de `practica3`, crea primer un enllaç dur i després un de simbòlic a `pas1/Apunts.txt`:

```bash
ln pas1/Apunts.txt Apunts-dur.txt
ln -s pas1/Apunts.txt Apunts-tou.txt
```

`Apunts-dur.txt` i `pas1/Apunts.txt` són dos noms per al mateix fitxer. `Apunts-tou.txt` apunta al camí `pas1/Apunts.txt`. Els enllaços durs normalment només es poden crear per a fitxers del mateix sistema de fitxers, no per a directoris; per això, per enllaçar directoris o crear enllaços entre sistemes de fitxers, es fan servir enllaços simbòlics.

## 5. Bloc de Linux: resum de les ordres

| Ordre o símbol | Què fa? |
| --- | --- |
| `cd camí` | Canvia a la carpeta indicada. `cd ..` puja a la carpeta superior i `cd "$HOME"` va a la carpeta personal. |
| `pwd` | Mostra el camí de la carpeta on som. |
| `mkdir nom` | Crea una carpeta nova. |
| `touch fitxer` | Crea un fitxer buit si encara no existeix. |
| `cp origen destí` | Copia un fitxer; manté l'original. |
| `mv origen destí` | Mou un fitxer o carpeta. També es pot fer servir per canviar-ne el nom. |
| `ln origen enllaç` | Crea un enllaç dur a un fitxer. |
| `ln -s destí enllaç` | Crea un enllaç simbòlic cap a un fitxer o directori. |
| `tree` | Mostra carpetes i fitxers en forma d'arbre. |
| `ls -R` | Mostra recursivament les carpetes i els fitxers; és una alternativa a `tree`. |
| `cat fitxer` | Mostra a la pantalla tot el contingut del fitxer, sense modificar-lo. |
| `grep text fitxer` | Cerca el text indicat i mostra les línies on apareix. A Linux, distingeix majúscules de minúscules. |
| `sort fitxer` | Mostra les línies del fitxer en ordre alfabètic; no modifica el fitxer. |
| `ordre1 | ordre2` | Passa a `ordre2` el resultat que produeix `ordre1`. |
| `man ordre` | Obre el manual de l'ordre per consultar què fa i quines opcions té. |

Per exemple, `man ls` obre el manual de `ls`. Dins del manual, les fletxes permeten moure's pel text i la tecla `q` serveix per sortir. Si no hi ha una pàgina de manual per a una ordre, el terminal ho indicarà; algunes ordres pròpies de la shell, com `cd`, poden tenir l'ajuda dins la mateixa shell.
