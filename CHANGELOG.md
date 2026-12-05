# Changelog

## v0.9.1

- **Design**: Dark Mode — dunkle Farbgebung mit dezenten, modernen Akzentfarben
- **Design**: Angepasste Chart-Farben (heller/leuchtender) für bessere Lesbarkeit auf dunklem Hintergrund
- **Design**: Alle Inline-Styles auf CSS-Variablen umgestellt für konsistentes Theming

## v0.9.0

- **Design**: Visuelles Redesign — Inter-Font, modernere Farbpalette, feinere Schatten und Borders
- **Design**: Konsistentere Card-Styles, bessere Hover-Effekte, polierte Buttons
- **Design**: Verbessertes Mobile-Layout mit besserer Lesbarkeit und Touch-Targets
- **Design**: Navbar mit subtilerem Gradient und besserem Spacing

## v0.8.3

- **Prognose**: Liniendiagramm auf 1 Jahr gekürzt für bessere Lesbarkeit am Smartphone (Jahresvorschau bleibt in Tabelle)
- **Dashboard**: Prozentwerte direkt im Tortendiagramm-Ring sichtbar (ab 5%)
- **Dashboard**: Variable Ausgaben im Tortendiagramm jetzt in Blauton statt Orange — klare Trennung zwischen Ausgaben (blau) und Sparen (grün/lila)

## v0.8.2

- **Dashboard**: Tortendiagramm aller Kostenarten (Fixkosten, var. Ausgaben, Sparrate, ETF) mit Prozentangabe in Tooltips
- **Dashboard**: Hinweis ob variable Ausgaben auf 3-Monatsmittel oder Pauschalwert basieren
- **Dashboard**: „Ausgaben nach Kostenstelle" umbenannt zu „Ausgaben nach Fixkostenstelle"
- **Prognose**: Tortendiagramm entfernt (jetzt nur noch auf Dashboard)

## v0.8.1

- **Prognose**: Default-Wert für variable Ausgaben im Prognosereiter einstellbar (bisher fix 900 €)

## v0.8.0

- **Prognose**: "Was wäre wenn"-Simulation mit anpassbaren Parametern (Sparrate, ETF-Sparplan, ETF-Rendite, variable Ausgaben)
- **Prognose**: Szenario-Events — beliebig viele einmalige oder laufende Einnahmen/Ausgaben zu bestimmten Zeitpunkten simulieren
- **Prognose**: 5-Jahres-Ausblick mit Jahres-Stichtagen nach der monatlichen 12-Monats-Übersicht
- **Prognose**: Alle Monate zeigen jetzt den projizierten Endstand (worst case) nach allen Abzügen
- **Dashboard**: Sparkonto und Anlegekonto zeigen prognostizierten Stand inkl. monatlicher Einzahlungen
- **Dashboard**: Nutzkonto zeigt eingegebenen Vormonats-Endstand + berechneten frei verfügbaren Betrag
- **Konten**: Beim Speichern des Nutzkontos wird der aktuelle Monat automatisch als kreditiert markiert
- **Var. Ausgaben**: Monate mit unter 300 € Tagebuch-Einträgen nutzen den Default von 900 € statt das Mittel zu verzerren

## v0.7.0

- **Prognose**: Neue Spalte "ETF-Ertrag" zeigt kumulierten Zins-/Zinseszinsertrag (ohne Einzahlungen)
- **Prognose**: Diagramm "Einnahmen vs. Ausgaben" entfernt
- **Dashboard**: Sonderbuchungen fließen in Nutzkonto- und Frei-verfügbar-Kachel ein
- **Auto-Kredit**: Monatliche Gutschrift berücksichtigt Sonderbuchungen
- **Tagebuch**: Tagesdurchschnitt nutzt Kalendertage statt nur Tage mit Einträgen

## v0.6.0

- **Navigation**: Reiter "Ausgaben" umbenannt zu "Fixkosten"
- **Tagebuch**: Neue Kategorien: Lebensmittel, Snacks, Wohnung, Mobilität, Kleidung, Digitale Geräte, Fortgehen, Urlaub
- **Tagebuch**: "Kino" und "Konzert / Event" zusammengelegt zu "Vergnügen"
- **Tagebuch**: "Sondereinnahmen" (vorher "Boosts" im Konten-Reiter) hierhin verschoben — für gelegentliche Einnahmen wie Verkäufe
- **Prognose**: Spalte "Boost" umbenannt zu "Sonder"

## v0.4.0

- **Auto-Kredit alle Konten**: Sparkonto (+Sparrate) und Anlegekonto (+ETF-Rate + Rendite) werden am Monatsersten automatisch gutgeschrieben
- **Nicht-aliquote Zyklen**: Quartals- und Jahresausgaben/-einnahmen erscheinen nur in ihren Fälligkeitsmonaten statt aliquot verteilt
- **Fälligkeitsmonat**: Neues "Fällig im"-Feld bei Einnahmen und Ausgaben für nicht-monatliche Posten
- **Sonderbuchungen (Boosts)**: Einmalige geplante Einnahmen/Ausgaben zu bestimmten Zeitpunkten (z.B. Weihnachtsgeld, Nachzahlung)
- **Prognose**: Neue "Boost"-Spalte zeigt geplante Sonderbuchungen pro Monat
- **Prognose**: Einnahmen/Ausgaben-Balken variieren je nach Monat (non-aliquot)
- **Datenmodell**: `PlannedBoost`-Modell, `due_month`-Feld auf Expense/Income

## v0.3.0

- **Nutzkonto**: Automatische monatliche Gutschrift am Monatsersten (free_cash - Vormonats-Tagebuch)
- **Nutzkonto**: Tagebuch-Einträge reduzieren den angezeigten Kontostand in Echtzeit
- **Datenmodell**: Neues Feld `last_credited_month` für Buchungstracking
- **Logik**: `before_request`-Hook prüft bei jedem Zugriff ob Monatswechsel stattgefunden hat

## v0.2.0

- **Prognose**: Kuchendiagramm zeigt jetzt variable Ausgaben (Tagebuch) als eigenes orange Segment
- **Prognose**: Tabelle enthält neue Spalte "Var. Ausg." mit dem rollierenden 3-Monats-Mittel
- **Prognose**: Nutzkonto-Prognose berücksichtigt variable Ausgaben (free_cash - var_expenses pro Monat)
- **Dashboard**: Nutzkonto-Stand wird um laufende Tagebuch-Ausgaben reduziert
- **Dashboard**: "Frei verfügbar diesen Monat" zeigt Restbudget nach Tagebuch-Abzug
- **Tagebuch**: Neue Kategorien Arzt/Gesundheit und Friseur/Körperpflege
- **3-Monats-Mittel**: Default 600 € für Monate ohne Daten, danach echte Werte

## v0.1.0

- **Dashboard**: Finanzübersicht mit Einnahmen, Fixkosten, Sparrate, ETF, frei verfügbar
- **Dashboard**: Kontostand-Kacheln (Nutzkonto, Sparkonto, Anlegekonto)
- **Einnahmen/Ausgaben**: CRUD für Einnahmen und Ausgaben nach Kostenstellen
- **Tagebuch**: Tägliche variable Ausgaben tracken (Restaurant, Bar, Kino, Events, etc.)
- **Konten**: Kontostände und Sparraten konfigurieren
- **Prognose**: 12-Monats-Prognose mit Charts und Tabelle
- **Mobile**: PWA-ready, optimiert für iPhone-Nutzung
- **Deployment**: Render-Konfiguration mit PostgreSQL-Support
