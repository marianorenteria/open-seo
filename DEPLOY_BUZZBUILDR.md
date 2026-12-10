# Despliegue de este fork en Cloudflare

Este fork (`marianorenteria/open-seo`) se despliega a la cuenta de Cloudflare de Mariano desde GitHub Actions. El token de la API no sale de los secretos del repositorio y no hace falta un `alchemy login` en una laptop.

El workflow se llama **Deploy self-host**. Solo corre en `main` de este repositorio. Lánzalo a mano desde Actions. Un push a `main` también despliega si la variable `SELFHOST_DEPLOY_ON_PUSH` vale `true`.

La app queda en `https://open-seo-selfhost.<subdominio>.workers.dev`, con cuentas de email y contraseña (`AUTH_MODE=password`). No hay dominio propio: la zona de buzzbuildr.com todavía no está en esta cuenta. Cuando lo esté, se puede añadir `CUSTOM_DOMAIN` en un cambio aparte. Cada deploy quita los dominios que esa variable no nombra, así que no lo agregues a mano en el dashboard.

## Antes del primer deploy

En el dashboard de Cloudflare, en esta cuenta:

1. Activa **R2**. La primera vez pide un método de pago, aunque el uso se quede en el tramo gratis. Si R2 no está activado, el deploy falla al crear el bucket.
2. Pasa a **Workers Paid**. En el plan Free una auditoría de sitio se corta alrededor de las 40 páginas, y la visibilidad en IA falla igual. El workflow no comprueba el plan: si la cuenta sigue en Free, el deploy avisa y publica con el límite de 50 subrequests.
3. Abre **Workers & Pages** una vez para crear el subdominio `workers.dev`. Sin eso el deploy falla con "You need a workers.dev subdomain".

## Secretos

Settings → Secrets and variables → Actions → Secrets.

| Nombre                 | Obligatorio | Valor                                                         |
| ---------------------- | ----------- | ------------------------------------------------------------- |
| `CLOUDFLARE_API_TOKEN` | sí          | Token de API de esta cuenta. Permisos abajo.                  |
| `TREG_API_TOKEN`       | no          | Token de [treg.to](https://treg.to), cuando exista la cuenta. |

Si `TREG_API_TOKEN` no está, el deploy termina igual. Las llamadas de datos SEO fallan hasta que crees el secreto y vuelvas a lanzar el workflow. No configures `DATAFORSEO_API_KEY`.

Ni el token ni la variable del account id pueden llevar espacios o un salto de línea al final. El workflow lo rechaza.

## Variables

En la pestaña Variables, no en Secrets. El account id no es un secreto.

| Nombre                    | Obligatorio | Valor                                                                                                      |
| ------------------------- | ----------- | ---------------------------------------------------------------------------------------------------------- |
| `CLOUDFLARE_ACCOUNT_ID`   | sí          | 32 caracteres hexadecimales. Workers & Pages → Account details.                                            |
| `WORKERS_SUBDOMAIN`       | no          | El subdominio completo, por ejemplo `buzzbuildr.workers.dev`. Si falta, el deploy lo lee de la cuenta.     |
| `SELFHOST_DEPLOY_ON_PUSH` | no          | `true` para desplegar en cada push a `main`. Déjala sin crear hasta que exista la cuenta de administrador. |

Un push que solo toca markdown, `docs/` o `web/` no despliega, aunque la variable esté en `true`.

## Permisos del token

My Profile → API Tokens → Create Custom Token. Recurso de cuenta: solo esta cuenta.

Edit:

- Workers Scripts (cubre Workers, Workflows y Durable Objects; Alchemy no tiene un permiso aparte llamado Workflows)
- Workers KV Storage
- Workers R2 Storage
- D1
- Secrets Store
- Browser Rendering (el worker de auditorías declara el binding Browser)

Read:

- Account Settings (leer el subdominio `workers.dev`)

Secrets Store tiene que ser **Edit**. En cada corrida Alchemy sube un worker temporal para leer el token del state store, y Cloudflare exige Edit para colgarle ese secreto. Con solo Read el error es "Secrets store binding authorization failed".

No hacen falta Access, DNS ni permisos de zona. El login es con contraseña, y no hay dominio propio.

## Estado entre deploys

El estado de Alchemy no vive en el runner ni en un artifact de GitHub. El stack ya usa `Cloudflare.state()`: un worker `alchemy-state-store` (Durable Object con SQLite) en la cuenta, con el token y la clave de cifrado en el Secrets Store.

GitHub Actions pone `CI=true`. En CI, `alchemy deploy` no crea ese store si falta. El workflow corre antes `pnpm alchemy cloudflare bootstrap`. La primera vez lo crea. Si ya existe, lo adopta y solo refresca las credenciales. No hace un store nuevo por corrida.

El stage es siempre `selfhost`. Un redeploy actualiza los mismos Workers (`open-seo-selfhost` y `open-seo-selfhost-audit`), la base D1, los KV y el bucket R2, y aplica las migraciones de `drizzle/sqlite`. El secreto de sesión se genera en el primer deploy y se guarda en ese estado. Los redeploys no cierran las sesiones.

No borres el worker `alchemy-state-store` ni vacíes el Secrets Store. Sin ese estado, el siguiente deploy no reconoce los recursos y puede intentar crear otros con el mismo nombre. Cloudflare permite un solo Secrets Store por cuenta: el bootstrap lo adopta si ya hay uno y no borra secretos ajenos.

El store es de la cuenta, no de este repo. Otro proyecto Alchemy en la misma cuenta comparte el worker y separa sus datos por stack y stage.

## Primer deploy

1. Crea `CLOUDFLARE_API_TOKEN` y `CLOUDFLARE_ACCOUNT_ID`.
2. Actions → Deploy self-host → Run workflow, rama `main`.
3. Al terminar, abre la URL del log. Si definiste `WORKERS_SUBDOMAIN`, el job también la imprime: `https://open-seo-selfhost.<subdominio>.workers.dev`.
4. Crea la cuenta de administrador en ese momento. El registro se cierra cuando existe el primer usuario. Hasta entonces, cualquiera que tenga la URL puede quedarse con la instalación.
5. Abre `https://<esa-url>/api/health`.

Después de esa cuenta, si quieres, crea `SELFHOST_DEPLOY_ON_PUSH` con valor `true`.

## Sync con upstream

El workflow **Sync upstream** corre los lunes a las 15:00 UTC y también a mano. Abre un pull request con `main` de [every-app/open-seo](https://github.com/every-app/open-seo). No lo fusiona y no despliega.

La rama `sync/upstream` se reescribe desde `main` de este fork en cada corrida. No subas otros commits ahí.

Revisa el PR antes de mergear. Este fork deja pasar un deploy sin token de treg (`OPENSEO_ALLOW_MISSING_SEO_CREDENTIALS=1`, solo en el workflow). Si upstream toca el preflight o `deploy/alchemy/alchemy.run.ts`, el sync puede fallar con un conflicto y no abre el PR.
