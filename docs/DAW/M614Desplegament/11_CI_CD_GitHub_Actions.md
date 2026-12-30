# Bloc 11: CI/CD amb GitHub Actions

## Objectiu del bloc

Entendre la integració i el lliurament continus i automatitzar amb GitHub Actions les proves d'una aplicació Laravel amb Vue/Vite i el seu desplegament a un servidor Linux.

## 1. Què vol dir CI/CD?

**CI/CD** agrupa pràctiques per integrar canvis sovint, comprovar-los de manera automàtica i preparar o fer-ne el desplegament.

- **CI — Integració contínua (*Continuous Integration*):** cada canvi compartit activa comprovacions automàtiques, com ara instal·lar dependències, compilar i executar proves. L'objectiu és detectar errors aviat, abans d'integrar els canvis.
- **CD — Lliurament o desplegament continu (*Continuous Delivery/Deployment*):** després de les comprovacions, el projecte es prepara per publicar-se o es publica automàticament.

Hi ha dues maneres habituals d'entendre CD:

| Pràctica | Què passa després que CI passi? |
| --- | --- |
| **Lliurament continu** | El canvi queda preparat per publicar, però una persona autoritza el desplegament a producció. |
| **Desplegament continu** | El canvi que passa les comprovacions es publica automàticament a producció. |

En tots dos casos, l'equip pot configurar entorns i regles d'aprovació. «Continu» no vol dir publicar cada segon: vol dir que el procés és repetible i automatitzat quan hi ha canvis.

---

## 2. Què és GitHub Actions?

GitHub Actions és el servei d'automatització de GitHub. Un **workflow** és un procés escrit en YAML i desat a `.github/workflows/`. S'activa amb un esdeveniment del repositori —per exemple, obrir un pull request o fer `push` a `main`— i conté un o més **jobs**. Cada job s'executa en un *runner* i està format per **steps**, que poden executar ordres o utilitzar accions reutilitzables.

| Concepte | Exemple |
| --- | --- |
| Esdeveniment (*event*) | `pull_request` o `push` |
| Workflow | `ci-cd.yml` |
| Job | `build` o `deploy` |
| Runner | `ubuntu-latest` |
| Step | Executar `php artisan test` o `npm run build` |
| Acció | `actions/checkout@v7` |

---

## 3. CI per a Laravel, Vue i Vite

En aquest exemple, Laravel és el backend PHP i Vue és la interfície JavaScript. Vite compila els fitxers de Vue i CSS per a producció. El workflow s'executa en pull requests cap a `main` i en cada `push` a `main`.

Crea `.github/workflows/ci.yml`:

```yaml
name: CI Laravel i Vue

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-build:
    runs-on: ubuntu-latest
    env:
      APP_ENV: testing
      DB_CONNECTION: sqlite
      DB_DATABASE: ":memory:"
    steps:
      - name: Descarrega el repositori
        uses: actions/checkout@v7

      - name: Prepara PHP i Composer
        uses: shivammathur/setup-php@v2
        with:
          php-version: "8.3"
          extensions: mbstring, pdo_sqlite
          tools: composer:v2

      - name: Prepara Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "22"

      - name: Instal·la dependències PHP
        run: composer install --no-interaction --prefer-dist

      - name: Prepara la clau de Laravel per a les proves
        run: cp .env.example .env && php artisan key:generate

      - name: Instal·la dependències JavaScript
        run: npm ci

      - name: Executa les proves de Laravel
        run: php artisan test

      - name: Compila els assets de Vue amb Vite
        run: npm run build
```

El projecte ha de tenir `composer.lock` i `package-lock.json` versionats perquè les instal·lacions siguin reproduïbles. L'exemple assumeix que `php artisan test` funciona amb SQLite en memòria i que `npm run build` està configurat al `package.json`. Cal ajustar versions, extensions PHP i base de dades de proves al projecte real.

### Què comprovem?

1. `composer install` instal·la les dependències PHP declarades al lockfile.
2. `npm ci` instal·la les dependències JavaScript exactes del lockfile.
3. `php artisan test` executa les proves de Laravel.
4. `npm run build` comprova que Vue i Vite poden generar els assets de producció.

Si una ordre falla, GitHub marca CI com a fallida. A **Actions**, obre el run i consulta el log del step vermell. Es pot protegir `main` perquè els pull requests necessitin passar CI abans de poder-se integrar.

---

## 4. CD amb GitHub Actions i SSH

