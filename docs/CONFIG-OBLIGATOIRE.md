# Checklist obligatoire — compte Klaviyo WxnMta (ScoutBase Analytics)

## 1. Pages de consentement — templates prêts dans `consent-pages/` (à coller dans Settings → Other → Consent pages)
Voir `consent-pages/README.md`. Les tags `{% raw %}{% unsubscribe %}{% endraw %}` / `{% raw %}{% manage_preferences %}{% endraw %}` des emails pointent vers ces pages.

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

## 8. Pages de consentement — FAIT via l'éditeur Klaviyo (30/11/2026), rebrand NPB « ScoutBase #ScoutBassion »
Les 4 pages ont été brandées directement dans l'UI (Settings → Other → Consent pages → « Modifier la page » → Publier), statut **ACTIF** :
- **Page de préférences** (éditeur `preference-pages/30f6a24f982d432bbfc7bf06758f076e`) : titre « Centre de préférences — ScoutBase #ScoutBassion », page navy `#0A1B33` + formulaire crème `#F7F3E9`, labels/champs navy, bouton « Enregistrer mes préférences » or `#A27B0A` texte `#000019`, **arrondi 0 (boutons angulaires)**.
- **Page d'abonnement** (`subscribe-pages/567acaa7e75c462ab71614a68b3622f3`) : « Nouvelle inscription — ScoutBase #ScoutBassion », mêmes couleurs, bouton « S'abonner » or carré.
- **Confirmation par e-mail / double opt-in** (`double-opt-in-emails/6e22145b031d4ab5b77092e349a82356`) : objet « ScoutBase #ScoutBassion — Confirme ton abonnement », titre « Confirme ton abonnement — ScoutBase #ScoutBassion », bouton « Oui, je veux m'abonner » or, fond crème/page navy.
- **Page de désabonnement** (`unsubscribe-pages/5cf82232d1da4fc59e24219e73211754`) : « Se désabonner · ScoutBase #ScoutBassion », bouton « Me désabonner » or carré. (Lien système « Update your preferences » : étiquette encore en anglais, cosmétique.)
Les tags `{% raw %}{% unsubscribe %}{% endraw %}` / `{% raw %}{% manage_preferences %}{% endraw %}` des emails pointent vers ces pages.
Note : les pages hébergées « custom code » (dossier `consent-pages/*.tmpl`) renvoient 403 sur ce plan — les garder en référence si le plan évolue.

## 9. Rebrand NPB des communications (30/11/2026)
- **10 templates email** rebrandés via API (header navy `#0A1B33` + badge or « SB » + « BASEBALL DATA LAB · #ScoutBassion », boutons CTA or `#A27B0A`/texte `#000019`, footer noir `#000019` + liséré or + slogan, headings façon maillot, ancien palette cobalt/slate intégralement remplacée).
- **4 campagnes (draft)** : objets passés en « ScoutBase #ScoutBassion — … » (ex. #04 : « ScoutBase #ScoutBassion · Pré-saison 2027 — code SCOUT20 (−20 %) »), preview_text réécrits, `from_label` = « ScoutBase · ScoutBase ». Boutons email carrés (radius 0, bordure 2px `#000019`, VML arcsize 0).
- Voir `docs/BRAND-NPB.md` pour la charte complète (palette, motifs pinstripes/couture, ton).

## 10. Tests A/B + segments + envoi test (30/11/2026, API rev 2026-10-15)
- **A/B content test sur les 4 campagnes** : variante B créée (`POST /api/campaign-variations/`) + `ab_test = {winner_metric, winner_percentage: 90, winner_wait_hours: 4}` sur chaque message (visible dans l'UI : « Test A/B », durée 4 h). Métriques : `opens_unique` (#01 Le Lab), `clicks_unique` (#02/03/04).
- **UTM custom par campagne** : `utm_campaign` static (ex. `pre_saison_2027_scout20`) + `utm_content` dynamique `variation_name` pour lire A/B dans les analytics.
- **Segments créés** : `SZ7qVt` « ScoutBase — Engagés 90 j (ouvert ou cliqué) » et `Rqj4hc` « ScoutBase — VIP acheteurs (≥1 commande) » (consentement email subscribed requis en AND). Le prédictif CLV n'est pas dispo sur ce compte (pas d'historique commandes).
- **Test d'opt-in réel** : seed `honor9133@duck.com` inscrit via `/client/subscriptions/` sur `UJvDFc` (HTTP 202) → email de confirmation double opt-in brandé ScoutBase envoyé (rien n'est envoyé avant confirmation).
- Campagnes toujours en **Draft** (aucun envoi marketing) — prêtes à être planifiées après domaine d'envoi propre.
