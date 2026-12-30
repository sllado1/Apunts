# Bloc 7: Proves de programari

## Objectiu del bloc

Aprendre a convertir requisits en proves que permetin comprovar el comportament del programari, trobar errors abans que arribin a les persones usuàries i reduir regressions quan fem canvis.

Una prova descriu una situació, les dades que hi introduïm i el resultat que esperem. Una prova útil és repetible i comprova una cosa concreta.

### Quants tests hem de fer?

No hi ha un nombre fix que serveixi per a tots els requisits. Fem prou casos per cobrir cada comportament diferent: les entrades vàlides, les invàlides i els límits que poden canviar el resultat.

Com a pauta inicial:

- Per a una regla sense rang, prova almenys un cas vàlid i un d'invàlid.
- Per a cada límit d'un rang, prova el valor just per sota, el mateix límit i el valor just per sobre.
- Afegeix casos per a classes d'entrada diferents, com ara un camp buit o text quan s'espera un nombre.

Això és un punt de partida, no una quota. Si una regla té més comportaments o riscos, calen més casos. Si diversos casos comproven exactament el mateix comportament, potser no cal mantenir-los tots.

> **Idea clau**
>
> No n'hi ha prou amb provar el cas habitual. També cal provar els límits i les entrades que el sistema ha de rebutjar.

---

## 1. De requisit a cas de prova

Aquest punt descriu el **procés general**: llegir un requisit, identificar què s'ha de comprovar i escriure una prova amb entrada i resultat esperat. Encara no cal decidir cap tècnica especial per reduir el nombre de casos.

Suposem que el requisit diu: «En desar el perfil, es mostra un missatge de confirmació». El convertim en una prova concreta:

| Pas | Què fem o comprovem |
| --- | --- |
| Requisit | En desar el perfil, es mostra un missatge de confirmació. |
| Preparació | Obrim el formulari d'un perfil existent. |
| Acció | Canviem el nom i desem el formulari. |
| Resultat esperat | Es mostra la confirmació i el nom nou queda desat. |

La prova és clara perquè especifica una situació, una acció i un resultat que podem observar. Si el requisit també descriu errors o límits, caldrà escriure proves per a aquests comportaments.

> **Diferència amb el punt següent**
>
> Aquí aprenem a convertir un requisit en una prova. Les classes d'equivalència del punt 2 són una tècnica per decidir quins valors representatius provar quan hi ha moltes entrades possibles.

---

## 2. Classes d'equivalència

Les classes d'equivalència són **una tècnica per triar les entrades** dels casos de prova. Agrupem entrades que, segons els requisits, haurien de tenir el mateix comportament i provem un o més valors representatius de cada grup. Així evitem provar tots els valors possibles.

Per a un formulari que accepta edats entre 18 i 120 anys, inclosos els dos extrems, provem els dos límits. Per cada límit triem un valor just per sota, el límit mateix i un valor just per sobre. Això dona sis casos numèrics:

| Frontera | Just per sota | Al límit | Just per sobre |
| --- | ---: | ---: | ---: |
| Mínim: 18 | 17 | 18 | 19 |
| Màxim: 120 | 119 | 120 | 121 |

Per tant, en aquest exemple fem **sis tests numèrics**. També afegim casos per a altres classes d'entrada, com el camp buit o text no numèric:

| Classe | Exemples | Resultat esperat |
| --- | --- | --- |
| Classe | Exemple addicional | Resultat esperat |
| --- | --- | --- |
| Valor no numèric | `"abc"` | Mostrar un error de validació |
| Valor buit | buit | Mostrar un error de validació |

En aquest cas tenim **vuit casos en total**: sis numèrics per cobrir les fronteres i dos per a les entrades que no són nombres. El valor 35 és un exemple dins del rang, però no cal afegir-lo si ja hem provat valors interiors (19 i 119) i cap altra regla no en canvia el comportament.



---

## 3. Proves de valors frontera

Els errors sovint apareixen als extrems d'un rang: comparar amb `<` en lloc de `<=`, oblidar el valor zero o permetre un valor que excedeix el màxim. Per això provem els valors just abans, al límit i just després.

Si una contrasenya ha de tenir entre 8 i 64 caràcters, inclosos els extrems:

| Cas | Longitud | Resultat esperat |
| --- | ---: | --- |
| Just per sota del mínim | 7 | Rebutjar |
| Mínim | 8 | Acceptar |
| Just per sobre del mínim | 9 | Acceptar |
| Just per sota del màxim | 63 | Acceptar |
| Màxim | 64 | Acceptar |
| Just per sobre del màxim | 65 | Rebutjar |

