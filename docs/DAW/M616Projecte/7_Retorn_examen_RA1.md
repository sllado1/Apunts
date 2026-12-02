# Bloc 7. Retorn de l'examen RA1: necessitats i funcionalitats

En aquest bloc revisarem l'examen de **RA1.1 i RA1.2**. L'objectiu és entendre com passar d'una observació del client a una funcionalitat que es pugui comprovar.

L'examen plantejava dues situacions: una empresa de reparació d'ordinadors (**TecnoServei**) i una botiga en línia (**ComerçDigital**). A la primera calia proposar funcionalitats i criteris d'acceptació; a la segona, revisar una proposta generada amb IA i millorar-ne una part.

La idea central és la **traçabilitat**: cada decisió ha de poder relacionar-se amb una observació del client.

![El client i el programador poden entendre coses diferents si no aclareixen la necessitat](images/comunicacio_client_programador.svg)

El client sol explicar el resultat que vol aconseguir; el programador pot saltar massa aviat a una solució. Fer preguntes i concretar exemples ajuda a convertir la necessitat en una funcionalitat adequada.

```mermaid
flowchart LR
    O[Observació del client] --> N[Necessitat]
    N --> F[Funcionalitat]
    F --> A[Actor o usuari]
    F --> C[Criteris comprovables]
```

## Necessitat i funcionalitat: quina diferència hi ha?

La **necessitat** explica quin problema cal resoldre o quin resultat necessita el client. La **funcionalitat** explica què permetrà fer l'aplicació per respondre a aquesta necessitat.

- **Necessitat:** què necessita aconseguir la persona o l'empresa? **Per què** cal una millora? 
- **Funcionalitat:** quina acció o servei oferirà el sistema? **Què** podrà fer l'usuari? 

### Exemple de l'examen

**Observació:** «Els clients ens truquen constantment per saber si el seu ordinador ja està reparat.»

**Necessitat:** els clients necessiten saber l'estat de la reparació sense haver de trucar.

**Funcionalitat:** el client pot consultar en línia l'estat de les seves reparacions.

La necessitat descriu el resultat desitjat; la funcionalitat proposa una capacitat concreta de l'aplicació per aconseguir-lo. «Fer una pàgina web» encara no explica prou bé la funcionalitat: cal dir què hi podrà fer l'usuari.

!!! tip "Una pregunta per comprovar-ho"
    Si la frase explica **per què** es demana una millora, probablement és la necessitat. Si explica **què podrà fer** l'usuari amb el sistema, probablement és la funcionalitat.

    Per exemple, «reduir les trucades dels clients» és una necessitat; «consultar l'estat de la reparació en línia» és una funcionalitat.

### Una necessitat àmplia pot requerir diverses funcionalitats

Al cas de TecnoServei, el client diu que de vegades es comprometen a fer una reparació sense saber si tenen les peces necessàries. La necessitat no és simplement «tenir un estoc»: és **saber si hi ha les peces necessàries abans de comprometre o planificar una reparació**.

Podem anomenar **control d'estoc** el conjunt general de solucions per a aquesta necessitat. Però, per explicar què farà el sistema i comprovar que funciona, cal desglossar-ho en comportaments concrets:

| Nivell | Exemple |
| --- | --- |
| **Necessitat** | Abans de comprometre una reparació, l'empresa necessita saber si disposa de les peces requerides. |
| **Funcionalitat general** | Consultar i mantenir l'estoc de peces. |
| **Comportaments concrets** | Consultar les unitats disponibles; registrar l'entrada de peces; descomptar peces utilitzades en una reparació; avisar si no n'hi ha prou. |

Aquestes accions poden formar part d'un mateix **mòdul de gestió d'estoc**, però també es poden descriure com a funcionalitats separades perquè tenen accions i comprovacions diferents. Per exemple:

1. **Consultar estoc:** el tècnic pot veure quantes unitats d'una peça hi ha disponibles.
2. **Actualitzar estoc:** el personal de magatzem pot registrar l'entrada de peces o les peces utilitzades.
3. **Comprovar disponibilitat per a una reparació:** en associar-hi les peces necessàries, el sistema indica si n'hi ha prou o si la reparació queda pendent de peces.

Es pot parlar de **CRUD** —crear, consultar, modificar i eliminar registres de peces— per descriure operacions sobre les dades. Però «fer un CRUD de peces» no és automàticament la resposta adequada: l'enunciat no diu que calgui crear o eliminar peces, i aquestes operacions no resolen per si soles el problema de saber si una reparació es pot fer. Primer definim el comportament que necessita l'usuari; després decidim quines operacions de dades calen per implementar-lo.

#### En quin moment decidim si cal un CRUD?

Les operacions de manteniment apareixen quan, en analitzar i concretar la solució, preguntem **com es crearà i es mantindrà la informació necessària**. No les deduïm només de la paraula «estoc».

Per exemple, després d'acordar que cal consultar si hi ha peces per a una reparació, l'equip pot preguntar al client:

