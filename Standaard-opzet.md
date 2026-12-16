# Standaard projectopzet: PWA met GitHub Pages en Supabase

Geef dit document aan Claude bij de start van een nieuw project ("zet het project op volgens deze opzet").
Het beschrijft de vaste opzet: een mobiele web-app (PWA) op GitHub Pages, Supabase als database en backend,
automatisch uitrollen via GitHub Actions naar beta en productie, en optioneel AI via de Anthropic API.
Recepkes ([repo](https://github.com/mrhaver/recepkes)) is de voorbeeldimplementatie: kijk daar hoe iets is gedaan.

Overal waar `<app>` staat: de naam van het nieuwe project (kleine letters, zonder spaties, bv. `boekjes`).
`<domein>`: het eigen domein (bv. `boekjes.nl`), app op `app.<domein>`, beta op `beta-app.<domein>`.

---

## 1. Wat Claude eerst vraagt

Vraag dit één keer aan het begin, in één bericht, en ga daarna zelf door:

1. **Naam** van de app en de GitHub-eigenaar (account of organisatie).
2. **Eigen domein** ja/nee. Zonder domein draait de app op `https://<eigenaar>.github.io/<app>/`.
3. **Beta-omgeving** ja/nee (aanbevolen zodra er echte gebruikers zijn).
4. **AI-functies** ja/nee. Zo ja: welke (chat, foto lezen, tekst ordenen, …) en of er een dagelijks limiet per gebruiker moet zijn.
5. **Taal** van de app en van de antwoorden (standaard Nederlands).
6. Optionele modules (zie §9): betalen, pushmeldingen, eigen mailafzender.

Alles wat de eigenaar zelf in een dashboard moet doen (accounts, tokens, DNS), zet Claude in een korte
checklist (§10). **Geheimen nooit in de chat laten plakken**: die gaan alleen in GitHub-secrets of Supabase-secrets.

---

## 2. Architectuur in het kort

```
Telefoon (PWA, HashRouter)  ──HTTPS──>  Supabase
  gehost op GitHub Pages                  ├─ Postgres met RLS (alle data, per groep/huishouden afgeschermd)
  statische build (Vite)                  ├─ Auth (e-mail + wachtwoord)
                                          ├─ RPC's (security definer) voor alles wat meer is dan simpel lezen/schrijven
                                          └─ Edge Functions (Deno) voor geheimen: AI, betalen, mail, push
GitHub Actions: testen → beta → (akkoord) → productie → tag + release notes in de wiki
```

- Geen eigen server. Alles wat een geheime sleutel nodig heeft, draait in een Supabase Edge Function.
- De app zelf bevat alleen de **publishable key** van Supabase; beveiliging zit in de database (RLS).
- De repo mag **openbaar** zijn (gratis GitHub Pages): er staan geen gegevens of geheimen in.

---

## 3. Repo-indeling

```
.github/workflows/deploy.yml     bouwen, testen, beta, productie, release notes
.github/workflows/rollback.yml   migratie of Edge Functions terugdraaien
src/
  main.tsx, App.tsx              router (HashRouter) en de app-schil met tabbalk
  pages/                         schermen
  components/                    herbruikbare onderdelen
  lib/supabase.ts                Supabase-client (URL en key uit import.meta.env)
  lib/api.ts                     alle database-aanroepen op één plek
  i18n/                          vertalingen (optioneel), met test op ontbrekende sleutels
public/                          iconen (192, 512, maskable 512, apple-touch-icon, icon.svg)
supabase/
  config.jsonc                   alleen project_id (instellingen staan in het dashboard)
  migrations/                    JJJJMMDDHHMMSS_naam.sql, nooit meer aanpassen na uitrol
  rollbacks/                     zelfde bestandsnaam: maakt de migratie ongedaan
  functions/<naam>/index.ts      Edge Functions; gedeelde code in functions/_shared/
wiki/                            vaste wiki-pagina's (Home e.d.), de workflow zet ze in de GitHub-wiki
.env.example, .env.production    VITE_SUPABASE_URL en VITE_SUPABASE_ANON_KEY (publishable key mag erin)
CLAUDE.md                        afspraken en uitleg voor Claude (zie §11)
README.md                        uitleg voor mensen: functies, eenmalig instellen, lokaal ontwikkelen
```

---

## 4. Frontend

- **Vite + React + TypeScript**, `react-router-dom` met **HashRouter** (werkt zonder serverconfig op GitHub Pages),
  `lucide-react` voor iconen, `vitest` voor tests. Geen UI-framework; één `styles.css` met CSS-variabelen.
- **Relatieve paden:** `base: process.env.VITE_BASE ?? '/'` in `vite.config.ts` en bouwen met `VITE_BASE=./`.
  Dezelfde build werkt dan op het eigen domein én op `github.io/<app>/`.
- **PWA** met `vite-plugin-pwa`:
  - `registerType: 'prompt'` en zelf registreren in `main.tsx`: een nieuwe versie laden op een rustig moment,
    niet midden in typen.
  - Manifest: `display: 'standalone'`, `start_url: '.'`, `scope: '.'`, `lang`, `theme_color`, iconen incl. maskable.
  - Optioneel `share_target` (Android: app in het deelmenu) en `handle_links: 'preferred'`.
  - Workbox: `cleanupOutdatedCaches`, Supabase REST-aanvragen `NetworkFirst` (offline de laatst geladen data).
  - `index.html`: `apple-mobile-web-app-capable`, `apple-mobile-web-app-title`, `apple-touch-icon`, `theme-color`.
- **Mobiel eerst:** ontwerp voor een iPhone-scherm, tabbalk onderin, `env(safe-area-inset-*)` voor de notch,
  `100dvh` in plaats van `100vh`.
- **Beta-uiterlijk:** `VITE_OMGEVING=beta` geeft een ander label, andere naam op het beginscherm en andere
  themakleur; aparte iconen met BETA-label in `beta-icons/` (de workflow kopieert ze over `public/`).

---

## 5. Supabase

- **Eén project voor productie**, en (met beta) een tweede project `<app>-beta` dat de workflow zelf aanmaakt
  en weer aanzet als het gepauzeerd is (gratis projecten pauzeren na een week stilte).
- **Alles via migraties** in `supabase/migrations/`, nooit met de hand in het dashboard. Bij elke migratie een
  rollback met dezelfde naam in `supabase/rollbacks/`. Een uitgerolde migratie nooit aanpassen: maak een nieuwe.
- **RLS op elke tabel.** Typisch: een tabel `households` (of `teams`) plus `household_members`, en elke datatabel
  heeft `household_id` met policies "lid van dit huishouden". Een hulpfunctie `is_member(household_id)` houdt de policies kort.
- **RPC's** voor alles met logica of rechten: `security definer`, altijd `set search_path = public`,
  zelf de rechten controleren (bv. `assert_admin()`), `revoke all ... from public, anon` en alleen
  `grant execute ... to authenticated`.
- **App-beheerders** in een tabel `app_admins`; beheerfuncties heten `admin_*` en beginnen met `assert_admin()`.
  Op beta wordt de eerste gebruiker automatisch beheerder.
- **Edge Functions** (Deno, `npm:`-imports): deployen met `--no-verify-jwt` en in de functie zelf de gebruiker
  controleren met `auth.getUser(token)`. Gedeelde code in `functions/_shared/`, met eigen tests.
  Opgeheven functies ruimt een script bij de uitrol op.
- **Auth:** e-mail + wachtwoord. Site URL en redirect-URL's (`https://app.<domein>/**`) zet de workflow voor beta;
  voor productie eenmalig in het dashboard.
- **De Supabase GitHub-koppeling staat uit.** Migraties gaan alleen via de workflow (met back-up en akkoord).
- Gegevens met een bewaartermijn (logs, statistieken) ruimt `pg_cron` op.

---

## 6. Hosting en omgevingen

| | Beta | Productie |
|---|---|---|
| App | `https://beta-app.<domein>`: aparte repo `<eigenaar>/<app>-beta`, branch `gh-pages` | `https://app.<domein>`: GitHub Pages van de hoofdrepo (bron: GitHub Actions) |
| Supabase | project `<app>-beta` (automatisch aangemaakt) | het productieproject |
| Wanneer | elke push naar `main` of `beta` | na beta, bij een push naar `main` |

- **Branches:** `main` = beta én productie. `beta` = alleen beta (om iets eerst te laten proberen).
  Migraties die alleen op `beta` staan, haalt de beta-job bij een push naar `main` erbij.
- **Akkoord:** de job `goedkeuring` gebruikt de GitHub-omgeving `productie`. Met een *required reviewer* wacht
  productie op een klik; zonder reviewer gaat het meteen door. Spreek met de eigenaar af wat Claude mag
  (bv. "zonder akkoord naar productie, tenzij ik zeg: alleen beta") en zet dat in `CLAUDE.md`.
- **Eigen domein:** CNAME `app` → `<eigenaar>.github.io` en `beta-app` → `<eigenaar>.github.io` bij de registrar;
  in GitHub → Settings → Pages het domein invullen en *Enforce HTTPS* aanzetten.

---

## 7. De workflow (`deploy.yml`)

Op `push` naar `main` en `beta`, plus `workflow_dispatch`. Jobs, in volgorde:

1. **build**: `npm ci`, `npm test`, `npm run build` met `VITE_BASE=./`, upload als Pages-artifact.
2. **beta** (als beta gewenst is):
   - controleert of de geheimen er zijn;
   - zoekt of maakt het Supabase-project `<app>-beta` via de Management API en wacht tot het klaar is;
   - zet de auth-instellingen (overgenomen van productie, met het beta-adres) en de Edge Function-secrets;
   - voert `supabase db push` uit (met herhaalpogingen) en `supabase functions deploy --use-api --no-verify-jwt`;
   - bouwt de app met de beta-URL en de beta-key, en pusht `dist/` met `CNAME` en `.nojekyll` naar de beta-repo.
3. **goedkeuring**: alleen voor `main`, omgeving `productie`.
4. **supabase** (productie):
   - `supabase db push --dry-run` om te zien of er nieuwe migraties zijn;
   - is dat zo, dan eerst een **met gpg versleutelde back-up** (schema + data, 30 dagen bewaard als artifact,
     wachtwoord `BACKUP_PASSWORD`);
   - daarna de migraties, de Edge Functions en de optionele modules instellen.
5. **deploy**: `actions/deploy-pages`. Mislukt stap 4, dan wordt de app niet gepubliceerd.
6. **release**: tag `vJJJJ.MM.DD.N`, de commit-titels sinds de vorige tag als release notes in de wiki-pagina
   *Release-notes*, en de vaste pagina's uit `wiki/` in de wiki zetten.

**`rollback.yml`** (handmatig, met bevestiging `ROLLBACK`): zet het rollback-script van een migratie als nieuwe
migratie op `main` en/of zet de Edge Functions terug naar een eerdere commit, en start daarna de gewone workflow.

---

## 8. AI-functies (optioneel)

Alleen als de eigenaar AI wil. Zonder sleutel moet de app gewoon werken (functie verbergen of terugvallen,
bv. tekstherkenning op de telefoon in plaats van AI).

- **Sleutel:** een Anthropic API-key van console.anthropic.com, met tegoed en liefst een maandlimiet.
  - Productie: alleen in **Supabase → Edge Functions → Secrets** als `ANTHROPIC_API_KEY`. Niet in GitHub, niet in de code.
  - Beta: GitHub-secret `ANTHROPIC_API_KEY_BETA`; de workflow zet hem als `ANTHROPIC_API_KEY` in het beta-project.
    Gebruik bij voorkeur een aparte key met een lage limiet.
- **Aanroepen** alleen vanuit een Edge Function met `npm:@anthropic-ai/sdk`, nooit vanuit de browser.
- **Model:** het nieuwste kleine, snelle Claude-model voor alledaagse taken (in Recepkes `claude-haiku-5-5`),
  een groter model alleen waar dat echt nodig is. Zet de model-id in één constante per functie.
- **Gestructureerde uitvoer** via tool use (een tool met een JSON-schema) in plaats van vrije tekst te ontleden.
- **Limieten en kosten:** vóór elke AI-aanroep een RPC `reserve_ai(...)` die het gebruik telt in een tabel
  `ai_usage` en weigert boven de daglimiet (limieten per abonnement in een tabel `plans`). Mislukt de aanroep,
  geef het verbruik terug.
- **Veiligheid:** links die de functie zelf ophaalt controleren (alleen http/https, geen IP-adressen of interne
  hosts, geen rare poorten), invoer begrenzen in grootte, en de gebruikersinvoer nooit als instructie in de
  systeemprompt zetten.

---

## 9. Optionele modules

Elk met een eigen instelscript in `supabase/` dat de workflow aanroept en dat niets doet als het geheim ontbreekt.

| Module | Geheimen (GitHub) | Opzet |
|---|---|---|
| Betalen (Stripe) | `STRIPE_SECRET_KEY`, `STRIPE_SECRET_KEY_BETA` (testmodus) | Edge Functions `stripe` (checkout/portal) en `stripe-webhook`; het script maakt de webhook en prijzen aan |
| Pushmeldingen (Web Push) | geen: VAPID-sleutels maakt het script één keer aan in Supabase | triggers → `push_queue` → pg_cron → Edge Function `meldingen` |
| Eigen mailafzender | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | SMTP (bv. Mailgun EU) plus mailtemplates via de Management API; SPF/DKIM/DMARC in DNS |
| Foto's zoeken | `PEXELS_API_KEY` | alleen links naar foto's opslaan, geen bestanden in Supabase Storage |

---

## 10. Checklist voor de eigenaar (eenmalig)

1. GitHub: repo `<app>` aanmaken (openbaar); bij beta ook een lege repo `<app>-beta`.
2. GitHub → Settings → Pages → *Source*: **GitHub Actions**. Settings → Features → **Wikis** aan, met één eerste pagina.
3. Supabase: account en productieproject aanmaken (regio EU). Noteer de Project URL en de **publishable key**
   (die zet Claude in `.env.production`) en het databasewachtwoord.
4. Supabase → account → **Access Tokens** → token aanmaken.
5. GitHub → Settings → Secrets and variables → Actions:

   | Geheim | Nodig voor |
   |---|---|
   | `SUPABASE_ACCESS_TOKEN` | altijd |
   | `SUPABASE_DB_PASSWORD` | altijd (productie) |
   | `BACKUP_PASSWORD` | altijd: zelf verzinnen, goed bewaren |
   | `SUPABASE_BETA_DB_PASSWORD` | beta: zelf verzinnen |
   | `BETA_PAGES_TOKEN` | beta: fine-grained token met *Contents* en *Pages* schrijfrechten op `<app>-beta` |
   | `ANTHROPIC_API_KEY_BETA` | beta met AI |
   | overige | alleen voor de optionele modules (§9) |

6. AI: `ANTHROPIC_API_KEY` in Supabase → Edge Functions → Secrets (productie).
7. GitHub → Settings → Environments → `productie`: eventueel jezelf als *required reviewer*.
8. Supabase-GitHub-koppeling **uit** laten.
9. Eigen domein: DNS-records (§6), daarna het domein in GitHub Pages en in Supabase Auth (Site URL + redirect-URL's).
10. Na de eerste geslaagde run: op de telefoon openen en op het beginscherm zetten
    (iPhone: Safari → deelknop → *Zet op beginscherm*; Android: Chrome → ⋮ → *App installeren*).

---

## 11. Afspraken voor Claude (komen in `CLAUDE.md`)

- **Taal:** antwoord in de taal van de eigenaar; teksten in de app in de gekozen taal.
- **Uitrollen:** wat er zonder akkoord naar productie mag (zie §6). Na een push de run volgen
  (`gh run watch`) en het resultaat melden.
- **Commit-titels** zijn korte, begrijpelijke zinnen over wat er voor de gebruiker verandert: ze worden de
  release notes. Nieuwe functie? Ook `wiki/Home.md` bijwerken.
- **Controleren voor je pusht:** `npx tsc -b`, `npm test`, en bij UI-wijzigingen een build met nep-Supabase
  (`VITE_SUPABASE_URL=https://demo.supabase.co VITE_SUPABASE_ANON_KEY=x`) bekijken met Playwright op een
  iPhone-viewport, met gemockte Supabase-routes. Migraties testen op een lokale Postgres, inclusief de rollback.
- **Geheimen:** nooit in de repo, de chat of de logs; nooit vragen om ze in de chat te plakken.
  Geen e-mailadressen of andere persoonsgegevens van gebruikers in de (openbare) repo.
- **Migraties:** altijd met rollback; nooit een bestaande migratie aanpassen.
- **Privacy:** alleen verzamelen wat nodig is, met een bewaartermijn; geen tracking van derden;
  beheer ziet aantallen, geen inhoud.
- **Auteursrecht:** geen afbeeldingen van andere sites kopiëren en geen merklogo's gebruiken.
- `CLAUDE.md` bijhouden: bij elke nieuwe functie kort wat het is, welke tabellen, RPC's en bestanden erbij horen.
