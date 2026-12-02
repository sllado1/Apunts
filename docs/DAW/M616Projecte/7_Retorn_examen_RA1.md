# Bloc 7. Retorn de l'examen RA1: necessitats i funcionalitats

En aquest bloc revisarem l'examen de **RA1.1 i RA1.2**. L'objectiu no és memoritzar una resposta model, sinó entendre com justificar les decisions i com passar d'una observació del client a una funcionalitat que es pugui comprovar.

L'examen plantejava dues situacions: una empresa de reparació d'ordinadors (**TecnoServei**) i una botiga en línia (**ComerçDigital**). A la primera calia proposar funcionalitats i criteris d'acceptació; a la segona, revisar una proposta generada amb IA i millorar-ne una part.

## Què s'avaluava?

En les dues parts calia demostrar que sabem:

- distingir el que diu literalment el client de la necessitat que hi ha al darrere;
- proposar una funcionalitat que respongui a aquesta necessitat;
- identificar qui utilitzarà la funcionalitat;
- redactar criteris d'acceptació concrets i comprovables;
- detectar si una proposta és massa general, no encaixa amb el problema o assigna malament l'usuari;
- justificar les respostes amb informació del cas.

La idea central és la **traçabilitat**: cada decisió ha de poder relacionar-se amb una observació del client.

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
    L'enunciat permet justificar la consulta de disponibilitat abans de comprometre una reparació. El registre d'entrades, el descompte automàtic de peces, els avisos i els permisos de cada rol són propostes raonables, però caldria confirmar amb el client com vol treballar. A l'examen es poden proposar, sempre que quedi clar què diu el cas i què és una decisió afegida.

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

El tercer criteri afegeix una condició d'accés important. És una decisió raonable de disseny, però en un projecte real caldria confirmar amb el client com s'identifiquen els usuaris.

### Com reconèixer un criteri d'acceptació útil?

Un criteri útil diu què ha de passar i permet que dues persones comprovin el mateix resultat. Per exemple:

| Massa general | Més comprovable |
| --- | --- |
| «El sistema gestiona bé les reparacions.» | «En desar una reparació nova, el sistema li assigna un identificador únic i la mostra a la llista de reparacions pendents.» |
| «La informació ha de ser clara.» | «El client pot veure l'estat actual i la data de la darrera actualització de cada reparació seva.» |
| «Es poden prioritzar les reparacions.» | «El tècnic pot assignar una prioritat alta, mitjana o baixa i ordenar la llista per prioritat.» |

No és obligatori utilitzar una plantilla concreta. El que importa és que el criteri sigui **específic, observable i verificable**.

## RA1.2: revisar una proposta generada amb IA

La proposta per a ComerçDigital contenia quatre files. A l'examen calia identificar tres errors o mancances, justificar-los amb el cas i millorar una proposta.

### Errors i mancances que es podien justificar

| Proposta | Què calia revisar? | Per què? |
| --- | --- | --- |
| **F01. Consultar existències** | La proposta és coherent amb el problema, però el criteri només diu que el client veu les unitats disponibles a la fitxa. | Cal comprovar també que no es pugui completar una compra quan no hi ha prou existències; el problema del client és haver de cancel·lar comandes. |
| **F02. Consultar l'estat de comandes** | L'actor indicat és «Treballador». | El cas diu que els clients escriuen perquè no saben si la comanda s'ha enviat. Per tant, el client ha de poder consultar-ne l'estat. Un treballador pot actualitzar-lo, però això és una altra acció. El criteri «clar i actualitzada» també és massa vague. |
| **F03. Gestionar devolucions** | Necessitat i funcionalitat repeteixen gairebé el mateix, l'actor és «Client» i el criteri no concreta res. | El client vol fer el seguiment de les devolucions. Cal descriure accions i estats concrets, com ara sol·licitar una devolució i consultar si està pendent, acceptada o resolta. També pot intervenir un treballador en la revisió. |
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

Una resposta raonada és que **no era suficient tal com estava**. Algunes idees apuntaven en la direcció correcta, però hi havia actors dubtosos, criteris massa vagues i funcionalitats que no explicaven prou bé el comportament esperat. Abans de programar, l'equip hauria de concretar regles i casos, especialment què passa quan no hi ha existències, com s'actualitza l'estat d'una comanda i quines passes té una devolució.

