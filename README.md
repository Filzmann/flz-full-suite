# Filzmann Full Suite für Nextcloud

Die Filzmann Full Suite führt sieben eigenständige Fachprodukte für Dienst-,
Assistenz-, Urlaubs-, Raum-, Bewerbungs-, Basisqualifizierungs- und
Akutschichtprozesse unter einer gemeinsamen Navigation und
Organisationskonfiguration. Der nächste Release-Candidate bündelt die sechs
lieferbaren Produkte mit OrgSuite, insgesamt sieben Apps. Erforderliche
Kategorie-B-Provider wie `flz_organization` müssen zusätzlich vor Auslieferung
über den geprüften Installationsvertrag nachgewiesen werden.

> Status: Der nächste Release Candidate muss den OpenDesk-Boden Nextcloud 33
> und seine ausdrücklich benannte Zielmajor enthalten. Die dafür nötigen
> app-lokalen Runtime-Nachweise sind noch nicht vollständig; derzeit besteht
> deshalb keine neue Delivery-Freigabe. PHP ab 8.3 bleibt vorgesehen.

## Bestandteile

| App | Aufgabe | Quellcode |
| --- | --- | --- |
| OrgSuite | Gemeinsame FLZ-/BR-Navigation und app-übergreifende Administration | [nextcloud-orgsuite](https://github.com/Filzmann/nextcloud-orgsuite) |
| Filzmann Kalender | Dienste, Termine, Sperrtermine, Personensuche und Meetinglücken | [nextcloud-flzcalendar](https://github.com/Filzmann/nextcloud-flzcalendar) |
| Assistenzplanung | Monatliche Wunschdienstplanung für dynamische Assistenzteams | [nextcloud-flzplaner](https://github.com/Filzmann/nextcloud-flzplaner) |
| Filzmann Urlaubsplanung | Geplante und genehmigte Urlaube mit Rechte- und Konfliktprüfung | [nextcloud-flzurlaub](https://github.com/Filzmann/nextcloud-flzurlaub) |
| Filzmann Rooms (`flzrooms`) | Zeitlich ausgerichtete, kollisionsfreie Raumbuchungen | [nextcloud-flzrooms](https://github.com/Filzmann/nextcloud-flzrooms) |
| Filzmann Recruitment (`flzrecruitment`) | Stellen, Personen, Bewerbungen und versionierte Interviews | [nextcloud-flzrecruitment](https://github.com/Filzmann/nextcloud-flzrecruitment) |
| Filzmann BQ-Planer (`flzbqplanung`) | Basisqualifizierungen, Curricula, Dozentinnen und Praxisreflexionen | noch nicht öffentlich veröffentlicht |
| Akutschichtvermittlung (`flz_akut`) | Bürobezogene Vermittlung kurzfristig offener Assistenzschichten | [nextcloud-flz-akut](https://github.com/Filzmann/nextcloud-flz-akut) |

Die sechs gebündelten Fachapps sind einzeln verkauf-, installier- und nutzbar. Jedes
Produktbundle bringt OrgSuite als kompatible Infrastruktur mit;
ab zwei Fachprodukten wird OrgSuite für gemeinsame Navigation und
Administration aktiviert. Fehlende Integrationspartner werden nicht als
Fehler behandelt: Die jeweilige Direktfunktion entfällt oder bleibt als
manueller Fachweg verfügbar.

Der versionierte Produktkatalog in OrgSuite trennt Menüzugehörigkeit,
Standalone-Fähigkeit und Bundle-Zugehörigkeit. Filzmann Recruitment gehört zum
gemeinsamen FLZ-Menü, zum vollständigen Archiv der Filzmann Full Suite und erhält ein eigenes
Produktpaket. Es wird nicht in Produktpakete anderer Fachapps aufgenommen.
Die Akutschichtvermittlung gehört zum vollständigen Suite-Archiv und erhält
ein eigenes Produktpaket. Der BQ-Planer ist bereits Menü- und
Standalone-Produkt, seine Full-Suite- und Einzelbundle-Flags bleiben bis zur
Release-Reife deaktiviert.

Navigation erteilt keine Rechte; schreibende und lesende Zugriffskontrollen
werden serverseitig in den jeweiligen Apps durchgesetzt. OrgSuite ist
mitgelieferte Infrastruktur und kein separat vermarktetes Fachprodukt.
LocalBase ist keine Laufzeit- oder Bundle-Abhängigkeit mehr.

## Installation und Abnahme

- [Produktarchitektur](docs/ARCHITECTURE.md)
- [Maschinenlesbares Hardcoding-Inventar](docs/HARDCODING-INVENTORY.json)
- [Staging-Installation](docs/INSTALLATION.md)
- [LDAP- und Univention-Betriebsvertrag](docs/LDAP-UNIVENTION.md)
- [Betrieb und Rückbau](docs/OPERATIONS.md)
- [Abnahmeprotokoll](docs/ACCEPTANCE.md)
- [Delivery-Gate und Testabdeckung](docs/DELIVERY-GATE.md)

Dieses Delivery-Repository führt keine unabhängige systemweite Roadmap. Die
aktive Cross-App-, Suite- und Delivery-Planung liegt ausschließlich im
Parent-Workspace unter `docs/zukunftsplan.md`; app-lokale Aufgaben verbleiben
in den jeweiligen App-Repositories. Abgelöste Planstände werden nicht als
zweite Dokumentwahrheit gepflegt; maßgeblich sind der Root-Zukunftsplan und
die App-Roadmaps.

Die sechs Produktbundles `flz-product-<app-id>-<release>.tar.gz`, das vollständige Suite-Bundle, Versionsmanifeste und SHA-256-Prüfsummen werden gemeinsam im jeweiligen GitHub-Release bereitgestellt. Produktinstallationen verwenden das enthaltene `install.sh` und nicht einzelne rohe Fachapp-Archive.

## Lizenz und Leistungen

Der Quellcode der Apps steht unter der GNU Affero General Public License v3.0. Installation, Einführung, Anpassung, Schulung, Wartung und Support können unabhängig davon als nicht exklusive Dienstleistungen vereinbart werden.

Fehler und Funktionswünsche gehören in das jeweils betroffene App-Repository. Sicherheitsrelevante Hinweise bitte nicht öffentlich mit personenbezogenen Daten dokumentieren, sondern über die privaten Security-Advisories des betroffenen GitHub-Repositories melden.
