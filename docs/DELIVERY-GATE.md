# Delivery-Gate der Filzmann Full Suite

Das Delivery-Gate bündelt die wiederholbaren Prüfungen vor jedem Releasekandidaten. Ein Release darf nur aus sauberen App-Repositories gebaut werden.

`scripts/check-flz-full-suite-delivery` führt den strikten Parent-Fast-Pfad einschließlich der Parent-Contract-Tests genau einmal aus und startet danach nur die Delivery-spezifischen Prüfungen. Ein separater `scripts/check-fast` unmittelbar davor ist im selben Releasepfad nicht erforderlich.

## Stufe 1: lokale Pflichtprüfung

```bash
cd <WORKSPACE_ROOT>
scripts/check-flz-full-suite-delivery
```

Geprüft werden:

- App-Metadaten mit enthaltenem OpenDesk-Boden Nextcloud 33, der explizit
  über `NEXTCLOUD_TARGET_MAJOR` gewählten Release-Zielmajor und PHP ab 8.3;
  jede deklarierte Obergrenze benötigt zuvor den lückenlosen
  Future-Compatibility-Nachweis,
- eigenständige Fachapp-Verträge ohne ungültige Manifest- oder harte OrgSuite-Abhängigkeiten,
- AGPL-Lizenz, README, Changelog und App-Anweisungen,
- fehlende lokale, ungültige oder WordPress-spezifische Produktionsverweise,
- Symlinks und Shell-Syntax,
- alle schnellen PHP- und JavaScript-Tests,
- reproduzierbarer Paketbau, Archivwurzeln und SHA-256-Prüfsummen,
- sechs Produktbundles mit Installer sowie das vollständige Suite-Bundle.

Der Installer-Contract wird mit einer künstlichen Nextcloud-/`occ`-Umgebung
geprüft: Das erste Fachprodukt bleibt ohne aktivierte OrgSuite, jede der
fünfzehn möglichen Produktpaarungen aktiviert OrgSuite, der vollständige
Suite-Installer aktiviert alle katalogisierten Bundle-Apps, und manipulierte
Prüfsummen werden abgewiesen. LocalBase gehört nicht zu den Bundles. Der
Nachweis weiterer erforderlicher Kategorie-B-Provider bleibt ein zusätzliches
Installations- und Delivery-Gate.

## Stufe 2: Nextcloud-Container

```bash
RUN_DDEV_CHECKS=1 scripts/check-flz-full-suite-delivery
```

Diese Stufe ergänzt den Nextcloud-Status und prüft, ob alle sieben
katalogisierten Bundle-Apps aktiviert sind. Die erforderlichen öffentlichen
Provider müssen zusätzlich kompatibel und verfügbar sein.

DDEV ist keine Vorlage für Produktion. DDEV-Pfade, Benutzer, Containerpfade, PHP-Binaries, Datenbankzugänge und andere lokale Annahmen dürfen nicht auf die Zielumgebung übertragen werden. Für Staging oder Produktion werden reale Pfade, Benutzer, `apps_paths`, PHP-Binary und CLI-Memory-Limit separat ermittelt und der Umgebungswechsel ausdrücklich benannt.

## PHP-Abdeckung

Die isolierten PHP-Tests können zusätzlich mit Xdebug/PHPCOV gemessen werden. Die Entwicklungsabhängigkeit wird aus dem versionierten Lockfile installiert und nicht in die App-Archive gepackt:

```bash
cd <WORKSPACE_ROOT>/nextcloud-dev
ddev xdebug on
cd ..
scripts/measure-flz-full-suite-php-coverage.sh
cd nextcloud-dev
ddev xdebug off
```

Der Bericht liegt unter `build/coverage/php-summary.tsv`. Das Skript erzwingt standardmäßig mindestens 40 Prozent Gesamt-Line-Coverage; ein bewusst höherer Grenzwert kann über `MIN_TOTAL_COVERAGE` gesetzt werden.

Zusätzlich vergleicht das Gate jede App und den Gesamtwert mit der versionierten Baseline unter `scripts/flz-full-suite-php-coverage-baseline.tsv`. Ein Rückgang einer einzelnen App wird damit auch dann abgelehnt, wenn eine andere App den Gesamtwert ausgleicht. Die Baseline wird bei nachweislich verbesserter Testabdeckung angehoben; ein Absenken ist keine reguläre Lösung für einen fehlgeschlagenen Testlauf und muss als bewusste Ausnahme begründet werden.

## TDD-Vertrag

Neue Fachlogik, Fehlerkorrekturen, Berechtigungen, Validierungen und Konfliktregeln werden grundsätzlich test-first nach Rot – Grün – Refactor entwickelt. Für neuen oder wesentlich geänderten ausführbaren Code werden mindestens 85 Prozent Line-Coverage angestrebt. Sicherheitskritische Regeln benötigen unabhängig von der Prozentzahl relevante Allow-, Deny- und Grenzfälle.

