# Pages de consentement Klaviyo — templates prêts à coller (compte WxnMta / ScoutBase Analytics)

Chemin UI : **Settings → Other → Consent pages** (la page de ta capture).

## Étapes
1. Activer **Hosted pages** si ce n'est pas déjà fait.
2. Cliquer **+** (add page) pour chaque template ci-dessous, coller le contenu du fichier, enregistrer, puis **Preview** pour vérifier.
3. Assigner chaque page dans les réglages « Pages de consentement » :

| Fichier | Page Klaviyo à configurer |
|---|---|
| `preferences.tmpl` | Page de préférences (préférences par défaut du compte) |
| `subscribe.tmpl` | Page d'abonnement |
| `confirmation.tmpl` | Confirmation par e-mail (double opt-in) |
| `unsubscribe.tmpl` | Page de désabonnement des e-mails |
| `preferences_updated.tmpl` | Page de succès après mise à jour des préférences (cible de `$updated_profile_url`) |
| `unsubscribed.tmpl` | Page de succès après désinscription (cible de `$unsubscribed_url`) |

- Les tags `{% raw %}{% unsubscribe %}{% endraw %}` et `{% raw %}{% manage_preferences %}{% endraw %}` déjà présents dans les 10 templates email pointent automatiquement vers ces pages hébergées.
- Domaine dédié recommandé plus tard : CNAME `pages.<ton-domaine>` vers Klaviyo (voir Settings > Other > Consent pages > domain settings).
- Branding (logo/couleurs) : le « guided branding » Klaviyo met aussi à jour ces pages par défaut et l'email de confirmation double opt-in.

## Listes proposées sur la page de préférences
- `UJvDFc` — ScoutBase - Inscrits (double opt-in vérifié ON)
- `Yg4ahp` — Le Lab (newsletter)

> Note : ces pages couvrent le canal **email** (liens `{% raw %}{% unsubscribe %}{% endraw %}` / `{% raw %}{% manage_preferences %}{% endraw %}`). SMS et WhatsApp utilisent leurs propres consentements (mot-clé d'opt-in + STOP), configurés dans Settings → Message texte / WhatsApp.
