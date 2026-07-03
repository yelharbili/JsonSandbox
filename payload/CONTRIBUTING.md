# Guide de contribution — Catalogue Sandbox IARD

Ce dossier contient les fichiers `*.json` du catalogue de use cases exposé aux
partenaires par le Sandbox ORASS. Chaque fichier est chargé automatiquement
au demarrage de `orass-sandbox-service` (aucun code Java a modifier pour
ajouter un domaine). Ce document est la methodologie a suivre pour que le
sandbox reste 100% fidele a l'application reelle `orass-iard-web`.

## Regle de fidelite (a respecter dans cet ordre strict)

1. **`gateway/orass-common/src/main/resources/platform_configs.json`**
   (section `aliases.iard`) est la SEULE source de verite absolue sur quels
   endpoints existent reellement. Chaque entree mappe un `urlAlias` reel
   (ex. `policy/new`) a une procedure PL/SQL backend (ex. `afn_police_auto`).
   Avant d'ecrire un `servicePath`, verifier qu'il existe mot pour mot dans
   ce fichier.

2. **`D:\ProjetsandBox\ORASS Service Data API  V3.postman_collection.json`**
   documente une architecture PARTIELLEMENT OBSOLETE. Ne l'utiliser pour les
   noms de champs / exemples de payload QUE si le path de l'item Postman
   correspond EXACTEMENT a une entree de `platform_configs.json`. En cas de
   divergence ou d'absence, ignorer le Postman pour cet endpoint.

3. Pour tout endpoint confirme reel via `platform_configs.json` mais absent
   ou divergent du Postman, aller chercher les vrais noms de champs
   directement dans le code source frontend :
   `micro-frontends/apps/orass-iard-web/src/hooks/*.ts` et
   `micro-frontends/apps/orass-iard-web/src/modules/auto/pages/**`.

**Piege frequent** : `platform_configs.json` expose parfois PLUSIEURS alias
differents pointant vers la meme procedure (ex. `amendment/policy` ET
`avn/police-auto` pointent tous les deux vers `avenant_police_auto`). Le
frontend reel n'en appelle souvent qu'UN SEUL. Toujours grep le vrai code
frontend (`post('/xxx', ...)`) pour confirmer lequel des alias possibles est
reellement utilise — ne jamais choisir "au hasard" un alias qui existe dans
platform_configs.json sans verifier son usage reel. Un audit sur ce projet a
trouve 40% d'endpoints inventes/mal-nommes faute de cette verification.

**Si aucun appel reel n'est trouve pour un endpoint confirme existant cote
backend** (ex. route morte, champ jamais consomme) : ne pas inventer un
comportement plausible. Documenter honnetement dans `businessRule` que
l'endpoint existe cote backend mais qu'aucun usage frontend n'a ete
confirme. Mieux vaut un catalogue qui dit "non confirme" qu'un catalogue qui
ment.

## Structure d'un fichier catalogue

Un fichier = un domaine metier (ex. `iard-sinistres-catalog.json`). Chaque
domaine peut contenir plusieurs API (`step`), chacune avec plusieurs
scenarios (`useCases`).

```json
{
  "useCases": [
    {
      "useCaseId": "iard.mon-endpoint.nominal",
      "step": "iard.mon-endpoint",
      "stepLabel": "1. Libelle lisible affiche au partenaire",
      "moduleGroup": "Nom du groupe metier (ex: Sinistres)",
      "servicePath": "/iard/mon/endpoint",
      "scenarioLabel": "Cas de succes",
      "expectedOutcome": "SUCCESS",
      "expectedStatus": 200,
      "businessRule": "Explication de la regle metier REELLEMENT verifiee (citer le fichier/hook source).",
      "samplePayload": { "...": "..." }
    },
    {
      "useCaseId": "iard.mon-endpoint.error-missing-field",
      "step": "iard.mon-endpoint",
      "stepLabel": "1. Libelle lisible affiche au partenaire",
      "moduleGroup": "Nom du groupe metier (ex: Sinistres)",
      "servicePath": "/iard/mon/endpoint",
      "scenarioLabel": "Echec - champ obligatoire manquant",
      "expectedOutcome": "ERROR",
      "expectedStatus": 400,
      "businessRule": "...",
      "samplePayload": { "...": "..." }
    }
  ]
}
```

Regles de nommage :
- `step` = l'unite "accordable" par un profil METIER (grant/revoke). DOIT
  correspondre EXACTEMENT a ce que derive le gateway du chemin reel :
  `/sandbox/api/v1/iard/{a}/{b}` -> `iard.{a}-{b}` (segments joints par
  tiret ; un underscore a l'interieur d'un segment est preserve, ex.
  `/iard/merge_contact_client` -> `iard.merge_contact_client`). Voir
  `SandboxRoutingFilter.deriveUseCaseId()` dans `orass-gateway` pour la
  logique exacte. Une erreur ici casse silencieusement le controle d'acces
  (403 malgre un grant existant) — piege rencontre plusieurs fois.
- `useCaseId` = `{step}.{scenario}` unique dans tout le catalogue.
- `moduleGroup` = section d'affichage (ex. "Nouvelle Affaire Mono", "Avenant",
  "Flotte", "Devis", "Sinistres"...). Un meme groupe peut regrouper
  plusieurs `step` (plusieurs API) — c'est le cas normal.

