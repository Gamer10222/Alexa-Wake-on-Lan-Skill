# Alexa-Skill: Zwei PCs per Wake-on-LAN starten

„Alexa, schalte Gaming Rechner ein“ → der Skill meldet das an Amazon → dein Echo sendet das Startsignal (Magic Packet) im Heimnetz → der PC startet.

Dieses Verfahren ist Amazons offizielle [Wake-on-LAN-Schnittstelle](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-wakeonlancontroller.html). Du brauchst keine Portfreigabe und keinen Raspberry Pi. Der Skill bleibt im Entwicklungsmodus und wird nicht veröffentlicht.

Der Skill schaltet nur **ein**. Auf „ausschalten“ antwortet er mit einem Fehler. In der Alexa-App siehst du nicht, ob ein PC gerade läuft.

## Was du brauchst

- Echo, Echo Dot, Echo Plus, Echo Show, Echo Spot oder Echo Input im selben Netz wie die PCs. Den Echo Pop nennt [Amazons Geräteliste](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-wakeonlancontroller.html) nicht. Ein Gäste-WLAN oder anderes VLAN funktioniert in der Regel nicht.
- Beide PCs per Netzwerkkabel angeschlossen (empfohlen).
- Amazon-Entwicklerkonto, angemeldet mit **demselben Amazon-Konto wie dein Echo**.
- AWS-Konto. **Achtung bei neuen Konten:** Der kostenlose Tarif endet nach sechs Monaten, danach [schließt AWS das Konto](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html). Für dauerhaften Betrieb musst du vorher auf den „Paid plan“ wechseln. Lambda hat auch dort ein [dauerhaft kostenloses Kontingent](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier.html); richte trotzdem ein Budget mit E-Mail-Warnung ein.

## 1. PCs vorbereiten (auf beiden)

1. **BIOS/UEFI:** „Wake on LAN“, „Power On by PCI-E“ oder ähnlich einschalten. „ErP“ bzw. „Deep Sleep“ ausschalten, falls vorhanden.
2. **Geräte-Manager** → Netzwerkadapter → Eigenschaften:
   - „Energieverwaltung“: „Gerät kann den Computer aus dem Ruhezustand aktivieren“ und „Nur Magic Packet kann Computer aus dem Ruhezustand aktivieren“ einschalten.
   - „Erweitert“: „Wake on Magic Packet“ aktivieren, ebenso „Shutdown Wake-On-Lan“, falls vorhanden.
3. **Schnellstart ausschalten:** Systemsteuerung → Energieoptionen → „Auswählen, was beim Drücken des Netzschalters geschehen soll“ → „Einige Einstellungen sind momentan nicht verfügbar“ → „Schnellstart aktivieren“ abwählen.
4. **MAC-Adresse der Kabelverbindung notieren** (PowerShell):

```powershell
Get-NetAdapter -Physical | Format-Table Name, InterfaceDescription, Status, MacAddress
```