Technische Spikes und reine UI-Erkundungen dürfen vorübergehend ohne vorgelagerten Test entstehen. Vor der Übernahme in Produktivcode werden sie verworfen oder durch passende Unit-, Contract-, Integrations-, Layout- oder Browsertests abgesichert. PHP- und JavaScript-Coverage werden nicht zu einer gemeinsamen Kennzahl vermischt.

Die aktuell verbindlichen PHP- und JavaScript-Baselines werden ausschließlich
in `scripts/flz-full-suite-php-coverage-baseline.tsv` und
`scripts/flz-full-suite-js-coverage-baseline.tsv` geführt. Beide enthalten FLZ
Recruitment und Akut als eigene Fachprodukte; diese Dokumentation dupliziert die
veränderlichen Messwerte nicht.

JavaScript ist über Syntax-, Komponenten-, Contract- und Fake-DOM-Smokes abgesichert. Dafür wird noch keine Prozentzahl ausgewiesen: Ein V8-Wert wäre bei den teilweise statischen DOM-/Quellverträgen keine belastbare Aussage über tatsächlich ausgeführte Browserlogik. Browsernahe JS-Line-Coverage bleibt ein eigener Ausbaupunkt und wird nicht mit der PHP-Zahl vermischt.

## Stufe 3: authentifizierte HTTP-Smokes

Das verwendete Konto muss Nextcloud-Admin sein, weil der OrgSuite- und Raum-Smoke auch administrative Schutzgrenzen prüfen.

```bash
FLZ_SUITE_BASE_URL=https://nextcloud-dev.ddev.site \
FLZ_SUITE_USER=admin \
FLZ_SUITE_PASSWORD='…' \
RUN_DDEV_CHECKS=1 \
RUN_HTTP_SMOKES=1 \
scripts/check-flz-full-suite-delivery
```

Die HTTP-Smokes prüfen DOM-Verträge, API-Payloads, CSRF-Ablehnung, Adminschutz sowie selbstbereinigende Urlaub- und Raumbuchungsvorgänge.

## Stufe 4: Rechtematrizen

```bash
RUN_DDEV_CHECKS=1 \
RUN_ACCESS_MATRICES=1 \
scripts/check-flz-full-suite-delivery
```

Die Rechtematrizen erzeugen temporäre Konten und Gruppenmitgliedschaften für typische Allow-/Deny-Fälle und räumen sie auch bei Fehlern wieder auf. Sie verändern keine vorhandenen Fachdatensätze.

## Bedienungsregression

Verbindliches Prinzip ab 2026-12-04: „Was funktioniert, darf bleiben“. Ergänzt die bestehenden Gate-Stufen, ersetzt sie nicht. Vor jedem Release ist je betroffener App eine nachvollziehbare Auswirkungsanalyse des erlernten Bedienablaufs erforderlich, dokumentiert im App-Repository im Abschnitt „Bedienungsregression“ der manuellen Abnahmeprüfvorschrift: Referenzstand (Release/Tag/Commit und Plattformversion; ohne freigegebenen Stand ein eindeutig als solcher gekennzeichneter Entwicklungsreferenzstand), betroffene Rollen und Kernabläufe, Ergebnis je Ablauf (bestanden / fehlgeschlagen / nicht geprüft / nicht betroffen mit Begründung; projektspezifische Statusbegriffe der App haben Vorrang). Kernabläufe werden anhand stabiler semantischer Merkmale geprüft (Aktionen auffindbar, Bezeichnungen und Reihenfolge nachvollziehbar, Navigation erhalten, Berechtigungsgrenzen korrekt; bei relevanter Änderung zusätzlich Tastatur/Fokus, responsive Ansicht, Fehlersituationen und Standardwerte). Änderungen gemeinsamer UI-Komponenten (flz_shared) nennen zusätzlich die Verbraucherliste aus `flz_shared/README.md` und werden je Verbraucher geprüft. Unbegründete Bedienungsregressionen oder fehlende verpflichtende Nachweise blockieren die reguläre Freigabe; bei zulässigen Änderungen werden Handbuch, Screenshots und Release Notes (vorher / jetzt / warum / was ist zu tun) versionsbezogen aktualisiert.

## Releaseentscheidung

Vor einer externen Übergabe müssen mindestens Stufe 1 bis 3 erfolgreich sein. Stufe 4 ist verpflichtend, wenn Organisation, Gruppen, Hierarchie oder Berechtigungen verändert wurden.

Ein erfolgreiches Gate ersetzt nicht:

- die Neuinstallation auf dem Ziel-Staging-System,
- Backup und geprüften Rückbau,
- Datenschutz- und Mitbestimmungsfreigabe,
- eine externe Sicherheitsprüfung,
- die fachliche Abnahme durch die Auftraggeberin.

Auch ein grünes Gate ist keine dauerhafte Veröffentlichungsfreigabe. Die Freigabe muss den konkreten Releasekontext und die konkrete Version nennen.
