---
layout: legal
legal_kind: privacy
app_name: "Network Problem Detector"
package_id: "at.persie0.networkdoctor"
title: "Datenschutzerklärung – Network Problem Detector"
permalink: /privacy/network-problem-detector/
---

# Datenschutzerklärung – Network Problem Detector

**Stand: 22. November 2026**

## 1. Verantwortlicher

**Marvin Perzi (Persie0)**, Angerdorf 6, 3822 Karlstein an der Thaya, Österreich. Kontakt: [persie0@protonmail.com](mailto:persie0@protonmail.com). [Impressum](https://persie0.github.io/translations_imprint/imprint-de.html).

Diese Erklärung bezieht sich auf die Android-App **Network Problem Detector** (`at.persie0.networkdoctor`) und die anhand ihres Quellcodes sowie der projektspezifischen Datenschutzhinweise geprüften Funktionen. Maßgeblich ist die tatsächlich installierte Version.

## 2. Kurzüberblick

Die App erfordert kein Nutzerkonto und enthält in der geprüften Version keine Werbe- oder Nutzungsanalysefunktionen. Ergebnisse und die letzten bis zu 20 Prüfzusammenfassungen werden grundsätzlich lokal gespeichert und nicht an den Anbieter hochgeladen. **Ausnahmen sind die bei Netzwerkprüfungen notwendigen Verbindungen zu externen Prüf- und DNS-Diensten sowie die Fehlerübermittlung in Release-Versionen.**

## 3. Lokale Netzwerkprüfung und Speicherung

Die App liest im Rahmen ihrer Funktion unter anderem Netzwerkzustand, Verbindungsart, Routing- und DNS-Eigenschaften, VPN-Indikatoren, WLAN-Merkmale sowie Ergebnisse von Verbindungsprüfungen. Diese Angaben dienen der Diagnose und der Anzeige empfohlener Schritte zur Fehlerbehebung. Die letzten bis zu 20 Prüfzusammenfassungen (Zeitpunkte, Bewertungen und Problemkennungen bzw. -bezeichnungen) werden in privaten App-Einstellungen auf dem Gerät abgelegt.

Die App benötigt die Android-Berechtigungen `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE` und `INTERNET`. Sie fordert keine Standort- oder Telefonberechtigung an und liest nach dem dokumentierten Funktionsumfang keine WLAN-SSID/BSSID, Kontakte, Werbe-ID oder Liste installierter Apps. Das Android-Cloud-Backup der App ist deaktiviert. Lokal gespeicherte Inhalte können durch Zurücksetzen der App-Daten oder Deinstallation gelöscht werden.

## 4. Externe Verbindungstests

Für die Netzwerkdiagnose kontaktiert die App öffentliche Internet-Endpunkte, insbesondere von Google, Cloudflare und example.com, sowie die DNS-Server des verwendeten Netzwerks. Es können HTTP-/HTTPS-Verbindungsprüfungen, DNS-Abfragen (einschließlich DNS-over-HTTPS und bei konfiguriertem privatem DNS DNS-over-TLS), TCP-Erreichbarkeitstests und bei nicht getakteten Verbindungen ein kurzer Durchsatztest stattfinden. Diese Prüfungen können automatisch beim Start oder bei Netzänderungen erfolgen.

Wie bei gewöhnlichem Internetverkehr können die kontaktierten Dienste und Netzbetreiber technisch bedingt die öffentliche IP-Adresse, Zeitpunkte, angefragte Hostnamen und weitere Verbindungsmetadaten sehen und gemäß ihren eigenen Datenschutzhinweisen verarbeiten. Der Anbieter übermittelt dabei keine gespeicherte Diagnosehistorie, Kontaktdaten oder Werbekennungen als zusätzlichen Nutzdatenbestand. Für Verarbeitung durch eigenständige externe Dienstanbieter gelten deren jeweilige Informationen und Rechtsgrundlagen.

## 5. Fehlerberichte (nur veröffentlichte Versionen)

Bei unerwarteten Fehlern kann die App über die Sentry-Bibliothek einen Fehlerbericht an die vom Anbieter selbst gehostete **GlitchTip**-Instanz senden. Dieser kann Stacktraces, App-Version und technische Fehlerereignisse umfassen. Die konfigurierte Verarbeitung entfernt Benutzer-, Geräte-, Betriebssystem-, GPU- und Spracheinstellungen aus den vorgesehenen Berichtsfeldern; Screenshots, Bildschirminhalte und vollständige Diagnoseergebnisse werden nicht absichtlich beigefügt. Durch den Serverzugriff fällt technisch bedingt außerdem die öffentliche IP-Adresse an. Eine vollständige Anonymität aller Fehlerdaten kann nicht zugesichert werden.

Zweck ist die Erkennung und Behebung von Fehlern (berechtigtes Interesse an der technischen Zuverlässigkeit der App, Art. 6 Abs. 1 lit. f DSGVO, soweit anwendbar). Debug-Versionen versenden laut Quellcode keine Fehlerberichte. Die geprüfte App bietet keinen eigenen Schalter zur Deaktivierung dieser Berichte.

## 6. Freiwilliges Teilen

Nur wenn Sie die Teilen-Funktion auswählen, wird eine Textzusammenfassung an die Android-Teilenoberfläche übergeben. Der Bericht soll keine Netzwerkadressen oder Kennungen enthalten. Ob und an wen er gesendet wird, entscheiden Sie. Ab diesem Zeitpunkt können die Datenschutzbedingungen des gewählten Empfangsdienstes gelten.

## 7. Speicherdauer, Empfänger und Übermittlungen

Die lokale Liste ist auf die letzten 20 Prüfungen begrenzt und kann durch das Löschen der App-Daten entfernt werden. Fehlerberichte und technisch notwendige Serverprotokolle werden nur so lange aufbewahrt, wie dies für Fehleranalyse, Sicherheit und Betrieb erforderlich ist; eine verbindliche konkrete Löschfrist des Servers ist in den geprüften Quellen nicht dokumentiert und sollte vor Veröffentlichung ergänzt werden. Externe Testdienste können eigene Aufbewahrungsfristen und Verarbeitungsorte haben. Internationale Übermittlungen durch diese unabhängigen Dienste sind möglich; deren Garantien sind ihren Datenschutzhinweisen zu entnehmen.

## 8. Ihre Rechte und Kontakt

Soweit personenbezogene Daten durch den Verantwortlichen verarbeitet werden, gelten die Rechte auf Auskunft, Berichtigung, Löschung, Einschränkung, gegebenenfalls Datenübertragbarkeit und Widerspruch nach der DSGVO. Anfragen: [persie0@protonmail.com](mailto:persie0@protonmail.com). Beschwerden können bei einer zuständigen Datenschutzaufsichtsbehörde, insbesondere der [österreichischen Datenschutzbehörde](https://dsb.gv.at/), eingereicht werden.

## 9. Änderungen

Bei wesentlichen Änderungen der Datenverarbeitung wird diese Erklärung aktualisiert. Eine separate Einwilligung wird eingeholt, soweit sie gesetzlich erforderlich ist.
