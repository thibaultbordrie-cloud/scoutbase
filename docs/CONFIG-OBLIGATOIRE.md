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

## 8. Pages de consentement — FAIT via l'éditeur Klaviyo (30/11/2026), rebrand NPB « 常熱 #ScoutBassion »
Les 4 pages ont été brandées directement dans l'UI (Settings → Other → Consent pages → « Modifier la page » → Publier), statut **ACTIF** :
- **Page de préférences** (éditeur `preference-pages/5598c0fdea68421b959583d581b89558`) : titre « Centre de préférences — 常熱 #ScoutBassion », page navy `#0A1B33` + formulaire crème `#F7F3E9`, labels/champs navy, bouton « Enregistrer mes préférences » or `#A27B0A` texte `#000019`, lien « Me désabonner de tout ».
- **Page d'abonnement** (`subscribe-pages/ebf2ad684301476e8e8a4e6144034adb`) : « Nouvelle inscription — 常熱 #ScoutBassion », mêmes couleurs, bouton « S'abonner » or.
- **Confirmation par e-mail / double opt-in** (`double-opt-in-emails/6e22145b031d4ab5b77092e349a82356`) : objet « 常熱 #ScoutBassion — Confirme ton abonnement », titre « Confirme ton abonnement — 常熱 #ScoutBassion », bouton « Oui, je veux m'abonner » or, fond crème/page navy.
- **Page de désabonnement** (`unsubscribe-pages/c37dbe5ff8c14414bfe3c85e3ef117bb`) : « Se désabonner · 常熱 #ScoutBassion », bouton « Me désabonner » or. (Lien système « Update your preferences » : étiquette encore en anglais, cosmétique.)
Les tags `{% raw %}{% unsubscribe %}{% endraw %}` / `{% raw %}{% manage_preferences %}{% endraw %}` des emails pointent vers ces pages.
Note : les pages hébergées « custom code » (dossier `consent-pages/*.tmpl`) renvoient 403 sur ce plan — les garder en référence si le plan évolue.

## 9. Rebrand NPB des communications (30/11/2026)
- **10 templates email** rebrandés via API (header navy `#0A1B33` + badge or « SB » + « スカウトベース · 常熱 #ScoutBassion », boutons CTA or `#A27B0A`/texte `#000019`, footer noir `#000019` + liséré or + slogan, headings façon maillot, ancien palette cobalt/slate intégralement remplacée).
- **4 campagnes (draft)** : objets passés en « 常熱 #ScoutBassion — … » (ex. #04 : « 常熱 #ScoutBassion · Pré-saison 2027 — code SCOUT20 (−20 %) »), preview_text réécrits.
- Voir `docs/BRAND-NPB.md` pour la charte complète (palette, motifs pinstripes/couture, ton).