## Couverture de scenarios attendue par API

Ne pas se limiter au succes + "champ obligatoire manquant". Pour chaque
`step`, evaluer si les cas suivants s'appliquent reellement (ne pas en
inventer si la regle n'existe pas reellement — documenter honnetement
l'absence) :
- Cas de succes (200/201).
- Champ(s) obligatoire(s) manquant(s) (400).
- Format invalide (400) — reprendre la VRAIE regex/regle Zod de
  `packages/orass-ui/src/lib/validation.ts` si le champ en a une.
- Regles croisees specifiques (ex. valeur A < valeur B) si elles existent
  reellement (chercher `superRefine` dans le schema Zod concerne).
- Conflit metier (409) si un vrai comportement de doublon/conflit existe
  cote backend (rare dans cette architecture — la plupart des conflits
  remontent en 400 avec un `mess_err`, pas un vrai 409 HTTP).
- Autorisation : ne PAS dupliquer les scenarios 401/403/404 transverses
  (token absent/invalide, grant manquant, use case inconnu) sur chaque
  endpoint — ils sont deja documentes une fois pour toutes dans
  `iard-platform-catalog.json` (groupe "Plateforme (transverse)"), qui
  illustre le comportement generique du gateway sur un exemple representatif.

## Pieges WireMock a eviter (ont deja fait planter tout le conteneur)

Chaque `useCase` a besoin d'un mapping WireMock sous
`gateway/sandbox/wiremock/mappings/iard/<step-sans-prefixe-iard>/<scenario>.json`.

1. Pour un regex negatif, utiliser `"doesNotMatch"` — **jamais** `"notMatches"`
   (n'existe pas, crash le conteneur WireMock entier au demarrage).
2. Toujours utiliser la forme objet complete pour un operateur :
   `{"matchesJsonPath": {"expression": "$.champ", "matches": "regex"}}`.
   **Jamais** melanger forme chaine + operateur au meme niveau
   (`{"matchesJsonPath": "$.champ", "matches": "regex"}` est invalide et
   provoque un faux-positif silencieux, pas un crash — plus dangereux).
3. Une simple presence-check peut utiliser la forme chaine courte :
   `{"matchesJsonPath": "$.champ"}`.
4. Valider CHAQUE fichier JSON avant de redeployer :
   `node -e "JSON.parse(require('fs').readFileSync('fichier.json','utf8'))"`.
5. Apres tout changement de mapping, redemarrer le conteneur WireMock :
   `docker restart gateway-wiremock-1`, puis verifier
   `docker logs gateway-wiremock-1 --tail 20` (doit afficher "The WireMock
   server is started", sans exception).

## Checklist avant de considerer un endpoint "termine"

- [ ] `servicePath` verifie contre `platform_configs.json`.
- [ ] Si divergence Postman/platform_configs : champs verifies dans le vrai
      code frontend (hook/page cite en commentaire dans `businessRule`).
- [ ] `step` correspond exactement a la derivation gateway (verifie par un
      appel curl reel apres deploiement, pas seulement en lisant le code).
- [ ] Au moins 1 scenario succes + les scenarios d'echec REELS (pas
      inventes) couverts.
- [ ] Mapping(s) WireMock crees, JSON valide, aucun des deux pieges
      ci-dessus.
- [ ] `moduleGroup` coherent avec le vrai menu `orass-iard-web` (pas un
      groupe invente — verifier `src/modules/auto/routes.tsx`).
- [ ] Rebuild + redeploy `orass-sandbox-service`, restart WireMock si
      mappings modifies.
- [ ] Grant accorde a un partenaire de test, appel curl reel effectue pour
      CHAQUE scenario (succes ET erreurs), statut HTTP et corps de reponse
      verifies conformes a ce qui est documente.

## Fichiers existants (etat actuel, pour reference)

| Fichier | Domaine |
|---|---|
| `auth-catalog.json` | Authentification (documentation seule, pas de grant) |
| `iard-mono-catalog.json` | Nouvelle Affaire Mono (police/risque/quittance/validation) |
| `iard-avenant-catalog.json` | Avenant (modification de police en cours, namespace reel `avn/*`) |
| `iard-flotte-catalog.json` | Flotte (police multi-vehicules, namespace `afnf/*`) |
| `iard-devis-catalog.json` | Devis (simulation, namespace `devis/*` et `devisf/*`) |
| `iard-referentiel-catalog.json` | Souscripteur, vehicule, garanties, listes de reference confirmees |
| `iard-core-catalog.json` | Recherche, projets, tableau de bord, listes de reference confirmees |
| `iard-portfolio-catalog.json` | Consultation/modification/duplication de police, documents (ATDI, attestation), encaissement |
| `iard-platform-catalog.json` | Comportements transverses du gateway (401/403/404), non specifiques a un domaine |

Domaines identifies comme manquants (a construire en suivant cette
methodologie) : sinistres (declaration/suivi), gestion documentaire GED,
back-office parametrage (`para*` dans platform_configs.json — persona
differente, priorite plus basse).
