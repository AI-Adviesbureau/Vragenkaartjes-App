# Vragenkaartjes — GitHub Pages

Privacy- en supportpagina voor de App Store-vermelding.

## Deployen (eenmalig)

1. Maak/gebruik de repo: `github.com/AI-Adviesbureau/Vragenkaartjes-App` (moet **public**)
2. Kopieer `privacy.html`, `support.html` en (optioneel) maak een `index.html`
   naar de **root** van de repo.
3. Push naar de `main` branch.
4. Repo → **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** · folder: **/ (root)**
   - Save
5. Na ~1 minuut staan ze live op:
   - `https://ai-adviesbureau.github.io/Vragenkaartjes-App/privacy.html`
   - `https://ai-adviesbureau.github.io/Vragenkaartjes-App/support.html`

> GitHub maakt de org-naam lowercase in de Pages-URL ("AI-Adviesbureau" → "ai-adviesbureau").
> De repo-naam behoudt hoofdletters ("Vragenkaartjes-App").

## In App Store Connect invullen

| Veld | Waarde |
|---|---|
| Privacy Policy URL | `https://ai-adviesbureau.github.io/Vragenkaartjes-App/privacy.html` |
| Support URL | `https://ai-adviesbureau.github.io/Vragenkaartjes-App/support.html` |

Deze URL's staan ook al in de app onder Instellingen → Contact
(zie `Config/AppLinks.swift`). Klopt de uiteindelijke URL niet? Pas dan
alleen `AppLinks.swift` aan.
