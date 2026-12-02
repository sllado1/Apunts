# Bloc 6. Sistemes operatius lliures: les bases de Linux

Linux és present en ordinadors, servidors, mòbils i molts altres dispositius. En aquest bloc aprendrem què vol dir que un sistema operatiu sigui lliure i coneixerem les idees bàsiques per començar a fer servir un sistema GNU/Linux.

## 1. Què aprendràs?

- Entendre què vol dir programari lliure i distingir-lo de programari gratuït.
- Reconèixer Linux i les distribucions GNU/Linux més conegudes.
- Identificar les parts bàsiques d'un escriptori Linux.
- Obrir un terminal i executar ordres senzilles per moure't pels fitxers.
- Entendre els usuaris, els permisos i les actualitzacions a nivell inicial.

## 2. Què és un sistema operatiu?

Un **sistema operatiu (SO)** és el programari principal d'un ordinador. Fa d'intermediari entre les persones, els programes i el maquinari. Per exemple, permet obrir aplicacions, desar fitxers, connectar-se a una xarxa i utilitzar la pantalla o el teclat.

Alguns sistemes operatius coneguts són Windows, macOS, Android i GNU/Linux. En aquest bloc ens centrarem en GNU/Linux.

## 3. Programari lliure

El **programari lliure** respecta la llibertat de les persones que el fan servir. En general, permet:

1. Executar el programa per a qualsevol propòsit.
2. Estudiar com funciona i modificar-lo. Per fer-ho, cal tenir accés al **codi font**, les instruccions que formen el programa.
3. Compartir-ne còpies.
4. Compartir versions modificades perquè altres persones també se'n puguin beneficiar.

Les llicències indiquen les condicions concretes per utilitzar i compartir cada programa.

!!! tip "Lliure i gratuït són dues coses diferents"
    **Gratuït** parla del preu: vol dir que podem obtenir o utilitzar el programa sense pagar. **Lliure** parla del que tenim permís per fer amb el programa: executar-lo, estudiar-ne el codi, modificar-lo i compartir-lo, d'acord amb la seva llicència. Per tant, un programa pot ser gratuït però no lliure, o lliure i de pagament.

    | | Es pot utilitzar sense pagar? | Es pot estudiar, modificar i compartir? |
    | --- | --- | --- |
    | **Gratuït i lliure** | Sí | Sí, segons la llicència. |
    | **Gratuït però no lliure** | Sí | No necessàriament; pot prohibir accedir al codi o compartir còpies. |
    | **De pagament i lliure** | No, cal pagar per obtenir-lo | Sí, segons la llicència. |

    **Exemple:** trobar una aplicació gratuïta a Internet no vol dir automàticament que en puguem veure el codi o fer-ne còpies. En canvi, un programa lliure pot ser venut: qui el compra conserva les llibertats que li concedeix la llicència. Recorda-ho així: **gratuït = quant costa; lliure = què et permet fer**.

## 4. Què són Linux i GNU/Linux?

En sentit estricte, **Linux** és el nucli (*kernel*) del sistema: la part central que coordina el processador, la memòria, els discs i altres dispositius. Per tenir un sistema complet també calen eines i programes, molts dels quals provenen del projecte **GNU**. Per això, el nom **GNU/Linux** descriu el conjunt.

En el llenguatge habitual, sovint es diu simplement «Linux» per parlar de tot el sistema. En aquests apunts farem servir els dos noms segons el context.

```mermaid
flowchart TB
    U[Persona usuària] --> A[Aplicacions i escriptori]
    A --> S[Eines del sistema]
    S --> K[Nucli Linux]
    K --> H[Maquinari: CPU, memòria, disc i dispositius]
```

El nucli Linux és programari lliure. Moltes persones i empreses contribueixen al seu desenvolupament i al de les eines que formen els sistemes GNU/Linux.

## 5. Distribucions GNU/Linux

Una **distribució** (o *distro*) és un sistema GNU/Linux preparat per instal·lar i utilitzar. Inclou el nucli, eines del sistema, aplicacions, un instal·lador i una manera de rebre actualitzacions.

Algunes distribucions conegudes són:

| Distribució | Comentari |
| --- | --- |
| **Ubuntu** | Molt utilitzada en ordinadors personals i en educació. |
| **Linux Mint** | Pensada per oferir un escriptori familiar a qui comença. |
| **Debian** | Distribució comunitària en què es basen altres projectes. |
| **Fedora** | Distribució comunitària patrocinada per Red Hat. |

Les distribucions poden tenir aparences i aplicacions diferents, però comparteixen moltes eines i conceptes. Per tant, aprendre les bases en una distribució ajuda a entendre'n d'altres.

## 6. L'escriptori i les aplicacions

Quan iniciem una distribució amb entorn gràfic, normalment veiem un **escriptori**. Pot incloure:

- un menú d'aplicacions;
- finestres i icones;
- un gestor de fitxers per explorar carpetes;
- una configuració del sistema;
- aplicacions com el navegador, l'editor de text o la calculadora.

La **interfície gràfica** permet utilitzar l'ordinador amb finestres, icones i menús. També podem fer moltes tasques escrivint ordres en un **terminal**.

## 7. El terminal: parlar amb el sistema amb ordres

El terminal és una aplicació on escrivim ordres i llegim la resposta del sistema. No és un sistema operatiu diferent: és una altra manera de donar instruccions al sistema.

