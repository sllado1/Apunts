# Bloc 8: Programació agèntica

## Objectiu del bloc

Entendre com treballar amb agents d'intel·ligència artificial que poden llegir un projecte, proposar un pla, modificar fitxers i executar ordres. Aprendrem a donar-los context estable, especialitzar-ne alguns rols i guiar una funcionalitat des dels requisits fins a la verificació.

Un agent de programació no és només un xat que suggereix codi: pot actuar sobre l'entorn que li autoritzem. Per això, cal descriure bé la tasca, limitar-ne l'abast i revisar els canvis i les proves.

> **Idea clau**
>
> L'agent pot fer feina i preparar canvis; l'equip continua sent responsable de decidir què cal construir i de comprovar que el resultat és correcte.

---

## 1. Instruccions del projecte: `AGENTS.md`

`AGENTS.md` és un fitxer Markdown amb instruccions duradores per als agents que treballen en un repositori. Hi podem documentar convencions, estructura, ordres per executar el projecte i les proves, o límits que cal respectar.

Per exemple, a l'arrel d'un projecte:

```markdown
# Instruccions del projecte

- La interfície és a `src/` i les proves són a `tests/`.
- Abans de canviar una funció, revisa'n les proves existents.
- Executa `npm test` després de modificar codi.
- No editis els fitxers generats de `dist/`.
```

Codex pot carregar instruccions des d'un `AGENTS.md` global i des dels directoris del repositori. Un fitxer en una carpeta més específica pot afegir instruccions per a aquella part del projecte. Per això, les instruccions han de ser concretes, vigents i coherents.

`AGENTS.md` **no defineix per si mateix un agent amb un rol propi**. Dona context i regles als agents que treballen al projecte. Les tasques concretes —per exemple, «afegeix un filtre per estat»— es demanen al prompt de la sessió.

---

## 2. Agents especialitzats de Codex

Codex permet definir agents personalitzats per repartir feina en rols acotats, com ara explorar el repositori, revisar canvis o analitzar proves. Un agent personalitzat té un nom, una descripció i instruccions pròpies. Es pot desar per a un projecte a:

```text
.codex/agents/
```

Cada agent es configura en un fitxer TOML. Aquest repositori, per exemple, té l'agent `opt` a `.codex/agents/opt.toml`. Un agent revisor podria tenir una configuració com aquesta:

```toml
name = "revisor"
description = "Revisa canvis i identifica errors possibles."
developer_instructions = """
Revisa els canvis respecte dels requisits i les convencions del projecte.
Descriu primer les troballes importants i indica el fitxer i la línia.
No modifiquis fitxers.
"""
```

Després podem demanar a Codex que utilitzi el rol `revisor` en una revisió. Segons el client i la configuració, Codex també pot delegar subtasques a agents en paral·lel. Això és útil quan les feines són independents; dos agents que editen els mateixos fitxers poden interferir.

Les instruccions generals del projecte i el rol especialitzat tenen funcions diferents:

| Element | Per a què serveix | Exemple |
| --- | --- | --- |
| `AGENTS.md` | Regles i context compartits del repositori | Ordres de proves i carpetes que no s'han d'editar |
| `.codex/agents/revisor.toml` | Rol reutilitzable per a una tasca especialitzada | Revisar canvis sense editar |
| Prompt de la tasca | Objectiu concret d'aquesta feina | «Revisa el formulari de registre segons els criteris d'acceptació» |

---

## 3. Agents de GitHub Copilot

GitHub Copilot també permet definir agents personalitzats. A Visual Studio Code, els perfils d'agent del repositori es poden desar com a fitxers `.agent.md` dins de:

```text
.github/agents/
```

El fitxer combina metadades i instruccions en Markdown. Un exemple simplificat:

```markdown
---
name: Revisor
description: Revisa canvis i assenyala errors sense modificar el codi.
---

Comprova si els canvis compleixen els criteris d'acceptació.
Prioritza errors reproduïbles i indica el fitxer i la línia.
No editis cap fitxer.
```

El perfil pot configurar instruccions, eines disponibles i, segons el client, altres opcions com el model o els passos de traspàs (*handoffs*). La disponibilitat exacta varia entre VS Code, la línia d'ordres i altres entorns de GitHub Copilot.

GitHub també ofereix un **agent de programació al núvol**: se li pot assignar una tasca o una incidència, treballa en un entorn separat i pot preparar una branca i una petició d'integració (*pull request*) perquè l'equip la revisi. Aquest agent de feina al núvol no és el mateix que un perfil `.agent.md`: el perfil defineix un rol i les seves instruccions; l'agent al núvol executa una tasca en un flux de treball de GitHub.

| Plataforma o funció | Fitxer/lloc habitual | Funció |
| --- | --- | --- |
| Instruccions del repositori | `AGENTS.md` | Context i convencions aplicables a les tasques |
| Agent personalitzat de Codex | `.codex/agents/nom.toml` | Rol especialitzat amb instruccions en TOML |
| Agent personalitzat de Copilot | `.github/agents/nom.agent.md` | Perfil d'agent de Copilot amb instruccions en Markdown |
| Agent de programació al núvol de GitHub | Incidència o tasca assignada a l'agent | Execució remota que pot acabar en una pull request |

Els formats no són intercanviables: Codex espera la seva configuració TOML per als rols personalitzats; Copilot utilitza perfils Markdown `.agent.md` al directori `.github/agents/`.