- Qui dona d'alta una peça nova al sistema?
- Qui registra que han arribat peces al magatzem?
- Com es descompta una peça quan s'utilitza en una reparació?
- Es poden eliminar peces que ja s'han fet servir o convé marcar-les com a inactives per conservar l'historial?

Les respostes concreten les funcionalitats. Pot ser que calgui **crear una fitxa de peça** i **modificar-ne les dades**. Per canviar quantitats, però, pot ser més adequat registrar moviments d'entrada i sortida que permetre editar lliurement el nombre d'unitats. I potser no convé eliminar peces amb moviments associats, perquè es perdria l'historial.

Per tant, el CRUD surt durant l'**anàlisi i refinament dels requisits**, quan descobrim les tasques reals de cada rol i les regles de les dades. És una manera possible d'organitzar aquestes operacions, no una llista que s'hagi d'implementar sempre sencera.

!!! note "No afegim requisits sense validar-los"
    L'enunciat permet justificar la consulta de disponibilitat abans de comprometre una reparació. El registre d'entrades, el descompte automàtic de peces, els avisos i els permisos de cada rol són propostes raonables, però s'ha de concretar amb el client. 

## RA1.1: de l'observació a una funcionalitat

TecnoServei descrivia sis problemes: incidències duplicades, reparacions sense responsable, dificultat per prioritzar, trucades per consultar l'estat, manca d'historial d'un ordinador i compromisos sense comprovar les peces disponibles.

Es demanava triar-ne tres. **No hi havia una única tria correcta**: la resposta havia de mostrar una relació clara entre l'observació escollida, la necessitat, la funcionalitat, l'usuari i els criteris.

### Exemple comentat: consultar l'estat d'una reparació

**Observació del client:** «Els clients ens truquen constantment per saber si el seu ordinador ja està reparat.»

**Necessitat identificada:** els clients necessiten consultar l'estat actual de la reparació sense haver de trucar a l'empresa.

**Funcionalitat proposada:** l'aplicació permet al client consultar l'estat de les seves reparacions, per exemple: rebuda, pendent d'assignació, en reparació, pendent de peces o acabada.

**Usuari:** el client. El personal tècnic o administratiu també podria actualitzar l'estat, però la persona que consulta la informació per evitar la trucada és el client.

**Criteris d'acceptació possibles:**

1. Si el client s'identifica i té una reparació registrada, pot veure l'estat actual d'aquella reparació.
2. Quan un treballador canvia l'estat d'una reparació, el client veu el nou estat en consultar-la.
3. El client només pot veure les reparacions associades al seu compte.

El tercer criteri afegeix una condició d'accés important. En un projecte real caldria confirmar amb **el client** com s'identifiquen els usuaris.

### Com reconèixer un criteri d'acceptació útil?

Un criteri útil diu què ha de passar i permet que dues persones comprovin el mateix resultat. Per exemple:

| Massa general | Més comprovable |
| --- | --- |
| «El sistema gestiona bé les reparacions.» | «En desar una reparació nova, el sistema li assigna un identificador únic i la mostra a la llista de reparacions pendents.» |
| «La informació ha de ser clara.» | «El client pot veure l'estat actual i la data de la darrera actualització de cada reparació seva.» |
| «Es poden prioritzar les reparacions.» | «El tècnic pot assignar una prioritat alta, mitjana o baixa i ordenar la llista per prioritat.» |

No és obligatori utilitzar una plantilla concreta. El que importa és que el criteri sigui **específic, observable i verificable**.

