# Bloc 6: Clean code — escriure codi fàcil de llegir i mantenir

## 1. Comencem per una situació

Imagina que una companya et demana que canviïs el càlcul del preu d'una comanda. Obres el fitxer i trobes això:

```javascript
function p(o) {
  let t = 0;
  for (let i = 0; i < o.p.length; i++) {
    if (o.p[i].a === true) {
      t += o.p[i].q * o.p[i].p;
    }
  }
  if (o.c === 'CAT') t = t * 1.21;
  if (o.d) t = t - t * o.d;
  return t;
}
```

Potser el codi funciona. Però, abans de canviar-lo, has de descobrir què volen dir `p`, `a`, `q`, `c` i `d`, en quin ordre s'apliquen els càlculs i què representa el resultat. Això fa que cada canvi sigui més lent i més arriscat.

**Clean code** és una manera de treballar perquè el codi expressi la seva intenció i sigui fàcil de llegir, modificar i comprovar. No és una estètica universal ni vol dir que tot hagi de tenir poques línies. El criteri principal és que una altra persona pugui entendre el codi amb l'esforç raonable.

> **Idea clau**
>
> Escriure codi és també escriure per a qui el llegirà després: tu mateixa d'aquí a uns mesos o una altra persona de l'equip.

## 2. Aprendre a veure el problema

Abans de canviar codi, descriu què et costa entendre. Alguns senyals habituals són:

- Noms tan curts o genèrics que cal endevinar què representen.
- Una funció que valida dades, calcula, desa a la base de dades i actualitza la interfície.
- La mateixa regla copiada en diversos llocs.
- Condicions molt llargues o imbricades que amaguen el cas important.
- Comentaris que expliquen línia per línia el que ja diu el codi.
- Nombres o textos amb significat de negoci escampats pel programa.
- Codi antic comentat que ja no s'executa.

Aquests senyals no demostren automàticament que el codi sigui dolent. Són pistes per fer preguntes: **què significa?**, **quines responsabilitats barreja?**, **què passaria si canviéssim aquesta regla?**

## 3. Donar noms que expliquin la intenció

Un nom útil diu què representa una dada o què fa una funció. Com més llarga sigui la vida o més gran l'àmbit d'una variable, més important és que el nom sigui clar.

```javascript
// Costa d'interpretar
const d = 0.1;
const x = subtotal - subtotal * d;

// Explica la regla
const descompte = 0.1;
const preuAmbDescompte = subtotal - subtotal * descompte;
```

Els noms de funcions solen començar amb un verb perquè indiquen una acció: `calcularTotal`, `validarAdreca`, `desarComanda`. Els noms de dades acostumen a ser noms o expressions nominals: `preuAmbImpostos`, `adrecaDeLliurament`.

Un nom descriptiu no ha d'explicar cada detall. Busca el nivell just: `preuFinal` pot ser suficient si el context és clar; `x` gairebé mai no ho és fora d'un càlcul matemàtic molt local.

## 4. Fer que cada funció expliqui una tasca

Una funció es llegeix millor quan té una responsabilitat coherent i es pot descriure amb una frase. No és una regla de recompte de línies: una funció de quinze línies pot ser clara i una de tres pot amagar una acció difícil d'entendre.

```javascript
function calcularSubtotal(productes) {
  let subtotal = 0;

  for (const producte of productes) {
    if (producte.actiu) {
      subtotal += producte.quantitat * producte.preuUnitari;
    }
  }

  return subtotal;
}
```

El nom i els paràmetres expliquen què rep la funció i què calcula. La funció retorna un resultat; no desa res ni modifica la pantalla. Això permet entendre-la i provar-la sense haver d'aixecar la resta de l'aplicació.

Si una funció fa diverses coses, separa-les quan cada part representi una decisió o una tasca pròpia. Per exemple, validar una comanda, calcular-ne l'import i desar-la són responsabilitats diferents. Però no creïs funcions només per moure una línia: l'extracció ha de millorar la lectura o permetre reutilitzar/provar una regla.