---

## 4. Desenvolupament guiat per especificacions

El desenvolupament guiat per especificacions, o *Spec-Driven Development* (SDD), comença definint què ha de fer el producte i per què abans de demanar a l'agent que implementi. L'especificació serveix de referència per al pla, les tasques i la verificació.

Un flux habitual és:

1. **Especificar:** descriure la necessitat, les persones usuàries, els comportaments esperats i què queda fora de l'abast.
2. **Aclarir:** detectar ambigüitats i decidir casos límit abans de dissenyar la solució.
3. **Planificar:** triar una aproximació tècnica compatible amb el projecte.
4. **Desglossar:** convertir el pla en tasques petites, ordenades i comprovables.
5. **Implementar:** fer les tasques i afegir o adaptar proves.
6. **Verificar i revisar:** comprovar els criteris d'acceptació, executar les proves pertinents i revisar els canvis.

No totes les feines necessiten totes les fases amb el mateix detall. Corregir un error petit pot requerir només una reproducció, una prova i un canvi; una funcionalitat gran es beneficia d'una especificació i un pla revisables.

### Exemple: filtrar tasques per estat

**Requisit:** «La persona usuària pot filtrar les tasques per estat».

Abans d'implementar, concretem els comportaments:

- Quins estats hi ha: pendents, en curs i acabades?
- Què es mostra si no hi ha cap tasca per a l'estat triat?
- El filtre s'aplica al moment o després de prémer un botó?
- Es pot tornar a veure totes les tasques?

Després definim criteris d'acceptació, per exemple: «Quan se selecciona “En curs”, només es mostren tasques en curs» i «Quan no n'hi ha cap, es mostra un missatge d'estat buit». El pla pot identificar la interfície i la lògica que cal modificar; les tasques poden separar el control del filtre, la filtració i les proves.

Aquest ordre ajuda a evitar que l'agent ompli buits amb suposicions. Si descobreix una ambigüitat durant la feina, cal tornar a aclarir el requisit i actualitzar els artefactes afectats.

### Spec Kit

GitHub Spec Kit és una eina oberta per donar suport a fluxos SDD amb diversos agents de programació. El seu procés principal crea artefactes que es van alimentant entre fases: **especificació → pla → tasques → implementació**. Segons la versió i la integració, hi pot haver fases addicionals d'aclariment, anàlisi o convergència.

Spec Kit és una opció, no un requisit per fer SDD. També podem seguir el procés amb documents Markdown del projecte i instruccions clares a l'agent.

---

## 5. Donar una tasca clara a un agent

Una petició útil concreta el resultat esperat i el context necessari. Per exemple:

```text
Implementa el filtre de tasques per estat segons els criteris de docs/spec-filtre.md.
Abans de canviar codi, revisa l'estructura i les proves existents.
No canviïs l'esquema de la base de dades.
Executa les proves relacionades i resumeix els fitxers modificats i els resultats.
```

Per a una tasca real, indica:

- el comportament o problema que cal resoldre;
- els criteris d'acceptació observables;
- els fitxers, tecnologies o límits importants;
- com es pot verificar el resultat;
- què ha de retornar l'agent: canvis, revisió, pla o explicació.

Evita instruccions vagues com «millora l'aplicació» si no expliques què vol dir millorar-la. L'agent pot proposar una interpretació, però cal revisar-la abans de donar-la per bona.

---

## 6. Revisió, seguretat i responsabilitat

Abans d'acceptar una feina d'un agent:

1. Llegeix el resum i inspecciona el diff.
2. Comprova que els canvis resolen els criteris demanats i no n'han alterat d'altres.
3. Executa les proves pertinents i inspecciona errors o avisos.
4. Revisa dependències, dades i accions externes que l'agent hagi proposat.
5. Demana una correcció concreta si falta evidència o hi ha un comportament incorrecte.

No comparteixis claus, contrasenyes ni dades personals en prompts o fitxers d'instruccions. Dona a l'agent només els permisos necessaris per a la tasca. Una sortida convincent no és una prova que el codi sigui correcte: cal contrastar-la amb el repositori i els criteris.

---

## Checklist ràpid

- Les instruccions persistents són a `AGENTS.md` i descriuen regles del projecte.
- Els rols especialitzats estan definits en el format de la plataforma corresponent.
- La tasca indica resultats esperats i límits concrets.
- Les ambigüitats importants s'han aclarit abans d'implementar.
- El pla i les tasques són prou petites per revisar-les.
- Els canvis s'han inspeccionat i verificat amb proves pertinents.
- Una persona ha revisat i acceptat el resultat.

## Resum del bloc

La programació agèntica combina instruccions persistents, rols especialitzats i tasques ben delimitades. `AGENTS.md` aporta context al repositori; Codex i GitHub Copilot tenen formats propis per als agents especialitzats; SDD ordena el treball des del comportament desitjat fins a la implementació i la verificació. L'agent accelera la feina, mentre que les persones defineixen l'objectiu i validen el resultat.

## Recursos oficials

- [Codex: instruccions amb `AGENTS.md`](https://developers.openai.com/cookbook/examples/codex/codex_prompting_guide)
- [Codex: subagents personalitzats](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [GitHub Copilot: perfils d'agents personalitzats](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-custom-agents)
- [GitHub Spec Kit](https://github.github.com/spec-kit/)
