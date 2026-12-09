# Produktarchitektur der Filzmann Full Suite

Diese Datei beschreibt den geltenden Produkt- und Integrationsvertrag. Dieses
Delivery-Repository führt keine aktive systemweite Roadmap; sie liegt im
Parent-Workspace unter `docs/zukunftsplan.md`. Der aktuelle lokale
Kalenderkontext-/Feiertagsvertrag liegt in `flz_organization`; seine Aufnahme
in eine Auslieferung benötigt weiterhin Delivery-Gate und Staging-Abnahme.

## Produkte und Infrastruktur

Gebündelte Fachprodukte sind Filzmann Kalender (`flzcalendar`),
Assistenzplanung (`flzplaner`), Filzmann Urlaubsplanung (`flzurlaub`),
Filzmann Raumplaner (`flzrooms`), FLZ Recruitment (`flzrecruitment`) und die
Akutschichtvermittlung (`flz_akut`). OrgSuite ist mitgelieferte Infrastruktur
und kein eigenständiges Fachprodukt. LocalBase gehört seit dem Rückbau vom
28. November 2026 weder zur Laufzeit noch zu den Bundles.

Der BQ-Planer (`flzbqplanung`) ist als weiteres navigierbares
Entwicklungsprodukt katalogisiert. Seine `fullSuiteBundle`- und
`productBundle`-Flags bleiben bis zur dokumentierten Release-Reife `false`;
damit verändert er die aktuellen Lieferartefakte nicht.

Jedes Produktbundle enthält OrgSuite und genau ein Fachprodukt. Bei
genau einem aktiven Fachprodukt bleibt OrgSuite deaktiviert; ab zwei
Fachprodukten aktiviert der geprüfte Installer OrgSuite. Das vollständige
Suite-Bundle enthält die sechs Fachprodukte und OrgSuite. Weitere fachlich
erforderliche Kategorie-B-Provider müssen vor Auslieferung über den geprüften
Installationsvertrag nachgewiesen werden. Filzmann Recruitment und die
Akutschichtvermittlung besitzen jeweils ein eigenes Produktpaket und werden
nicht in die Pakete anderer Fachprodukte gelegt.

Der versionierte Produktkatalog in OrgSuite ist die kanonische Quelle für
stabile Produkt-ID, Produkttyp, Reihenfolge, technische Einstiegsroute,
Standalone-, Menü- und Bundle-Zugehörigkeit. Sichtbare Labels werden im
Übersetzungsbereich der jeweiligen App aufgelöst. Navigation erteilt keine
Rechte und die Aufnahme in den Katalog ersetzt keine serverseitige
Zielberechtigung.

Fachprodukte bleiben ohne optionale Provider nutzbar. Fehlende Apps führen zu
einem dokumentierten manuellen oder reduzierten Standalone-Weg und nicht zu
einem Installationsfehler.

## Navigation, Administration und Rechte

OrgSuite stellt die gemeinsamen FLZ-/BR-Einstiege und ab zwei FLZ-Produkten den
Einstieg zu app-übergreifenden Organisationseinstellungen bereit. Bei
Einzelinstallation stellt das Fachprodukt seinen eigenen Einstieg.
Persistenz, Validierung, geschützte Admin-API und Organisationsverwaltung der
gemeinsamen Organisationsdefinition liegen in `flz_organization`.

Navigation und Capability-Verfügbarkeit erweitern keine fachlichen Rechte.
Jede Fachapp erzwingt Lesen, Schreiben, Administration und konkrete
Zielobjekte serverseitig.

## Gemeinsame Verträge

Rollen, Bereiche, Assistenzteams, Hierarchie, Reihenfolge und Peergrenzen
stammen aus der konfigurierbaren `FlzOrganizationDefinition`. Fachapps führen
keine parallelen Rollenregister und greifen nicht direkt auf Tabellen,
Controller oder Assets anderer Fachapps zu.

Optionale Integrationen verwenden kleine read-only Events oder
öffentliche V1-Capability-Verträge in `flz_organization`. Filzmann Urlaubsplanung ist die schreibende Urlaubsquelle;
Filzmann Kalender konsumiert Abwesenheiten read-only. Fachliche Kalenderdaten
bleiben in der jeweils zuständigen Fachapp.

## Kalenderkontext und Jahreskalender

`flz_organization` führt Land, ISO-3166-2-Region und
fachliche IANA-Zeitzone organisationsweit. `DE`, `DE-BE` und
`Europe/Berlin` bleiben Bestandsdefaults. Persönliche Nextcloud-Zeitzonen
beeinflussen nur individuelle Anzeigen.

`flz_organization` liefert außerdem Schulferien und gesetzliche Feiertage als
regionsgebundenen read-only Jahresvertrag. Der OpenHolidays-Provider wird
validiert und zwischengespeichert; vorhandene Daten bleiben bei Ausfällen mit
erkennbarer Aktualität verfügbar. Filzmann Urlaubsplanung, Filzmann Kalender und Filzmann Raumplaner
entscheiden jeweils selbst über Darstellung und fachliche Wirkung.

## Delivery

Produktarchive enthalten keine Tests, Git-Metadaten, `AGENTS.md`, Symlinks,
Secrets oder fremde Fachprodukte. Manifest, innere und äußere SHA-256-Summen
und Archivwurzel sind Teil des Liefervertrags. Ein grünes lokales Gate ersetzt
weder frische Staging-Installation, Backup/Rückbau, Datenschutz- und
Mitbestimmungsprüfung noch fachliche Freigabe.
