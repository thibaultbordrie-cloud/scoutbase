# ScoutBase × NPB — Direction artistique « ScoutBase #ScoutBassion »

Recherche d'inspiration menée le 30 nov 2026 : identité des **Orix Buffaloes** (NPB, Pacific League), design des sites/communications des 12 clubs NPB, culture des supporters (ouendan), et tendances web japonaises 2025-2026.

## 1. Références utilisés

| Source | Ce qu'on en retient |
|---|---|
| Orix Buffaloes — couleurs officielles | **Navy « kachi-iro » (kachi-iro, le navy « qui appelle la victoire », depuis 2011)**, **gold #A27B0A** (PMS 126 C), **black #000019**, blanc. Logo « B » redessiné en 2025 (base de balle conservée, navy/gold affinés). |
| Slogans de saison NPB | Format court et punchy : 2–4 kanji + hashtag + année. Orix 2025 = **ScoutBase #Bassion** (« passion ardente », jeu sur Passion+B), 2026 = **PASSION #Bassion2026**. SoftBank « P.S! », Lotte « Tout pour la victoire.», Seibu « ALL ONE ». |
| Culture supporter NPB | Ouendan (section de supporters) avec chants, serviettes, ballons lâchés à la 7e manche, « magic number » (MAGIC NUMBER), fan clubs payants à paliers (TEAM26 : Black/White/Junior, 20 ans en 2026), distributions de pin's, NPS, CRM/CDP (Snowflake+Tableau), communications personnalisées. |
| Design web JP 2025-2026 | Typographie géante (Anton-like), katakana en accent (vertical vertical), blocs de couleur franches, pinstripes de maillot, gros numéros de dos, chiffres façon tableau d'affichage (mono), tampons (hanko), tickets à bords perforés. |

## 2. Traduction pour ScoutBase

- **Nom** : ScoutBase (latin) + **BASEBALL DATA LAB** (katakana) en sous-titre.
- **Slogan** : **ScoutBase #ScoutBassion** — hommage direct à ScoutBase #Bassion (Orix 2025). Signification FR : « toujours chauds » → la data en feu, tout le temps.
- **Palette** (dans `npb.css`) :
  - `--navy: #0A1B33` (kachi-iro), `--navy-deep: #050D1A`
  - `--gold: #A27B0A` (gold Buffaloes), `--gold-hi: #E8C766` (or clair pour texte sur navy)
  - `--ink-npb: #000019` (noir), `--cream: #F7F3E9` (crème de maillot home)
  - `--seam: #C8102E` (rouge des coutures de balle) — micro-accent
- **Motifs** : pinstripes (maillot home), couture de balle en arc pointillé rouge (`.hero::before`), ScoutBase en vertical façon affiche (`.hero::after`), gros numéros fantômes (`.ghost-num`), boutons façon tampon doré avec ombre dure, bannières promo façon ticket, tableau d'affichage (ticker noir/or mono).
- **Typographies** : `Anton` (titres, façon maillot), `Noto Sans JP 900` (glyphes JP), `IBM Plex Mono` (chiffres/scoreboard), Inter conservé pour le texte.

## 3. Ton rédactionnel (FR + accents JP)

- Titres courts, majuscules, rythme match : « Rejoins le dugout », « La data en feu. »
- Termes baseball FR : dugout, 7e manche, walk-off, grand chelem, ace, magic number → MAGIC NUMBER.
- Kickers mono préfixés par un glyphe JP : TÉLÉMÉTRIE LIVE, BENCHMARK, OFFRE.
- Slogans de campagne : « ScoutBase #ScoutBassion — ton code SCOUT20 (−20 %) t'attend ».

## 4. Où c'est appliqué

- **Site** : `npb.css` (thème complet, chargé après le CSS existant sur les 8 pages), `favicon.svg`, `og-image.svg`, copies `index.html` / `preferences.html`.
- **Klaviyo** : 4 pages de consentement (couleurs navy/gold + titres JP dans l'éditeur), templates email (header navy pinstripe + tampon SB or + slogan ScoutBase #ScoutBassion), campagnes (objets), flows (contenus via templates).
- **Visuels générés (Google Imagen)** : `assets/img/hero-stadium-npb.jpg` (stade de nuit kachi-iro + arcs Statcast or), `assets/img/banner-tunneling-npb.jpg` (balle spin + anneaux or), `assets/img/gear-radar-npb.jpg` (radar Pocket dugout), `og-image.jpg` (1200×630 social) — également téléversés sur le CDN Klaviyo.

## 5. Règles

1. Jamais de bleu cobalt #2563EB nulle part (c'était l'ancien thème) — navy/gold uniquement.
2. Le rouge #C8102E uniquement pour les coutures (détails), jamais en CTA.
3. Tout nouveau visuel : navy en fond, or pour l'accent, crème pour le texte, katakana en outline.
4. Sujets d'email : max ~55 caractères, commencer par le kanji/slogan quand pertinent.

## 6. v2 — Boutons angulaires (30/11/2026)
Zéro arrondi partout : `border-radius: 0`. Site : coins coupés `clip-path` (ticket stub) ou parallélogramme biseauté pour le CTA principal + ombre dure `drop-shadow` + couture pointillée interne (`::after` dashed). Emails : `border-radius:0` + bordure 2px `#000019`, VML `arcsize="0%"`. Pages de consentement Klaviyo : champ « Arrondi des angles » = 0. Bande CTA inclinée `.npb-band` (« 7e manche — ScoutBase ») + compteur `.magic` (MAGIC NUMBER).