Laravel necessita PHP al servidor i, habitualment, una base de dades. Per tant, GitHub Pages no és una destinació adequada per publicar una aplicació Laravel. En aquest exemple, Actions desplega a un servidor Linux per SSH. El servidor ja té una versió compatible de PHP i les extensions necessàries, una base de dades configurada, el directori arrel del web apuntant a `public/` i una carpeta de destinació amb `.env` i `storage/`, accessible per l'usuari de desplegament. Composer i Node/npm s'utilitzen al runner per preparar el codi que s'envia.

Per garantir que el deploy només comenci després de les proves, CI i CD es defineixen en **un mateix workflow** amb dos jobs: `ci` i `deploy`. El segon depèn del primer amb `needs: ci` i només s'executa després d'un `push` a `main`.

### Preparar els valors de desplegament

A **Settings → Environments**, crea l'entorn `production`. Afegeix-hi aquestes variables i un secret:

| Nom | Tipus | Valor |
| --- | --- | --- |
| `DEPLOY_HOST` | Variable | Nom DNS o IP del servidor |
| `DEPLOY_USER` | Variable | Usuari SSH amb accés només a l'aplicació |
| `DEPLOY_PATH` | Variable | Ruta absoluta de l'aplicació al servidor, per exemple `/var/www/exemple` |
| `DEPLOY_KNOWN_HOSTS` | Variable | Clau pública del servidor per verificar-ne la identitat |
| `DEPLOY_SSH_KEY` | Secret | Clau privada dedicada a aquest desplegament |

La clau pública corresponent s'instal·la al `authorized_keys` de l'usuari del servidor. Verifica la clau d'host del servidor per un canal de confiança abans d'afegir-la a `DEPLOY_KNOWN_HOSTS`; no confiïs cegament en una clau obtinguda durant el mateix workflow. No pugis mai la clau privada ni el `.env` al repositori.

### Workflow combinat de CI i CD

Aquest és el workflow complet per a la pràctica. Substitueix l'exemple `ci.yml` anterior per aquest fitxer `.github/workflows/ci-cd.yml`; no mantinguis dos workflows que executin la mateixa CI.

```yaml
name: CI i CD Laravel + Vue

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  ci:
    runs-on: ubuntu-latest
    env:
      APP_ENV: testing
      DB_CONNECTION: sqlite
      DB_DATABASE: ":memory:"
    steps:
      - name: Descarrega el repositori
        uses: actions/checkout@v7

      - name: Prepara PHP i Composer
        uses: shivammathur/setup-php@v2
        with:
          php-version: "8.3"
          extensions: mbstring, pdo_sqlite
          tools: composer:v2

      - name: Prepara Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "22"

      - name: Instal·la dependències PHP
        run: composer install --no-interaction --prefer-dist

      - name: Prepara la clau de Laravel per a les proves
        run: cp .env.example .env && php artisan key:generate

      - name: Instal·la dependències JavaScript
        run: npm ci

      - name: Executa les proves de Laravel
        run: php artisan test

      - name: Compila els assets de Vue amb Vite
        run: npm run build

  deploy:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: ci
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Descarrega el repositori
        uses: actions/checkout@v7

      - name: Prepara PHP i Composer
        uses: shivammathur/setup-php@v2
        with:
          php-version: "8.3"
          extensions: mbstring
          tools: composer:v2

      - name: Prepara Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "22"

      - name: Instal·la dependències de producció i compila Vue
        run: |
          composer install --no-dev --no-interaction --prefer-dist --optimize-autoloader
          npm ci
          npm run build

      - name: Configura SSH
        env:
          DEPLOY_SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
          DEPLOY_KNOWN_HOSTS: ${{ vars.DEPLOY_KNOWN_HOSTS }}
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$DEPLOY_SSH_KEY" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          printf '%s\n' "$DEPLOY_KNOWN_HOSTS" > ~/.ssh/known_hosts
          chmod 600 ~/.ssh/known_hosts

      - name: Copia els fitxers al servidor
        env:
          DEPLOY_HOST: ${{ vars.DEPLOY_HOST }}
          DEPLOY_USER: ${{ vars.DEPLOY_USER }}
          DEPLOY_PATH: ${{ vars.DEPLOY_PATH }}
        run: |
          rsync -az --exclude='.git/' --exclude='.env' --exclude='node_modules/' --exclude='storage/' ./ "$DEPLOY_USER@$DEPLOY_HOST:$DEPLOY_PATH/"

      - name: Executa les tasques de publicació al servidor
        env:
          DEPLOY_HOST: ${{ vars.DEPLOY_HOST }}
          DEPLOY_USER: ${{ vars.DEPLOY_USER }}
          DEPLOY_PATH: ${{ vars.DEPLOY_PATH }}
        run: |
          ssh "$DEPLOY_USER@$DEPLOY_HOST" "cd '$DEPLOY_PATH' && php artisan migrate --force && php artisan optimize"
```