## 5. Reduir les condicions difícils de llegir

Les condicions són més comprensibles quan el nom de les dades i la forma de la decisió són explícits.

```javascript
// Què vol dir aquest 1 i aquest 18?
if (usuari.actiu === 1 && usuari.edat >= 18) {
  mostrarContingut();
}
```

```javascript
const usuariPotAccedir = usuari.actiu && usuari.edat >= EDAT_MINIMA;

if (usuariPotAccedir) {
  mostrarContingut();
}
```

Quan una funció té casos d'error al principi, les sortides anticipades poden evitar diversos nivells de `if`:

```javascript
function calcularDescompte(comanda) {
  if (!comanda) {
    return 0;
  }

  if (comanda.total < TOTAL_MINIM_PER_DESCOMPTE) {
    return 0;
  }

  return comanda.total * PERCENTATGE_DESCOMPTE;
}
```

Les sortides anticipades ajuden quan deixen el cas principal a la vista. Si fan que sigui difícil saber quines sortides són possibles, documenta millor el contracte o reorganitza la funció.

## 6. Evitar la duplicació sense crear abstraccions inútils

Si copies una regla, després cal recordar de canviar totes les còpies. Per exemple:

```javascript
const preuAmbDescompteA = preuA - preuA * 0.1;
const preuAmbDescompteB = preuB - preuB * 0.1;
```

Podem donar un nom a la regla i reutilitzar-la:

```javascript
const PERCENTATGE_DESCOMPTE = 0.1;

function aplicarDescompte(preu) {
  return preu - preu * PERCENTATGE_DESCOMPTE;
}

const preuAmbDescompteA = aplicarDescompte(preuA);
const preuAmbDescompteB = aplicarDescompte(preuB);
```

Ara bé, dues línies semblants no sempre representen la mateixa regla. Si les dues parts evolucionen per motius diferents, forçar-les dins d'una mateixa funció pot dificultar-ne la lectura. Abstreu-la quan la regla és realment comuna; no només perquè dues línies s'assemblen avui.

### Reutilitzar codi en una aplicació Emeset

En un projecte amb Emeset, la reutilització també depèn d'on es comparteix el comportament. Emeset permet definir controladors com a mètodes de classes, passar-hi el contenidor i utilitzar middleware en rutes. Això ens dona tres llocs possibles per posar una lògica comuna:

1. **Mètode privat d'un controlador:** quan només el comparteixen accions d'aquell controlador.
2. **Servei compartit:** quan la mateixa operació o regla de negoci s'utilitza des de diversos controladors.
3. **Middleware compartit:** quan volem executar una comprovació abans de diverses rutes, per exemple validar una sessió o permisos.

No són tres maneres intercanviables de fer el mateix. Tria el lloc segons qui necessita la lògica i quin tipus de responsabilitat té.

#### 1. Mètode privat dins del controlador

Suposem que tenim dues accions del controlador `Bicicletes`: una mostra les bicicletes disponibles i l'altra les que són en manteniment. Totes dues obtenen el model, cerquen per estat i preparen la mateixa plantilla.

**Abans: codi repetit en dues accions**

```php
<?php

namespace App\Controllers;

class Bicicletes
{
    public function disponibles($request, $response, $container)
    {
        $model = $container->get("bicicletes");
        $bicicletes = $model->cercarPerEstat("disponible");

        $response->set("bicicletes", $bicicletes);
        $response->setTemplate("bicicletes.php");

        return $response;
    }

    public function manteniment($request, $response, $container)
    {
        $model = $container->get("bicicletes");
        $bicicletes = $model->cercarPerEstat("manteniment");

        $response->set("bicicletes", $bicicletes);
        $response->setTemplate("bicicletes.php");

        return $response;
    }
}
```

Les dues accions són mètodes públics perquè les rutes els han de poder invocar. La part comuna, en canvi, només és un detall intern d'aquest controlador: no cal que altres classes la cridin.

