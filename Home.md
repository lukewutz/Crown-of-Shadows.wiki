# ⚔️ Crown of Shadows (Mobile Edition)

> Ein nostalgisches 2D-Top-Down Action-RPG für Mobilgeräte, inspiriert von *Soul Knight* – mit visuellem Storytelling, dynamischem Moral-System und Schicksalsentscheidungen.

---

## 📖 Inhaltsverzeichnis

* [[1. Über das Spiel](https://www.google.com/search?q=%231-%C3%BCber-das-spiel)](https://www.google.com/search?q=%231-%C3%BCber-das-spiel)
* [[2. System-Architektur (Entkoppelte Module)](https://www.google.com/search?q=%232-system-architektur-entkoppelte-module)](https://www.google.com/search?q=%232-system-architektur-entkoppelte-module)
* [[System A: Touch Input & Controls](https://www.google.com/search?q=%23system-a-touch-input--controls)](https://www.google.com/search?q=%23system-a-touch-input--controls)
* [[System B: Character Controller & Combat](https://www.google.com/search?q=%23system-b-character-controller--combat)](https://www.google.com/search?q=%23system-b-character-controller--combat)
* [[System C: Moral & Narrative Tracker](https://www.google.com/search?q=%23system-c-moral--narrative-tracker)](https://www.google.com/search?q=%23system-c-moral--narrative-tracker)
* [[System D: Emote & Dialogue Engine](https://www.google.com/search?q=%23system-d-emote--dialogue-engine)](https://www.google.com/search?q=%23system-d-emote--dialogue-engine)
* [[System E: Dynamic Transformation System](https://www.google.com/search?q=%23system-e-dynamic-transformation-system)](https://www.google.com/search?q=%23system-e-dynamic-transformation-system)
* [[System F: Audio & Haptic Engine](https://www.google.com/search?q=%23system-f-audio--haptic-engine)](https://www.google.com/search?q=%23system-f-audio--haptic-engine)


* [[3. Story & Moral-Matrix](https://www.google.com/search?q=%233-story--moral-matrix)](https://www.google.com/search?q=%233-story--moral-matrix)
* [[4. Mobile-UI Layout & Display](https://www.google.com/search?q=%234-mobile-ui-layout--display)](https://www.google.com/search?q=%234-mobile-ui-layout--display)

---

## 1. Über das Spiel

**Crown of Shadows** ist ein Retro-Action-RPG in der Top-Down-Perspektive (stilistisch angelehnt an *Soul Knight*), entwickelt für Mobilgeräte im **Querformat (16:9 Landscape)**.

Der Spieler schlüpft in die Rolle eines jungen Prinzen, dessen Heimatreich von Schattenrittern zerstört wurde. Als einziger Überlebender flieht er verkleidet in die Welt. **Niemand weiß, dass er der Prinz ist** – für die Welt ist er nur ein anonymer Söldner mit einem verborgenen königlichen Siegel. Auf seiner Reise entscheidet nicht nur der Kampf über sein Schicksal, sondern die Frage: *Kann er die entführte Prinzessin vor seinem Rivalen retten oder verfällt er dem Schatten?*

---

## 2. System-Architektur (Entkoppelte Module)

Das Spiel ist in **6 voneinander unabhängige Systeme** unterteilt. Jedes System kapselt seine eigene Logik und kann isoliert programmiert, getestet und modular erweitert werden.

```text
               ┌──────────────────────────────────────┐
               │        Game Loop / Event Bus         │
               └──┬───┬────────┬──────────┬────────┬──┘
                  │   │        │          │        │
  ┌───────────────┘   │        │          │        └───────────────┐
  ▼                   ▼        ▼          ▼                        ▼
[Input System]    [Combat]  [Moral]   [Emotes]               [Audio/Haptics]
 (Touch/Joystick) (Actions) (State)   (Visuals)               (SFX/Vibe)
                               │          ▲
                               └──────────┘
                           (State Change Event)

```

### System A: Touch Input & Controls

**Aufgabe:** Erfasst alle Benutzereingaben auf Touchscreens und stellt standardisierte Input-Vektoren für den Player Controller bereit.

* **Funktionsumfang:**
* Dynamischer **Virtueller Analog-Joystick** (Floating Joystick auf der linken Bildschirmhälfte).
* **Action-Button Manager** (Schwert-Angriff, Magie-Zauber, Ausweichrolle auf der rechten Bildschirmhälfte).
* Übersetzung von Touch-Events in abstrakte Bewegungs- und Aktions-Signale (`moveVector`, `onAttackPressed`, `onDodgePressed`).


* **Unabhängigkeit:** Das Input-System weiß nichts von Monstern, Story oder Moral. Es verarbeitet rein Koordinaten und Touch-Zustände.

---

### System B: Character Controller & Combat Engine

**Aufgabe:** Verwaltung der Physik, Kollisionen, Bewegungszustände, Nah- und Fernkampf-Mechaniken sowie Schadensberechnung.

* **Funktionsumfang:**
* **Movement State Machine:** Wandern, Ausweichrolle (mit Unverwundbarkeits-Frames/i-Frames), Knockback.
* **Combo System:** 3-Stufen-Schwerthieb-Combo mit Zeitfenster-Abfrage.
* **Auto-Aim System:** Automatische Zielerfassung auf den nächstgelegenen Gegner im Umkreis für Magie-Projektile und Schwerthiebe.
* **Hitbox & Projectile Manager:** Erzeugung von Nahkampf-Hitboxes und Flugbahnen von Zaubersprüchen.


* **Unabhängigkeit:** Benötigt nur Input-Signale von System A und verarbeitet Treffer/Schaden über lokale Kollisionsboxen.

---

### System C: Moral & Narrative Tracker

**Aufgabe:** Speicherung und Verwaltung des globalen Ausrichtungs-Zustands (Licht vs. Schatten) und der Story-Fortschritte.

* **Funktionsumfang:**
* **Moral-Scale:** Numerischer Wert (z. B. `-100` [Schatten] bis `+100` [Licht]).
* **Rival-Progress-Timer:** Verfolgt den Fortschritt des Rivalen auf der Reise zur Prinzessin basierend auf Zeit und Spielerentscheidungen.
* **State Broadcaster:** Sendet Events aus (`ON_MORAL_CHANGE`, `ON_RIVAL_ADVANCED`), sobald Schwellenwerte erreicht werden.


* **Unabhängigkeit:** Enthält reine Daten und Logik. Sendet Signale an andere Systeme, ohne direkt visuelle Objekte zu manipulieren.

---

### System D: Emote & Dialogue Engine

**Aufgabe:** Text-arme, rein visuelle Kommunikation über Symbole, Emoticons und Entscheidungsoverlays.

* **Funktionsumfang:**
* **Emote Bubble Renderer:** Zeichnet animierte Symbol-Sprechblasen über Charakter-Sprites (z. B. Herz, gebrochenes Herz, Wut, Totenkopf, Krone).
* **Decision Window Manager:** Blendet bei interaktiven Story-Events minimalistische 2-Wege-Auswahlfenster ein (z. B. `[Helfen]` vs. `[Plündern]`).


* **Unabhängigkeit:** Erhält Triggersignale aus der Spielwelt und liefert die gewählte Option an System C (Moral) zurück.

---

### System E: Dynamic Transformation System

**Aufgabe:** Visuelle und funktionale Anpassung der Spielfigur und der Spielwelt basierend auf dem aktuellen Moralwert.

* **Funktionsumfang:**
* **Sprite & Aura Swap:** Ändert das Aussehen des Prinzen (helle Rüstung / strahlende Aura vs. dunkle Rüstung / violette Schatten-Aura).
* **VFX Controller:** Passt Effekte von Zaubern und Schwertstreichen an den Pfad an (Gold/Weiß vs. Rot/Schwarz).
* **Faction Reaction Manager:** Steuert das Verhalten neutraler NPCs (Dorfbewohner heißen dich willkommen vs. Wachen greifen dich an).


* **Unabhängigkeit:** Reagiert passiv auf Event-Signale von System C (Moral) und tauscht Texturen/Effekte aus.

---

### System F: Audio & Haptic Engine

**Aufgabe:** Erzeugung aller akustischen und spürbaren Rückmeldungen für den Spieler.

* **Funktionsumfang:**
* **Web Audio Synthesizer:** Generiert prozedurale 8-Bit / 16-Bit Soundeffekte (Schwerthieb, Zauber, Treffer) ohne externe Audiodateien.
* **Haptic Feedback Manager:** Löst über die `navigator.vibrate()` API kurze Smartphone-Vibrationen bei Treffern, Ausweichrollen oder kritischen Entscheidungen aus.


* **Unabhängigkeit:** Hört auf Ereignisse aller Systeme und spielt entsprechende Töne oder Vibrationen ab.

---

## 3. Story & Moral-Matrix

Der Verlauf des Spiels entscheidet sich an der Rettung der Prinzessin:

```text
                      [ Der Überlebende Prinz ]
                                 │
                   (Erkundung & Kämpfe in der Welt)
                                 │
                     [ Suche nach der Prinzessin ]
                                 │
               ┌─────────────────┴─────────────────┐
               ▼                                   ▼
   [ Prinz rettet die Prinzessin ]     [ Rival rettet die Prinzessin ]
               │                                   │
               ▼                                   ▼
    PFAD DES LICHTS (Held)              PFAD DES SCHATTENS (Böse)
    • Prinzessin erkennt dich.          • Prinzessin wendet sich dir ab.
    • Schmerz wird zu Hoffnung.         • Herz bricht, Schmerz wird zu Hass.
    • Thron-Rückeroberung als           • Tyrannen & Rivalen besiegen,
      gerechter König.                    selbst zum Schattenherrscher werden.

```

---

## 4. Mobile-UI Layout & Display

* **Ziel-Auflösung:** Responsive Canvas (optimiert für 16:9 Landscape).
* **HUD Overlay:**
* Oben links: Lebensbalken, Mana, Anzeige des gebrochenen Siegelamuletts.
* Oben rechts: Aktueller Moral-Indikator (Licht/Schatten-Icon).
* Unten links: Virtueller Joystick (Touch-Zone).
* Unten rechts: Interaktions-Buttons (Schwert, Magie, Ausweichrolle).



```text
+-------------------------------------------------------------------+
| [HP/MP Bar] [Siegel]                         [Moral: ☀️/🌙]       |
|                                                                   |
|                         ( Spiel-Canvas )                          |
|                                                                   |
|      (O)                                         (Magie)          |
|   Joystick                                (Schwert)               |
|                                                  (Ausweichen)     |
+-------------------------------------------------------------------+

```