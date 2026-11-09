# API

Technische Referenz für Entwickler.

## Endpunkte (Beispiel)

| Methode | Pfad | Beschreibung |
|---------|------|--------------|
| `GET` | `/api/v1/status` | Gesundheit der Anwendung prüfen |
| `GET` | `/api/v1/items` | Liste aller Elemente |
| `POST` | `/api/v1/items` | Neues Element anlegen |

## Authentifizierung

API-Anfragen erfordern einen gültigen API-Key im Header:
```
Authorization: Bearer <DEIN_API_KEY>
```

## Fehlercodes

| Code | Bedeutung |
|------|-----------|
| 200 | Erfolg |
| 400 | Ungültige Anfrage |
| 401 | Nicht authentifiziert |
| 404 | Nicht gefunden |
| 500 | Interner Serverfehler |

---

Dies ist eine Platzhalter-Dokumentation. Passe die Endpunkte an dein Projekt an.