# Bloc 7. Instal·lació de programes a GNU/Linux

En aquest bloc aprendrem a instal·lar programes a Ubuntu amb APT, el gestor de paquets que també utilitzen altres distribucions basades en Debian.

## 1. Què aprendràs?

- Entendre què és un paquet i què és un repositori.
- Actualitzar la llista de paquets disponibles.
- Instal·lar un programa des del terminal amb APT.
- Distingir entre actualitzar el catàleg i actualitzar els programes instal·lats.

## 2. Instal·lar programes amb `apt`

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

## Resum

- Un paquet conté un programa o una part del sistema preparada per instal·lar i actualitzar.
- APT consulta repositoris, resol dependències i registra els paquets instal·lats.
- `sudo apt update` actualitza el catàleg; `sudo apt install nom-del-paquet` instal·la un programa.
- `sudo apt upgrade` actualitza programes instal·lats i s'ha d'utilitzar segons les indicacions del professorat o de l'administrador.