### Recorregut del CD

- El job `deploy` espera que `ci` acabi correctament gràcies a `needs: ci`.
- La condició `if` limita el desplegament a un `push` a `main`; els pull requests només executen CI.
- Actions instal·la dependències de producció i construeix els assets de Vue amb Vite.
- `rsync` copia el codi i els assets, però preserva `.env` i `storage/` del servidor.
- SSH executa les migracions i optimitza Laravel. `--force` permet executar migracions en entorn de producció sense una confirmació interactiva.
- El job usa secrets i variables de l'entorn `production`; s'hi pot afegir l'aprovació d'una persona abans de desplegar.

Aquest exemple és una pràctica didàctica de desplegament directe a una carpeta. En una aplicació real, cal planificar còpies de seguretat, compatibilitat de migracions i recuperació si el desplegament falla. Un patró més robust publica cada versió en una carpeta `releases/` i després canvia un enllaç simbòlic a la versió activa. També cal adaptar extensions PHP, permisos, serveis de cua i processos de frontend al projecte.

---

## 5. CI i CD en pull requests i branques

Un flux de treball típic és:

1. Crear una branca per a una tasca.
2. Fer `push` de la branca i obrir un pull request cap a `main`.
3. CI instal·la les dependències de Composer i npm, executa les proves de Laravel i compila Vue/Vite.
4. Corregir els errors i esperar que CI torni a passar.
5. Revisar i integrar el pull request.
6. Després d'un `push` a `main`, CD desplega al servidor només si CI ha passat.

La CI respon «el canvi passa les comprovacions configurades?». El CD respon «com publiquem el resultat validat de manera repetible?». Cap dels dos substitueix la revisió del canvi, i les comprovacions automàtiques només cobreixen els casos que hem configurat.

---

## 6. Problemes habituals

| Símptoma | Què cal revisar |
| --- | --- |
| El workflow no s'activa | La ruta del YAML és `.github/workflows/`, la sintaxi YAML i les branques de `on` |
| Composer falla | Versió de PHP, extensions requerides, `composer.lock` i compatibilitat de dependències |
| `npm ci` falla | `package-lock.json` està versionat i correspon al `package.json` |
| Les proves fallen a SQLite | Extensió `pdo_sqlite`, configuració de proves i migracions necessàries |
| `npm run build` falla | Configuració de Vite/Vue, fitxers d'entrada i dependències de `package.json` |
| SSH demana confirmar host | `DEPLOY_KNOWN_HOSTS` no inclou la clau d'host verificada del servidor |
| `rsync` dona permís denegat | Clau privada del secret, clau pública a `authorized_keys`, usuari i permisos de `DEPLOY_PATH` |
| Laravel no troba `.env` o `storage` | Confirma que existeixen al servidor i que `rsync` els exclou de la còpia |
| Migració falla | Estat de la base de dades, credencials de producció al servidor i compatibilitat de la migració |

---

## Checklist ràpid

- El workflow és dins de `.github/workflows/` i té extensió `.yml` o `.yaml`.
- Els esdeveniments i les branques que l'activen són els previstos.
- CI construeix el projecte i executa comprovacions útils.
- El job de desplegament depèn de CI i només s'activa per a la branca desitjada.
- Els permisos de GitHub Actions són els mínims necessaris.
- Les credencials no estan escrites al workflow.
- S'ha revisat el resultat a **Actions** i s'ha comprovat l'aplicació desplegada.

## Resum del bloc

CI integra comprovacions automàtiques als canvis del repositori. CD utilitza el resultat validat per preparar o publicar una versió. Amb GitHub Actions, els workflows YAML defineixen quan s'executen jobs i steps; en aquest exemple, els pull requests proven Laravel i compilen Vue/Vite, i els canvis integrats a `main` es despleguen per SSH a un servidor amb PHP.

## Recursos oficials

- [GitHub Actions: entendre els workflows](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [GitHub Actions: sintaxi dels workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub Actions: entorns de desplegament](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments)
- [GitHub Actions: secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
- [Laravel: desplegament](https://laravel.com/php/docs/deployment)
- [Laravel: compilar assets amb Vite](https://laravel.com/php/docs/vite)
- [GitHub Action setup-php](https://github.com/shivammathur/setup-php)