**Després: extreure el mètode comú**

```php
<?php

namespace App\Controllers;

class Bicicletes
{
    public function disponibles($request, $response, $container)
    {
        return $this->llistarPerEstat(
            $response,
            $container,
            "disponible"
        );
    }

    public function manteniment($request, $response, $container)
    {
        return $this->llistarPerEstat(
            $response,
            $container,
            "manteniment"
        );
    }

    private function llistarPerEstat($response, $container, $estat)
    {
        $model = $container->get("bicicletes");
        $bicicletes = $model->cercarPerEstat($estat);

        $response->set("bicicletes", $bicicletes);
        $response->setTemplate("bicicletes.php");

        return $response;
    }
}
```

`private` vol dir que només els mètodes d'aquesta classe poden cridar `llistarPerEstat`. Cada acció pública indica quin estat vol mostrar; el mètode privat concentra els passos que són iguals. Així, si més endavant canviem la plantilla o la manera de preparar la resposta, ho fem en un sol lloc.

Aquesta refactorització s'anomena **Extract Method**: seleccionem un fragment amb una tasca identificable, el convertim en un mètode i li posem un nom que expliqui què fa. També redueix duplicació (DRY), perquè els passos compartits només es mantenen en un lloc.

En una aplicació Emeset, les rutes poden apuntar a mètodes públics de la classe, per exemple:

```php
$app->get("bicicletes/disponibles", [\App\Controllers\Bicicletes::class, "disponibles"]);
$app->get("bicicletes/manteniment", [\App\Controllers\Bicicletes::class, "manteniment"]);
```

Per a un CRUD —crear, consultar, actualitzar i eliminar— és habitual agrupar accions relacionades en un controlador com `Bicicletes`. Això no vol dir posar-hi tota la lògica de l'aplicació: el controlador coordina la petició i la resposta; les operacions de dades continuen al model i les regles de negoci compartides poden anar a un servei.

#### 2. Servei compartit entre controladors

Si una mateixa operació es necessita, per exemple, tant al controlador `Bicicletes` com al controlador `Reserves`, no l'amaguis com a mètode privat d'un dels dos. Un **servei** és una classe amb una responsabilitat de l'aplicació que diversos controladors poden utilitzar.

Exemple conceptual: `BicicletesService` rep el model pel constructor i ofereix una operació reutilitzable:

```php
<?php

namespace App\Services;

class BicicletesService
{
    private $model;

    public function __construct($model)
    {
        $this->model = $model;
    }

    public function llistarPerEstat($estat)
    {
        return $this->model->cercarPerEstat($estat);
    }
}
```

El contenidor de dependències pot construir el servei i proporcionar-li el model. Després, els controladors el demanen al contenidor. Així no cal que cada controlador decideixi com crear el model ni que dupliqui la regla. La configuració concreta depèn de com estigui definit el contenidor del projecte Emeset.