Les fronteres no són sempre nombres. També poden ser:

- **Dates:** l'últim dia per entregar una activitat i el dia següent.
- **Estats:** una comanda pendent, pagada o cancel·lada i les transicions permeses.
- **Permisos:** una persona autenticada sense permís i una persona amb el permís necessari.
- **Text:** camp buit, espais en blanc i longitud màxima.
- **Col·leccions:** cap element, un element i el nombre màxim admès.

Cal documentar si el límit s'inclou. «Fins a 64 caràcters» acostuma a incloure 64, però el requisit hauria de dir-ho clarament.

---

## 4. Casos vàlids, invàlids i alternatius

Per a cada funcionalitat, cobreix com a mínim el camí correcte i les dades que s'han de rebutjar. També pensa en situacions alternatives: una xarxa que falla, una sessió caducada o una acció repetida.

Exemple per iniciar sessió:

| Cas | Dades o situació | Resultat esperat |
| --- | --- | --- |
| Credencials correctes | Usuari i contrasenya vàlids | Accés concedit |
| Contrasenya incorrecta | Usuari existent, contrasenya errònia | Accés denegat amb missatge clar |
| Camps buits | Usuari o contrasenya buits | Validació; no s'envia el formulari |
| Servei no disponible | El servidor d'autenticació no respon | Error controlat; no es mostra informació tècnica sensible |

No n'hi ha prou amb comprovar que un missatge d'error apareix: comprova també que no s'ha creat una sessió ni executat l'acció protegida.

---

## 5. Nivells de prova

Els nivells indiquen quina part del sistema posem a prova:

| Tipus | Què comprova | Exemple |
| --- | --- | --- |
| Unitària | Una funció o unitat petita aïllada | El càlcul del descompte per a una comanda |
| Integració | La comunicació entre components | Que el controlador desa una comanda al model i rep el resultat |
| Sistema o extrem a extrem | Un flux complet des de la perspectiva de la persona usuària | Omplir el carretó, pagar i veure la confirmació |

Les proves unitàries solen ser ràpides i ajuden a localitzar la causa d'un error. Les proves d'integració comproven que els components encaixen. Les proves de sistema validen un recorregut complet, però acostumen a ser més lentes i sensibles a l'entorn.

---

## 6. Escriure un cas de prova clar

Cada cas ha d'indicar:

1. **Identificador i objectiu:** què es vol comprovar.
2. **Precondicions:** estat necessari abans de començar.
3. **Dades d'entrada:** valors concrets utilitzats.
4. **Passos:** accions per executar la prova.
5. **Resultat esperat:** què ha de passar, inclosos els efectes importants.

Exemple:

| Camp | Descripció |
| --- | --- |
| Objectiu | Comprovar que una comanda de 50 € rep el descompte |
| Precondició | Descompte actiu per a comandes de 50 € o més |
| Entrada | Subtotal de 50,00 € |
| Passos | Afegir els productes i obrir el resum de la comanda |
| Resultat esperat | El descompte apareix i el total és correcte |

Un resultat esperat ha de ser observable. «Funciona bé» és massa imprecís; «el total mostrat és 45,00 €» és comprovable si el descompte definit és del 10 %.

---

## 7. Regressions i manteniment de proves

Una regressió és un error que reapareix o un comportament que es trenca després d'un canvi. Quan corregim un error, afegim una prova que el reprodueixi perquè els canvis futurs detectin si torna a passar.

Les proves també necessiten manteniment. Si canvia un requisit, revisa els casos afectats i actualitza els resultats esperats. Una prova que ja no representa el comportament acordat pot donar una falsa sensació de seguretat.

---

## Checklist ràpid

- Cada criteri d'acceptació important té casos de prova.
- Hi ha casos vàlids i invàlids.
- S'han identificat les classes d'equivalència pertinents.
- Per cada límit s'han considerat valors just per sota, al límit i just per sobre.
- Els resultats esperats són concrets i observables.
- S'han triat nivells de prova adequats per al comportament.
- Les correccions d'errors incorporen proves de regressió.

## Resum del bloc

Dissenyar proves és raonar sobre què pot passar i què hauria de fer el sistema. Les classes d'equivalència redueixen casos repetits; les proves de frontera examinen els punts on els errors són freqüents; i els nivells de prova ajuden a comprovar tant peces petites com fluxos complets.