![Uns criteris d'acceptació concrets orienten la IA i permeten comprovar el resultat](images/criteris_acceptacio_ia.svg)

Quan fem servir IA per concretar o implementar una funcionalitat, els criteris d'acceptació li donen instruccions menys ambigües i ens ajuden a revisar si el resultat fa el que el client necessita.

## RA1.2: revisar una proposta generada amb IA

La proposta per a ComerçDigital contenia quatre files. A l'examen calia identificar tres errors o mancances, justificar-los amb el cas i millorar una proposta.

### Errors i mancances que es podien justificar

| Proposta | Què calia revisar? | Per què? |
| --- | --- | --- |
| **F01. Consultar existències** | La proposta és coherent amb el problema, però el criteri només diu que el client veu les unitats disponibles a la fitxa. | Cal comprovar també que no es pugui completar una compra quan no hi ha prou existències; el problema del client és haver de cancel·lar comandes. |
| **F02. Consultar l'estat de comandes** | L'actor indicat és «Treballador». | El cas diu que els clients escriuen perquè no saben si la comanda s'ha enviat. Per tant, el client ha de poder consultar-ne l'estat. Un treballador pot actualitzar-lo, però això és una altra acció. El criteri «clar i actualitzada» també és massa genèric. |
| **F03. Gestionar devolucions** | Necessitat i funcionalitat repeteixen gairebé el mateix, l'actor és «Client» i el criteri no concreta res. | El client vol fer el seguiment de les devolucions. Cal descriure accions i estats concrets, com ara sol·licitar una devolució i consultar si està pendent, acceptada o resolta. També pot intervenir un treballador per marcar l'estat de la devolució. |
| **F04. Modificar el preu d'un producte** | La funcionalitat permet canviar un preu, però no resol necessàriament la feina manual durant les promocions. | El problema demana reduir el temps de modificar molts preus. Es podria proposar aplicar una promoció a diversos productes o programar-ne la vigència, si el client confirma que és el que necessita. |

La pregunta demanava **tres** errors o mancances: no calia trobar-los tots quatre. Una justificació bona connecta el defecte amb una frase o problema concret del cas.

### Exemple de millora: estat de les comandes

**Observació del client:** «Els clients ens envien correus electrònics perquè no saben si la seva comanda ja s'ha enviat.»

**Necessitat identificada:** els clients necessiten saber en quin estat es troba la seva comanda i si ja ha estat enviada.

**Funcionalitat proposada:** el client pot consultar l'estat de les seves comandes. El personal de la botiga pot actualitzar-lo quan la comanda passi a preparació, enviada o lliurada.

**Usuari:** el client consulta l'estat; el treballador l'actualitza. 

**Criteris d'acceptació possibles:**

1. El client identificat pot veure només les comandes associades al seu compte.
2. Per a cada comanda, el sistema mostra un estat i la data de la darrera actualització.
3. Quan un treballador marca una comanda com a enviada, el client veu l'estat «Enviada» i la data del canvi.

### La proposta d'IA era suficient per començar a implementar?

Una resposta raonada és que **no era suficient tal com estava**. Algunes idees apuntaven en la direcció correcta, però hi havia actors dubtosos, criteris massa genèrics i funcionalitats que no explicaven prou bé el comportament esperat. Abans de programar, l'equip hauria de concretar regles i casos, especialment què passa quan no hi ha existències, com s'actualitza l'estat d'una comanda i quines passes té una devolució.

La IA pot ajudar a generar una primera proposta, però l'equip ha de contrastar-la amb les observacions del client i revisar que es pugui comprovar si resol el problema.

## Errors habituals que revisarem a classe

- **Repetir l'observació com si fos la necessitat.** Reformula quin resultat necessita l'empresa o l'usuari.
- **Proposar una pantalla en lloc d'una funcionalitat.** «Afegir una pàgina» descriu una solució visual, però no què hi podrà fer l'usuari.
- **Confondre actor amb qui manté les dades.** Distingim qui consulta o inicia l'acció de qui actualitza la informació.
- **Escriure criteris subjectius.** Paraules com «correctament», «fàcilment» o «clar» s'han de concretar en comportaments visibles.
- **No justificar l'error de la proposta.** Indica quina informació del cas demostra que hi ha un problema.
- **Dissenyar més del que diu el client.** Podem proposar una solució, però les suposicions importants s'han d'assenyalar i validar.

## Exemples anonimitzats dels exàmens de la classe

En cada cas es mostra primer una proposta escrita per un alumne. Obre **Retorn** per veure un comentari breu.

### Exemple 1: consultar l'estat d'una reparació

> «Faria una aplicació web perquè el client pugui comprovar l'estat de la reparació. El tècnic podria introduir o actualitzar l'estat. Criteri: l'entrega és correcta.»

??? note "Retorn"
    La proposta respon a les trucades dels clients i diferencia qui consulta (el client) de qui actualitza (el tècnic). El criteri «l'entrega és correcta» és massa general: es podria concretar indicant que, després d'un canvi, el client veu l'estat nou i la data d'actualització.

### Exemple 2: ordenar i prioritzar les reparacions

> «Posaria un tauler tipus Kanban per als tècnics. Les reparacions tindrien prioritat alta, mitjana o baixa i es podrien ordenar per data d'entrada.»

??? note "Retorn"
    La prioritat ajuda a decidir quina reparació atendre primer. El tauler és una solució possible, però cal explicar qui assigna la prioritat i acordar la regla d'ordenació amb el client; no s'ha de donar per fet que la data determina automàticament la urgència.

### Exemple 3: evitar incidències duplicades

> «El sistema detectarà dues avaries amb el mateix ID, avisarà que són duplicades i no permetrà registrar-ne una altra.»

??? note "Retorn"
    Si cada registre rep un ID nou, dues avaries duplicades no tindran el mateix ID. Cal definir com es reconeix una possible coincidència, per exemple comprovant si hi ha una avaria oberta per al mateix ordinador. És millor avisar i deixar que la persona revisi el cas que bloquejar-lo automàticament.

### Exemple 4: controlar les peces disponibles

> «Afegiria un filtre per consultar l'estoc de peces i saber si n'hi ha per a cada reparació.»

??? note "Retorn"
    La idea s'ajusta al problema de comprometre reparacions sense saber si hi ha peces. Per fer-la comprovable, cal dir què mostra el sistema; per exemple, el tècnic veu les unitats disponibles i, si no n'hi ha prou, la marca com a «pendent de peces».