En Emeset, el contenidor també es pot configurar perquè construeixi controladors amb les seves dependències. Això és **injecció de dependències**: una classe rep els objectes que necessita en comptes de crear-los directament dins seu. Facilita substituir dependències i provar una classe amb versions controlades dels seus col·laboradors. Consulta la [documentació del paquet Emeset](https://packagist.org/packages/emeset/emeset) i la configuració del contenidor del projecte per veure la sintaxi de la versió que utilitzeu.

#### 3. Middleware compartit entre rutes

El **middleware** s'executa abans (i, segons el disseny, també després) del controlador d'una ruta. És adequat per a comprovacions transversals, com ara verificar que la persona usuària ha iniciat sessió o que té un rol determinat. Si diverses rutes requereixen la mateixa comprovació, podem associar-hi el mateix middleware:

```php
$app->get("bicicletes/crear", [\App\Controllers\Bicicletes::class, "crear"], ["auth"]);
$app->post("bicicletes/desar", [\App\Controllers\Bicicletes::class, "desar"], ["auth"]);
```

Aquí `auth` representa el middleware d'autenticació registrat al projecte. El controlador no ha de repetir la comprovació d'inici de sessió. El middleware protegeix les rutes; el controlador continua ocupant-se de la seva acció concreta. L'autenticació respon «qui ha iniciat sessió?»; l'autorització respon «pot fer aquesta acció?». Si cal, són comprovacions diferents.

**Com decidir-ho?**

| La lògica... | Lloc probable |
| --- | --- |
| Només la comparteixen mètodes d'un controlador | Mètode `private` d'aquell controlador |
| És una operació o regla de negoci reutilitzada per diversos controladors | Servei compartit al contenidor |
| S'ha d'executar abans de diverses rutes com a comprovació transversal | Middleware |

Extreure codi és útil quan clarifica qui n'és responsable i evita que una regla compartida es dispersi. Si la nova classe només afegeix indirection i cap reutilització o claredat, mantén el codi al lloc on s'entén millor.

## 7. Fer visibles les regles importants

Un valor fixat al codi pot ser una dada tècnica o una regla del domini. Si té significat per al negoci, posa-li un nom que expliqui aquest significat.

```javascript
// El significat de 21 no és evident.
const total = subtotal * 1.21;
```

```javascript
const TIPUS_IVA_GENERAL = 0.21;
const total = subtotal * (1 + TIPUS_IVA_GENERAL);
```

Una constant no és millor només perquè es digui constant. `const x = 21` continua sent opac. El nom és el que explica per què aquest valor és aquí.

## 8. Escriure comentaris que afegeixin context

El primer recurs per explicar què fa el codi és millorar-ne els noms i l'estructura. Un comentari com aquest repeteix l'operació:

```javascript
// Incrementa el comptador en una unitat.
comptador++;
```

Un comentari és més valuós quan explica una decisió que no es dedueix fàcilment del codi:

```javascript
// El proveïdor només accepta imports en cèntims i arrodoneix cap avall.
const importEnCentims = Math.floor(importEnEuros * 100);
```

Si el comentari deixa d'explicar una decisió vigent, actualitza'l o elimina'l. Els comentaris no s'executen i poden quedar desfasats.

## 9. Gestionar errors de manera clara

No amaguis un error retornant un valor que sembli correcte. Si el preu no és vàlid, retornar `0` podria fer pensar que el producte és gratuït.

```javascript
function calcularTotal(productes) {
  if (!Array.isArray(productes)) {
    throw new TypeError('La comanda ha de contenir una llista de productes.');
  }

  // Càlcul...
}
```

Tria una resposta coherent amb l'aplicació: mostrar un missatge a la persona usuària, retornar un resultat d'error explícit o llançar una excepció que una capa superior pugui gestionar. Evita capturar errors només per ignorar-los:

```javascript
try {
  await desarComanda(comanda);
} catch (error) {
  console.error('No s’ha pogut desar la comanda:', error);
  throw error;
}
```

Aquest exemple registra context útil i torna a propagar l'error. En una aplicació real, la capa que captura l'error ha de decidir com informar-ne sense exposar detalls interns o secrets.

## 10. Refactoritzar un exemple complet

Refactoritzar vol dir canviar l'estructura interna del codi sense canviar-ne el comportament observable. Ho fem en passos petits, comprovant que el resultat continua sent correcte.

### Abans

```javascript
function p(o) {
  let t = 0;
  for (let i = 0; i < o.p.length; i++) {
    if (o.p[i].a === true) {
      t += o.p[i].q * o.p[i].p;
    }
  }
  if (o.c === 'CAT') t = t * 1.21;
  if (o.d) t = t - t * o.d;
  return t;
}
```

### Després

```javascript
const TIPUS_IVA_GENERAL = 0.21;

function calcularSubtotal(productes) {
  let subtotal = 0;

  for (const producte of productes) {
    if (!producte.actiu) {
      continue;
    }

    subtotal += producte.quantitat * producte.preuUnitari;
  }

  return subtotal;
}

function afegirImpostos(subtotal, codiPais) {
  if (codiPais !== 'CAT') {
    return subtotal;
  }

  return subtotal * (1 + TIPUS_IVA_GENERAL);
}

function aplicarDescompte(total, percentatge) {
  if (!percentatge) {
    return total;
  }

  return total * (1 - percentatge);
}

function calcularTotalComanda(comanda) {
  const subtotal = calcularSubtotal(comanda.productes);
  const totalAmbImpostos = afegirImpostos(subtotal, comanda.codiPais);

  return aplicarDescompte(totalAmbImpostos, comanda.percentatgeDescompte);
}
```

Ara els noms expliquen la intenció; cada funció té una tasca identificable; les regles d'impostos i descompte es poden revisar per separat. Aquesta versió encara depèn de les regles simplificades de l'exemple (per exemple, tractar `CAT` com a condició fiscal). En una aplicació real, caldria confirmar aquestes regles amb els requisits del projecte abans de decidir el codi.

### Què hem fet?

1. Hem canviat abreviacions per noms que descriuen les dades.
2. Hem extret el càlcul del subtotal, els impostos i el descompte en funcions separades.
3. Hem donat nom al percentatge d'impostos.
4. Hem separat les regles perquè es puguin llegir i provar amb més facilitat.
5. Hem mantingut l'ordre del càlcul: subtotal, impostos i descompte.

No hem canviat l'objectiu del programa. La refactorització hauria de conservar els resultats per als casos vàlids. Abans d'aplicar canvis semblants en un projecte, concreta alguns exemples d'entrada i resultat esperat i comprova'ls després de cada pas.

## 11. Llegibilitat, format i eines

Una convenció consistent ajuda a llegir el codi, però no hi ha una única convenció universal per a tots els equips i llenguatges. En començar un projecte, seguiu la configuració existent o acordeu-ne una. Eviteu reformatejar tot un repositori com a part d'un canvi funcional petit: el diff es torna difícil de revisar.

En JavaScript, un formatador pot unificar espais, salts de línia i claus. Un linter com ESLint pot detectar patrons problemàtics i aplicar les regles que l'equip hagi configurat. Aquestes eines ajuden amb el format i alguns errors possibles, però no saben si un nom explica bé el domini ni si una abstracció fa el programa més fàcil d'entendre. El criteri humà continua sent necessari.

Una revisió de codi també pot preguntar:

- Puc entendre què fa aquesta funció només llegint el seu nom i el seu cos?
- Els noms representen conceptes reals del problema?
- Hi ha responsabilitats que s'han de separar?
- Les condicions i els errors tenen un comportament explícit?
- He afegit una abstracció que realment representa una regla compartida?
- El canvi conserva el comportament que ja funcionava?


## Checklist de revisió

- Els noms expliquen què representen sense abreviacions opaques.
- Cada funció té una responsabilitat coherent.
- Les regles compartides tenen un únic lloc quan realment són la mateixa regla.
- Les condicions i els casos d'error són fàcils de seguir.
- Les constants tenen noms amb significat, no només majúscules.
- Els comentaris expliquen context o decisions, no repeteixen el codi.
- El format és consistent amb el projecte.
- He comprovat que la refactorització conserva el comportament esperat.

## Resum

Clean code no és un concurs per escriure menys línies ni una recepta rígida. És una pràctica de comunicació: fer que la intenció del programa sigui visible, reduir sorpreses i facilitar canvis segurs. Comença per noms i estructura clars; després, millora una cosa cada vegada i comprova que el programa continuï fent el que havia de fer.

### Per ampliar

- [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html): exemple d'una guia d'estil per a un llenguatge concret.
- [ESLint: què és i què pot detectar](https://eslint.org/docs/latest/about): documentació de l'eina d'anàlisi estàtica per a JavaScript.
