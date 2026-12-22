📊 Vertriebs-Dashboard – Power BI

Interaktives Power-BI-Dashboard zur Analyse von Verkaufszahlen: Umsatzentwicklung, Quartalsvergleich mit dem Vorjahr, Zielerreichung und Top-Kunden auf einen Blick.

Dashboard 2025

🎯 Zielsetzung

Das Dashboard beantwortet typische Fragen aus dem Vertrieb:

Wie entwickelt sich der Umsatz über die Monate?
Wie stehen die Quartale im Vergleich zum Vorjahr?
Wird das Umsatzziel erreicht?
Welche Kunden bringen den meisten Umsatz, und in welchen Monaten?
🧩 Aufbau
Visual	Inhalt
Umsatz nach Monat	Flächendiagramm mit dem Umsatzverlauf
Quartalstabelle	Umsatz pro Quartal mit Veränderung zum Vorjahr (YoY %)
KPI-Karte	Gesamtumsatz im gewählten Jahr
KPI: Umsatz vs. Ziel	Umsatz im Vergleich zum Umsatzziel, mit Abweichung in %
Zerlegungsstruktur	Umsatz aufgeschlüsselt nach Kunde und Monat, per Klick erweiterbar
Umsatz nach Kunde	Balkendiagramm der fünf umsatzstärksten Kunden
Jahresfilter	Datenschnitt, der alle Visuals auf ein Jahr filtert

Mit dem Jahresfilter lässt sich zwischen 2024 und 2025 wechseln:

Dashboard 2024

🗂️ Datenmodell

Zwei Tabellen, verbunden über die KundenID (1:n, ein Kunde hat viele Aufträge):

tbl_Kunden: KundenID, Firmenname
tbl_Aufträge: AuftragsID, KundenID, Datum, Betrag
DAX-Measures: Umsatz Vorjahr, Summe von Betrag YoY%, Umsatzziel

Datenmodell

🛠️ Technologien
Power BI Desktop (Visualisierung, Datenmodell)
Power Query (Datenaufbereitung)
DAX (Measures für Vorjahresvergleich und Umsatzziel)
Datenquelle: fiktive, KI-generierte Beispieldaten. Die Firmennamen dienen nur der Veranschaulichung, die Umsätze sind frei erfunden.
⚠️ Bekannte Einschränkungen
2025: Es liegen nur Daten von Januar bis Juni vor. Dadurch zeigen Q3 und Q4 im Vorjahresvergleich −100 %, und der Gesamtvergleich (−33,47 %) ist verzerrt.
2024: Es gibt keine Daten für 2023, deshalb bleibt die Spalte YoY % leer. Außerdem ist für 2024 kein Umsatzziel hinterlegt, die KPI zeigt „Ziel: (Leer)“ und „+Unendlich %“.
Umsatzziel 2025: Das Ziel wird mit den Daten von Januar bis Juni verglichen. Ob es für das Halbjahr oder das Gesamtjahr gilt, ist im Measure noch nicht klar abgegrenzt.
🚀 Nächste Schritte
Vorjahresvergleich nur für Zeiträume mit vorhandenen Daten (Year-to-Date)
Leere Quartale ausblenden
Umsatzziel für 2024 ergänzen und den Zeitraum des Ziels festlegen
Beschriftungen vereinheitlichen (z. B. „Summe von Betrag“ in „Umsatz“ umbenennen) und Layout auf ein Raster ausrichten
Automatische Aktualisierung der Daten, z. B. über Power Automate
👤 Autor

Ilias El Yazidi – Informatikstudent an der Frankfurt University of Applied Sciences