La IA pot ajudar a generar una primera proposta, però l'equip ha de contrastar-la amb les observacions del client i revisar que es pugui comprovar si resol el problema.

## Errors habituals que revisarem a classe

- **Repetir l'observació com si fos la necessitat.** Reformula quin resultat necessita l'empresa o l'usuari.
- **Proposar una pantalla en lloc d'una funcionalitat.** «Afegir una pàgina» descriu una solució visual, però no què hi podrà fer l'usuari.
- **Confondre actor amb qui manté les dades.** Distingim qui consulta o inicia l'acció de qui actualitza la informació.
- **Escriure criteris subjectius.** Paraules com «correctament», «fàcilment» o «clar» s'han de concretar en comportaments visibles.
- **No justificar l'error de la proposta.** Indica quina informació del cas demostra que hi ha un problema.
- **Dissenyar més del que diu el client.** Podem proposar una solució, però les suposicions importants s'han d'assenyalar i validar.

## Exemples anonimitzats dels exàmens de la classe


### Exemple 1: consultar l'estat de la reparació

En una resposta es proposa una aplicació web perquè el client consulti l'estat de la reparació. També s'hi diu que el tècnic podria introduir o actualitzar aquest estat.

**Què funciona:** la proposta respon directament a les trucades dels clients, i identifica dos rols amb accions diferents: el client consulta i el tècnic actualitza.

**Què cal concretar:** «comprovar l'estat» és una bona idea, però els criteris haurien d'indicar quina informació es mostra i com es comprova el canvi. Una frase com «l'entrega és correcta» no permet saber quin resultat s'espera.

**Una possible millora:**

1. El client identificat pot consultar l'estat de cada reparació associada al seu compte.
2. El tècnic pot canviar l'estat entre «rebuda», «en reparació», «pendent de peces» i «acabada».
3. Després d'un canvi, el client veu el nou estat i la data de l'actualització.

### Exemple 2: ordenar i prioritzar les reparacions

En una resposta es proposa un tauler per als tècnics, amb reparacions ordenades per prioritat. També es mencionen la prioritat alta, mitjana o baixa, la data d'entrada i la possibilitat de veure les tasques pendents.

**Què funciona:** s'ha detectat que els tècnics necessiten saber quina reparació atendre primer. La prioritat i la data d'entrada són dades que podrien ajudar a ordenar la feina.

**Què cal concretar:** un tauler tipus Kanban (To do, doing, done) és una solució possible, però cal separar-la de la necessitat. També s'ha d'explicar qui assigna la prioritat i què vol dir que les tasques no bloquegin el tècnic. Si el client només diu que les urgències no sempre es coneixen, no podem donar per fet sense validar-ho que l'antiguitat o un termini determini automàticament la prioritat.

**Una possible millora:**

1. El tècnic veu les reparacions pendents amb la prioritat i la data de recepció.
2. Un usuari autoritzat pot assignar o canviar la prioritat a alta, mitjana o baixa.
3. El tècnic pot ordenar la llista per prioritat i, a igual prioritat, per data de recepció.

La regla d'ordenació és només una proposta per fer el criteri verificable; caldria acordar-la amb el client.

### Exemple 3: evitar incidències duplicades i controlar peces

Una resposta proposa centralitzar les incidències amb formularis i filtres, i esmenta avisar si ja n'hi ha una de semblant per al mateix client o ordinador. En una altra proposta del mateix conjunt d'exàmens es planteja controlar l'estoc de peces, amb accions per consultar-lo o filtrar-lo.

**Què funciona:** les idees s'acosten als problemes descrits: evitar registres repetits i saber si hi ha peces abans de comprometre una reparació.

**Què cal concretar:** «crear incidències», «controlar l'estoc» o «filtrar per peces» descriuen accions generals, però encara no indiquen què passarà en una situació concreta. Un filtre, per si sol, no evita que una incidència es registri dues vegades. I per a l'estoc cal especificar quina informació es consulta o quin avís rep la persona usuària.

#### Retorn d'una resposta: evitar registrar dues vegades la mateixa avaria

Una resposta de l'examen planteja detectar dues avaries amb el mateix ID, avisar que són duplicades i no permetre'n una altra. La idea d'evitar duplicats és pertinent, però cal precisar què vol dir «la mateixa avaria» i en quin moment es comprova.

