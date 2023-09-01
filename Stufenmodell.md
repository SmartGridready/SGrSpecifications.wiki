# Stufenmodell für Funktionsprofile mit Steuer- oder Regelfunktion (P&C-Label)

Das SmartGridready Stufenmodell definiert die Komplexität von Steuer- oder Regelfunktionen für Produkt und Communicator.

Folgende Stufen sind möglich

| Stufe | Bezeichnung | Beschreibung |Beispiele |
|-------|-------------|--------------|----------|
|     1 | Aktivieren, deaktivieren | Die Schnittstelle ermöglicht das Umschalten zwischen zwei **diskreten** Betriebszuständen. | Freischalten und Sperren eines Boilers. |
|     2 | Diskret, diverse Betriebsmodi | Die Schnittstelle ermöglicht das Umschalten zwischen mehreren **diskreten** Betriebszuständen. | Vier Betriebszustände von Wärmepumpen gemäss dem Label "SG-Ready". Unterschiedliche, fix definierte Lademodi für Elektroautoladestationen. |
|     3 | Fix konfigurierte Kennlinien | Die Schnittstelle ermöglicht die Aktivierung verschiedener fix konfigurierter Kennlinien. (**Diskret**, weil begrenzte Anzahl Kennlinien). Netzdienliche Kennlinien, die auf Netzspannung reagieren können, werden auch ohne Kommunikation über die SmartGridready Schnittstelle dieser Stufe zugeordnet.  | Unterschiedliche Heiz- oder Batterielade/entladekurven auswählen für verschiedene Betriebsmodi als Reaktion auf Anforderungen aus dem Netz. Kennlinien, die netzdienliche Reaktionen ermöglichen (z.B. fixe Q(U) Kennlinie von Wechselrichtern). |
|     4 | Dynamische Werte | Die Schnittstelle ermöglicht das Setzen und Lesen von **kontinuierlichen** Sollwerten. Diese Stufe baut auf Stufe 2 auf. | Anpassen der Solltemperatur in einem thermischen Speicher, eines Soll-Ladestandes einer stationären oder Fahrzeugbatterie oder einer Leistungsgrenze eines Wechselrichters. |
|     5 | Variable Kennlinien | Die Schnittstelle ermöglicht das Setzen von **kontinuierlichen** Regelparametern bzw. Kennlinienwerten. Diese Stufe baut auf Stufe 3 auf. | Anpassen einer Heizkurve, einer Ladekurve für stationäre oder Fahrzeugbatterien oder einer Leistungskurve eines Wechselrichters. "Fahrplan" für Verhalten der Produkte (z.B. Uhrzeitabhängige Soll-Raumtemperaturen, Soll-Ladestände für Batterien) |
|     6 | Prognose | Die Schnittstelle ermöglicht über Energieproduktions- oder Lastprognosen neue Sollwerte und Regelparameter/ Kennlinienwerte zu setzen, bis hin zum Einbezug eines digitalen Zwillings. | Einbezug einer PV-Ertragsprognose zum Setzen der Solltemperatur in einem thermischen Speicher oder eines Ladestandes für stationäre oder Fahrzeugbatterien. |
|     m | Monitoring | Reine Monitoring Anwendungen, z.B. für einen Zähler werden als "0.m" gekennzeichnet. Eine Ladestation auf Stufe 4 mit Monitoring als Stufe "4.m". | Auslesen von Status-Rückmeldungen oder Messdaten für Monitoring Anwendungen oder zur Verwendung in der Steuerung. |
