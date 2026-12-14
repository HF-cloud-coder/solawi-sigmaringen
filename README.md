# Solawi Sigmaringen – Website

Statische Website der Solidarischen Landwirtschaft Sigmaringen. Sie besteht nur aus HTML und CSS und braucht keinen Build-Schritt.

## Seiten

- `index.html`: Startseite mit „So geht's“, „Was wir machen“, Acker, Mitmach-Samstag, Fotos und „Wer wir sind“
- `mitmachen.html`: Mitmachen und Kontakt, also Mitglied werden, Newsletter und Nachricht
- `unterstuetzen.html`: Beiträge, Spenden und Bieterrunde

Alle drei Seiten nutzen die gemeinsame Gestaltung in `assets/style.css`. Fotos, Logo und Schriften (Paquito, Pally) liegen in `assets/`.

## Lokal ansehen

Öffne `index.html` einfach im Browser.

## Veröffentlichen mit GitHub Pages

Gehe zu Settings → Pages und wähle bei „Source“ den Eintrag „Deploy from a branch“. Stelle dort den Branch `main` und den Ordner `/ (root)` ein.

## Noch offen

- Die Formulare schicken bisher an Platzhalter-Adressen (`…@solawi-sigmaringen.example`). Diese müssen durch echte Adressen oder einen Formular-Dienst ersetzt werden.