| Part de la resposta | Comentari per al retorn |
| --- | --- |
| **Observació:** una avaria es comunica per telèfon i després per correu, i s'acaba registrant dues vegades. | És la situació que descriu el client. Una formulació més completa és: «La mateixa avaria es comunica per més d'un canal i pot generar dos registres.» |
| **Necessitat:** evitar duplicitats. | Correcte com a idea. Es pot concretar: «L'empresa necessita identificar si una avaria ja està registrada per no duplicar la feina ni perdre'n el seguiment.» |
| **Funcionalitat:** trobar dues avaries amb el mateix ID. | Aquí hi ha un problema: si el sistema crea un ID nou per a cada registre, els dos registres duplicats tindran ID diferents. L'ID serveix per identificar un registre ja creat; per detectar una possible còpia cal comparar altres dades, com ara l'ordinador afectat i si ja té una avaria oberta. |
| **Usuari:** supervisor. | El supervisor pot revisar possibles duplicats, però qui registra l'avaria —per exemple, una persona d'atenció al client o un tècnic— també necessita rebre l'avís en el moment de desar-la. Cal distingir qui introdueix la informació de qui resol un cas dubtós. |
| **CA1:** detectar avaries duplicades. | Massa general si no defineix com es detecten. Cal establir una regla observable, acordada amb el client. |
| **CA2:** avisar quan l'avaria és duplicada. | Complementa la detecció, però «és duplicada» pressuposa que el sistema sempre ho pot saber. És més prudent parlar d'«una possible avaria duplicada» i mostrar quin registre coincideix. |
| **CA3:** no permetre una avaria duplicada. | És una regla massa estricta sense excepcions: una mateixa avaria pot tornar a comunicar-se per afegir informació, o pot haver-hi una avaria nova al mateix ordinador. El sistema hauria de permetre revisar la coincidència i decidir què fer. |

**Una versió més clara de la proposta:**

- **Necessitat:** evitar que una mateixa avaria quedi registrada dues vegades quan arriba per canals diferents.
- **Funcionalitat:** quan un treballador registra una avaria, el sistema busca si hi ha una avaria oberta associada al mateix ordinador. Si en troba una, mostra les dades del registre existent perquè el treballador el pugui revisar i afegir-hi la nova informació.
- **Usuaris:** la persona que registra l'avaria; un supervisor pot revisar els casos dubtosos si el procés de l'empresa ho requereix.

**Criteris d'acceptació possibles:**

1. En registrar una avaria, si ja hi ha una avaria oberta per al mateix ordinador, el sistema mostra l'identificador i l'estat del registre existent abans de crear-ne un de nou.
2. La persona treballadora pot obrir el registre existent i afegir-hi la informació rebuda pel segon canal.
3. Si confirma que es tracta d'una avaria diferent, el sistema permet crear un registre nou amb un ID propi.

Aquests criteris assumeixen que l'ordinador es pot identificar de manera fiable i que es vol comparar amb avaries obertes. Són una proposta per fer l'exemple comprovable; en un projecte real, cal preguntar al client quines dades defineixen una coincidència i qui pot autoritzar un registre nou.

**Una possible millora per a l'estoc:**

1. El tècnic pot consultar les unitats disponibles de cada peça.
2. Si una reparació necessita una peça sense unitats disponibles, el sistema la marca com a «pendent de peces».
3. Quan el magatzem actualitza les unitats disponibles, el tècnic pot veure el nou estoc.

La detecció de duplicats no hauria de bloquejar automàticament una incidència només perquè coincideix el client: convé comparar també l'ordinador i comprovar si la incidència anterior continua oberta. Aquesta regla s'hauria de confirmar amb l'empresa.

### Què ens ensenyen aquestes respostes?

- Les idees de solució poden ser bones —un tauler, un formulari o un filtre—, però primer expliquem la necessitat que resolen.
- Si una funcionalitat té més d'un rol, escrivim qui fa cada acció: per exemple, el tècnic actualitza l'estat i el client el consulta.
- Els criteris han de descriure resultats observables, no només repetir el nom de la funcionalitat.
- Les regles que no apareixen a l'enunciat, com decidir la prioritat o detectar una incidència duplicada, s'han de presentar com a propostes a validar.

