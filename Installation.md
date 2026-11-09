# Installation

So bringst du das Projekt lokal zum Laufen.

## Voraussetzungen

- Git
- Eine aktuelle LTS-Version der verwendeten Laufzeit / Sprache

## Schritte

1. Repository klonen:
   ```bash
   git clone https://github.com/lukewutz/kw.git
   cd kw
   ```
2. Abhängigkeiten installieren (je nach Projekt):
   ```bash
   # Beispiel – anpassen!
   npm install
   # oder
   pip install -r requirements.txt
   ```
3. Konfiguration anlegen:
   ```bash
   cp config.example.yaml config.yaml
   ```
   Anschließend `config.yaml` nach Bedarf bearbeiten.

4. Starten:
   ```bash
   # Beispiel – anpassen!
   npm start
   # oder
   python main.py
   ```

## Überprüfung

Nach dem Start sollte die Anwendung unter der konfigurierten Adresse erreichbar sein.

---

Siehe auch: [Nutzung](Nutzung.md)