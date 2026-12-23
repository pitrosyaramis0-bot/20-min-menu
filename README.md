# 20-Minuten Menu — Android-project

Dit is de broncode voor de eerste Android-testversie, gebaseerd op het aangeleverde HTML-prototype.

## Wat zit erin
- De vier aangeleverde recepten (maandag t/m donderdag).
- Vergrendeling van dinsdag t/m donderdag achter Pro.
- Boodschappenlijst die lokaal op het toestel wordt bewaard.
- Paywall-ontwerp met €5/maand en een voorgestelde proefperiode van 3 dagen.
- Capacitor-configuratie en een Codemagic-workflow om in de cloud een test-APK te bouwen.

## Belangrijk
Dit ZIP-bestand is **broncode**, nog geen APK. De Pro-knop voert bewust geen nep-aankoop uit. Google Play Billing, server-side aankoopvalidatie, herstel van aankopen, privacyverklaring en echte video-inhoud moeten nog worden gekoppeld. De proefperiode, prijs, voorwaarden en opzegregels moeten vóór publicatie correct worden ingesteld in Google Play Console. De test-APK is een debug-build en niet geschikt voor Play Store-publicatie.

## APK bouwen via Codemagic (alleen telefoon nodig)
1. Maak een gratis account op [Codemagic](https://codemagic.io/signup) met je e-mailadres.
2. Maak een GitHub-account op [GitHub](https://github.com/signup) als je dat nog niet hebt.
3. Maak op GitHub een nieuwe **private repository** met de naam `20-minuten-menu`.
4. Pak dit ZIP-bestand uit op je telefoon met de Bestanden-app.
5. Upload de bestanden en mappen uit de uitgepakte projectmap naar de hoofdmap van je GitHub-repository. Zorg dat `package.json`, `capacitor.config.json`, `codemagic.yaml`, `README.md` en de map `www` in de hoofdmap staan.
6. Ga in Codemagic naar **Add application**, kies GitHub en geef Codemagic alleen toegang tot deze repository.
7. Selecteer de repository. Codemagic leest `codemagic.yaml`; start de workflow **20-Minuten Menu - Android APK**.
8. Als de build slaagt, download je de APK bij **Artifacts** en open je die op je Android-telefoon om te installeren. Android kan vragen om installatie vanuit deze bron toe te staan.

Codemagic ondersteunt cloud builds voor mobiele apps en kan GitHub-repositories gebruiken. De eerste build is ongetekend/debug en bedoeld om te testen. Voor een blijvende release en Google Play is later een eigen ondertekensleutel en een release AAB nodig.

## Nog nodig voor publicatie
- Definitieve app-iconen, screenshots en storeteksten.
- Privacybeleid op een publieke URL en ingevulde Play Console-gegevens.
- Google Play Billing-integratie en veilige validatie van abonnementen.
- Product-ID voor het maandabonnement en correcte proefperiode.
- Testen op echte Android-toestellen en Play Console-testtracks.