**Wichtig:** Windows unterstützt das Aufwecken offiziell nur aus [Energiesparen und Ruhezustand](https://learn.microsoft.com/de-de/troubleshoot/windows-client/setup-upgrade-and-drivers/wake-on-lan-feature). Ob es nach dem Herunterfahren klappt, hängt von Mainboard und Netzwerkkarte ab.

## 2. Ohne Alexa testen

Fahre den Ziel-PC herunter und starte auf einem anderen Rechner im selben Netz:

```powershell
powershell -ExecutionPolicy Bypass -File .\Send-WakeOnLan.ps1 -Mac AA-BB-CC-DD-EE-FF
```

Hat der sendende Rechner mehrere Netzwerkkarten oder ein VPN, hänge die Broadcast-Adresse deines Netzes an, z. B. `-Broadcast 192.168.178.255`.

Mach erst weiter, wenn beide PCs starten. Sonst suchst du den Fehler später an der falschen Stelle. Startet ein PC nur aus dem Energiesparen, nutze künftig diesen Zustand statt „Herunterfahren“.

## 3. Skill anlegen

1. [Alexa Developer Console](https://developer.amazon.com/alexa/console/ask) öffnen → **Create Skill**.
2. Name: `Meine PCs`, Sprache: **German (DE)**.
3. Typ und Modell: **Smart Home**, Hosting: **Provision your own** → **Create skill**.
4. **Skill ID** kopieren (`amzn1.ask.skill…`).
5. Links **PERMISSIONS** → **Send Alexa Events** einschalten → unter „Alexa Skill Messaging“ auf **SHOW** und **Alexa Client Id** und **Alexa Client Secret** kopieren ([Amazon-Anleitung](https://developer.amazon.com/docs/alexaplus/smarthome/configure-permissions-events)).

## 4. Skill-Code in AWS bereitstellen

1. In der [AWS-Konsole](https://console.aws.amazon.com/) oben rechts die Region **Europa (Irland) eu-west-1** wählen. Sie ist für [deutsche Smart-Home-Skills vorgesehen](https://www.developer.amazon.com/docs/alexaplus/smarthome/implement-your-addon); andere Regionen lehnt die Vorlage ab.
2. **CloudFormation** öffnen → Stack erstellen, mit neuen Ressourcen → Vorlagendatei hochladen → `alexa-wol-template.yaml`.
3. Stack-Name: `alexa-wol`. Werte eintragen: Skill ID, Client Id und Secret aus Schritt 3, dazu Name und MAC-Adresse beider PCs.
4. Weiter, am Ende bestätigen, dass IAM-Ressourcen erstellt werden → absenden.
5. Bei „CREATE_COMPLETE“ unter **Ausgaben** die **LambdaArn** kopieren.

Wähle gut unterscheidbare Namen, die kein anderes Gerät und keine Alexa-Gruppe trägt.

## 5. Skill mit AWS und deinem Konto verbinden

**Endpoint:** Developer Console → dein Skill → **Smart Home** → LambdaArn bei **Default endpoint** einfügen, zusätzlich **Europe, India** anhaken und dieselbe ARN eintragen → **Save**.

**Sicherheitsprofil:** [Login with Amazon](https://developer.amazon.com/loginwithamazon/console/site/lwa/overview.html) → **Create a New Security Profile**. Name: `Heim PCs` (ohne „Amazon“, „AWS“ oder „Alexa“), Beschreibung frei, Privacy URL: `https://example.com`. Danach Client ID und Client Secret anzeigen lassen.

**Account Linking:** Developer Console → **ACCOUNT LINKING**:

| Feld | Wert |
|---|---|
| Web Authorization URI | `https://www.amazon.com/ap/oa` |
| Access Token URI | `https://api.amazon.com/auth/o2/token` |
| Client ID / Secret | aus dem **Login-with-Amazon-Profil** |
| Authentication Scheme | HTTP Basic |
| Scope | `profile:user_id` |

Speichern und unten alle **Alexa Redirect URLs** kopieren. Dann im Login-with-Amazon-Profil: Zahnrad → **Web Settings** → **Edit** → alle URLs bei **Allowed Return URLs** eintragen → speichern. Die Werte stammen aus [Amazons Anleitung](https://developer.amazon.com/docs/alexaplus/smarthome/set-up-account-linking-tutorial).

**Nicht verwechseln:** Es gibt zwei Paare aus Client ID und Secret. Das Paar von **PERMISSIONS** gehört in AWS, das von **Login with Amazon** ins Account Linking.

## 6. Aktivieren und ausprobieren

1. Alexa-App → **Mehr** → **Skills und Spiele** → **Deine Skills** → **Entwickler** → `Meine PCs` → aktivieren und bei Amazon anmelden.
2. „Alexa, suche nach neuen Geräten.“ Beide PCs sollten erscheinen.
3. PC herunterfahren und sagen: „Alexa, schalte Gaming Rechner ein.“

## Fehlersuche

Protokolle findest du in AWS (Region Irland) unter CloudWatch → Protokollgruppen → `/aws/lambda/alexa-wol`.

| Problem | Ursache und Lösung |
|---|---|
| Skill fehlt in der App | App und Developer Console nutzen verschiedene Amazon-Konten, oder die Skill-Sprache passt nicht. |
| Konto lässt sich nicht verknüpfen | Redirect URLs fehlen, oder die beiden Client-Paare sind vertauscht. Im Protokoll nach „AcceptGrant fehlgeschlagen“ suchen. |
| Keine Geräte gefunden | Endpoint prüfen. Steht nichts im Protokoll, stimmt die ARN oder die Skill ID nicht. |
| Protokoll: „ParameterNotFound“ | „Send Alexa Events“ einschalten, Skill in der App deaktivieren und neu aktivieren. |
| Protokoll: „HTTP 403“ | „Send Alexa Events“ prüfen, Skill neu aktivieren. |
| „WakeUp gesendet: HTTP 202“, PC bleibt aus | Amazon hat den Auftrag angenommen. Test aus Schritt 2 wiederholen; prüfen, ob Echo und PC im selben Netz sind. |

## Ändern und entfernen

- **Name oder MAC ändern:** CloudFormation → Stack `alexa-wol` → aktualisieren, vorhandene Vorlage behalten, Werte anpassen. Danach Geräte neu suchen.
- **Entfernen:** Skill in der App deaktivieren, Stack löschen, danach im AWS Systems Manager → Parameter Store `/alexa-wol/refresh-token` löschen. Diesen Eintrag legt der Skill selbst an.

## Sicherheit

- Nur dein Skill darf die AWS-Funktion über Alexa aufrufen; die Vorlage prüft dafür die Skill ID.
- Das Zugriffstoken liegt verschlüsselt im Parameter Store. Das Client Secret steht als Umgebungsvariable in der Funktion und ist für jeden mit Leserechten in deinem AWS-Konto sichtbar.
- Sichere das AWS-Konto mit Zwei-Faktor-Anmeldung und lege die Zugangsdaten im Passwortmanager ab.

## KI-Hinweis

Code und Dokumentation dieses Projekts wurden größtenteils mit KI erstellt (Perplexity Computer). Sie können Fehler enthalten. Prüfe den Code vor dem Einsatz und probiere ihn zuerst im Testlauf aus.

## Lizenz

[MIT](LICENSE)