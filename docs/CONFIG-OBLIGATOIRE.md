# Checklist obligatoire — compte Klaviyo WxnMta (ScoutBase Analytics)

## 1. Pages de consentement — templates prêts dans `consent-pages/` (à coller dans Settings → Other → Consent pages)
Voir `consent-pages/README.md`. Les tags `{% unsubscribe %}` / `{% manage_preferences %}` des emails pointent vers ces pages.

## 2. Double opt-in — VÉRIFIÉ ON via API
Liste `UJvDFc` (Inscrits) : `opt_in_process = double_opt_in`. La BDD `W36JuB` (BDD Promo M2) reste en `NEVER_SUBSCRIBED` : **ne jamais la cibler** en campagne.

## 3. Délivrabilité — DNS obligatoire (exigences Gmail/Yahoo bulk senders)
Domaine : enregistrer `scoutbase-demo.fr` (libre) ou utiliser `send.scoutbase.fr` (ne PAS utiliser la racine scoutbase.fr, déjà utilisée par une autre app).
- Branded sending domain Klaviyo (Settings > Email) : ajouter les 3 CNAME DKIM fournis par Klaviyo sur `send.<domaine>`.
- SPF : TXT sur `send.<domaine>` : `v=spf1 include:spf.klaviyo.com ~all`
- DMARC : TXT `_dmarc.<domaine>` : `v=DMARC1; p=none; rua=mailto:dmarc@<domaine>` puis passer `p=quarantine` puis `p=reject`.
- Changer l'expéditeur par défaut (Settings > Email) : `honor9133@duck.com` → `bonjour@send.<domaine>` + nom « ScoutBase ».
- Optionnel : BIMI (logo VMC).

## 4. Sécurité
- Settings → API keys : révoquer la clé privée `pk_…` (partagée dans une conversation), en créer une nouvelle, la stocker dans un gestionnaire de secrets. Jamais dans le code/repo.

## 5. Compte
- Settings → General : industry = Sports & Recreation ; website URL → domaine custom quand prêt (actuellement github.io).

## 6. Avant tout premier envoi
- Test send vers la seed list `QPPRuy` (1 membre).
- A/B test sur l'objet dans l'UI de la campagne.
- Vérifier rendu mobile, liens (domaine), désinscription 1 clic (déjà dans les templates).

## IDs de référence
- Listes : UJvDFc (Inscrits, double opt-in), Yg4ahp (Le Lab), W36JuB (BDD M2 — test interne uniquement), QPPRuy (seed), S5RWHN (défaut), RCJqwG (Ambassadeurs), VVeuvF (VIP), XZxpwu (SMS, vide)
- Segments : U29QAj (Engagés 30j), S2dcd6 (Sunset 75j+), VLjtUQ (Coachs), RC9auk (VIP payants), etc.
- Flows live : 01 Welcome, 04 Winback J+21, 06 Checkout abandonné, 08 Browse abandonment
- Campagnes draft : #01 Le Lab, #02 Offre Club, #03 Cross-Sell VIP, #04 Lancement SCOUT20 (id `01M8PDGR1AZZ16SRENA8APE0Y4`, audience UJvDFc − W36JuB − S2dcd6)
- Site : https://thibaultbordrie-cloud.github.io/scoutbase/ (centre de préférences auto-hébergé : `preferences.html`)

## 7. Canaux — état au 30/11/2026 (vérifié API) et marche à suivre

| Canal | État vérifié | Action |
|---|---|---|
| **E-mail** | 4 campagnes (toutes Draft), flows 01/04/06/08 live, double opt-in ON sur `UJvDFc`, 0 envoi | Domaine d'envoi dédié (section 3) avant le 1er envoi |
| **SMS** | 0 campagne, liste `XZxpwu` passée en **double opt-in** (fait via API), 33 profils `NEVER_SUBSCRIBED` | ARCEP : consentement préalable, mention **STOP**, horaires 8h–20h en semaine, interdit dimanche/jours fériés, purge après 3 ans d'inactivité. Ne jamais importer de numéros sans opt-in |
| **WhatsApp** | 0 campagne, aucun `whatsapp_bsuid`, aucune métrique | Settings → WhatsApp : connecter un numéro WhatsApp Business (Meta), définir le mot-clé d'opt-in et le message de bienvenue ; campagnes WhatsApp en draft d'abord |
| **Notifications push** | 0 push token (vérifié API) | À activer uniquement avec une app mobile (SDK Klaviyo) |
| **Chat web** | non connecté | Settings → Chat web |
| **Comptes de réseaux sociaux** | non connectés | Settings → Comptes de réseaux sociaux : OAuth Instagram / Facebook / TikTok (réponses DM, social listening) |
| **Attribution / Suivi / Données / Composer** | UTM gérés côté templates ; rien de bloquant | Settings → Attribution, Suivi, Données, Composer |

Rappel : les pages de consentement hébergées (`consent-pages/`) couvrent l'**email**. SMS et WhatsApp ont leurs propres flux de consentement (mot-clé + STOP), gérés dans Settings → Message texte / WhatsApp.

## 8. Pages de consentement — FAIT via l'éditeur Klaviyo (30/11/2026)
Les 4 pages ont été traduites/brandées directement dans l'UI (Settings → Other → Consent pages → « Modifier la page » → Publier) :
- **Page de préférences** : « Centre de préférences — ScoutBase », champs Email/Prénom/Nom, boutons « Enregistrer mes préférences » (couleur #2563EB) et « Me désabonner de tout ».
- **Page d'abonnement** : « Nouvelle inscription — ScoutBase », Prénom/Nom, bouton « S'abonner ».
- **Confirmation par e-mail (double opt-in)** : objet « Confirme ton abonnement — ScoutBase », titre « Confirme ton abonnement », bouton « Oui, je veux m'abonner », footer FR.
- **Page de désabonnement** : titre « Se désabonner ».
Les tags `{% unsubscribe %}` / `{% manage_preferences %}` des emails pointent vers ces pages.
Note : les pages hébergées « custom code » (dossier `consent-pages/*.tmpl`) renvoient 403 sur ce plan — les garder en référence si le plan évolue.