Obre el terminal des del menú d'aplicacions. Escriu una ordre i prem **Retorn**:

| Ordre | Què fa? |
| --- | --- |
| `pwd` | Mostra la carpeta on ens trobem. |
| `ls` | Mostra els fitxers i les carpetes del lloc actual. |
| `cd Documents` | Entra a la carpeta `Documents`, si existeix dins la carpeta actual. |
| `cd ..` | Puja a la carpeta superior. |
| `clear` | Neteja el text de la pantalla del terminal. |

### Exemple guiat

Executa les ordres d'una en una i observa què passa:

```bash
pwd
ls
cd Documents
pwd
cd ..
```

La primera ordre mostra on ets. La segona ensenya què hi ha en aquella carpeta. Després entres a `Documents`, tornes a comprovar la ubicació i finalment puges un nivell. Si la carpeta `Documents` no existeix, `cd Documents` mostrarà un missatge d'error: és normal, perquè les carpetes disponibles depenen de l'ordinador.

!!! note "Les ordres distingeixen majúscules i minúscules"
    En molts sistemes GNU/Linux, `Documents` i `documents` són noms diferents. Escriu les ordres tal com apareixen als exemples.

## 8. Instal·lar programes amb `apt`

Ubuntu i altres distribucions basades en Debian utilitzen **APT** per gestionar paquets. Un **paquet** és un programa, o una part del sistema, preparat perquè es pugui instal·lar i actualitzar. APT consulta uns **repositoris**: servidors emmagatzemen programes i informació sobre les seves versions.

### Pas 1: actualitzar la llista de programes

```bash
sudo apt update
```

Llegim l'ordre d'esquerra a dreta:

| Part | Significat |
| --- | --- |
| `sudo` | Demana permís d'administració per fer una tasca del sistema. |
| `apt` | Obre l'eina que gestiona els paquets. |
| `update` | Consulta els repositoris i actualitza la llista local de programes i versions disponibles. |

**Per què ho fem?** La llista que té l'ordinador pot haver quedat antiga. Actualitzar-la permet que APT sàpiga quines versions de programes hi ha ara als repositoris. Aquesta ordre **no instal·la ni actualitza els programes instal·lats**: només renova la informació del catàleg.

### Pas 2: instal·lar un programa

Quan la llista està al dia, podem demanar la instal·lació d'un paquet. Per exemple, per instal·lar l'editor de text nano:

```bash
sudo apt install nano
```

En aquesta ordre, `install` vol dir «instal·la» i `nano` és el nom del paquet. APT mostra què vol instal·lar i pot demanar confirmació. Si hi estàs d'acord, escriu `y` i prem **Retorn** (en alguns sistemes es pot demanar `s`, de «sí»). APT descarrega el programa des d'un repositori configurat i n'instal·la també les dependències necessàries: altres paquets dels quals depèn perquè funcioni.

**Per què utilitzem APT?** El gestor de paquets obté els programes de repositoris coneguts, comprova les dependències i registra què s'ha instal·lat. Això facilita instal·lar i mantenir els programes sense haver de buscar i configurar cada fitxer manualment.

### El procés complet

```bash
sudo apt update
sudo apt install nano
```

La primera ordre refresca el catàleg. La segona utilitza aquest catàleg per trobar i instal·lar `nano`. Per això, habitualment s'executa primer `apt update` i després `apt install`.

!!! note "`update` no és el mateix que actualitzar els programes"
    `sudo apt update` actualitza la informació del catàleg. Per instal·lar les versions noves dels paquets que ja tens, existeix `sudo apt upgrade`. Aquesta ordre pot canviar programes del sistema; en un ordinador del centre, fes-la només quan el professorat o l'administrador ho indiqui.

Moltes distribucions també ofereixen una **botiga de programari** amb una interfície gràfica. Sovint és una manera més visual de fer tasques semblants: buscar un programa, instal·lar-lo i aplicar actualitzacions.

!!! warning "Abans d'executar una ordre"
    Llegeix-la i assegura't d'entendre què farà. `sudo` pot autoritzar canvis importants al sistema; no copiïs ordres d'Internet sense saber per a què serveixen. Per a aquesta introducció, fes la pràctica en una màquina virtual o segueix les indicacions del professorat.

## 11. Actualitzacions: per què són importants?

Les actualitzacions poden corregir errors, millorar programes i solucionar problemes de seguretat. APT ajuda a obtenir-les dels repositoris configurats per a la distribució. En un ordinador del centre, segueix les instruccions del professorat abans d'instal·lar programari o actualitzar el sistema.


## Resum

- Un sistema operatiu gestiona els recursos de l'ordinador i permet executar aplicacions.
- El programari lliure dona llibertats per executar, estudiar, modificar i compartir el programa segons la seva llicència.
- Linux és el nucli; una distribució GNU/Linux combina aquest nucli amb eines i aplicacions per oferir un sistema complet.
- Podem utilitzar el sistema amb un escriptori gràfic o amb ordres al terminal.
- A Ubuntu, `sudo apt update` actualitza el catàleg de paquets i `sudo apt install nom-del-paquet` instal·la un programa.
- Els permisos protegeixen el sistema; utilitza `sudo` només quan sàpigues què farà l'ordre.
- Les actualitzacions ajuden a corregir errors i problemes de seguretat.

