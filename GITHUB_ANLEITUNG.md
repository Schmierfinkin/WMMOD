# 📘 Schritt-für-Schritt Anleitung: GitHub Pages einrichten

Diese Anleitung zeigt Ihnen, wie Sie Ihre interaktive Concept Map auf GitHub Pages veröffentlichen.

## 📋 Was Sie brauchen

- [ ] Einen GitHub Account (kostenlos auf [github.com](https://github.com))
- [ ] Die Datei `concept_map_wissen.html`
- [ ] Die Datei `README.md`
- [ ] Optional: Ein Screenshot der Map als `screenshot.png`

## 🚀 Schritt 1: GitHub Repository erstellen

1. **Gehen Sie zu GitHub**: [github.com](https://github.com)
2. **Klicken Sie auf** das grüne **"New"** oder **"+"** Symbol oben rechts
3. **Wählen Sie** "New repository"

### Repository-Einstellungen:
- **Repository name**: `concept-map-wissen` (oder ein anderer Name Ihrer Wahl)
- **Description**: "Interaktive Concept Map zum Thema Wissen - Studienarbeit"
- **Public** auswählen (damit GitHub Pages funktioniert)
- ✅ **Initialize with README** NICHT anhaken (wir haben schon eine)
- Klicken Sie auf **"Create repository"**

## 📤 Schritt 2: Dateien hochladen

### Option A: Über die Web-Oberfläche (einfachste Methode)

1. **In Ihrem neuen Repository** klicken Sie auf **"uploading an existing file"**
2. **Ziehen Sie folgende Dateien** in das Upload-Feld:
   - `concept_map_wissen.html`
   - `README.md`
   - Optional: `screenshot.png` (Screenshot Ihrer Map)

3. **Unten** bei "Commit changes":
   - Titel: "Initial commit - Concept Map hochgeladen"
   - Klicken Sie **"Commit changes"**

### Option B: Mit Git (für Fortgeschrittene)

```bash
# Repository klonen
git clone https://github.com/IHR-USERNAME/concept-map-wissen.git

# In das Verzeichnis wechseln
cd concept-map-wissen

# Dateien hineinkopieren (concept_map_wissen.html und README.md)

# Dateien hinzufügen
git add .

# Commit erstellen
git commit -m "Initial commit - Concept Map hochgeladen"

# Hochladen
git push origin main
```

## 🌐 Schritt 3: GitHub Pages aktivieren

1. **In Ihrem Repository** klicken Sie oben auf **"Settings"** (Zahnrad-Symbol)
2. **In der linken Seitenleiste** scrollen Sie zu **"Pages"**
3. **Unter "Source"**:
   - Branch: **main** auswählen
   - Folder: **/ (root)** auswählen
4. **Klicken Sie** auf **"Save"**

⏳ **Warten Sie 1-2 Minuten** - GitHub baut Ihre Seite

5. **Aktualisieren Sie die Seite** - oben erscheint ein grüner Kasten:
   > ✅ "Your site is live at https://IHR-USERNAME.github.io/concept-map-wissen/"

## 🎉 Schritt 4: Testen

1. **Klicken Sie auf den Link**: `https://IHR-USERNAME.github.io/concept-map-wissen/concept_map_wissen.html`
2. **Ihre Concept Map sollte jetzt live sein!**

## 📝 Schritt 5: README anpassen

1. **Gehen Sie zurück** zu Ihrem Repository
2. **Klicken Sie** auf `README.md`
3. **Klicken Sie** auf das Stift-Symbol (Edit)
4. **Ersetzen Sie**:
   - `IHR-USERNAME` → Ihr GitHub-Benutzername
   - `IHR-REPOSITORY-NAME` → `concept-map-wissen` (oder Ihr gewählter Name)
   - `[Ihr Name]` → Ihr echter Name
   - `[Ihr Studiengang]` → z.B. "Wirtschaftsinformatik"
   - `[Ihre Hochschule]` → z.B. "Universität Beispielstadt"
   - `ihre.email@beispiel.de` → Ihre E-Mail (optional)

5. **Klicken Sie** unten auf **"Commit changes"**

## 🔗 Ihr finaler Link

Ihre Concept Map ist jetzt erreichbar unter:

```
https://IHR-USERNAME.github.io/concept-map-wissen/concept_map_wissen.html
```

**Für die README-Startseite:**
```
https://IHR-USERNAME.github.io/concept-map-wissen/
```

## 📱 Bonus: QR-Code erstellen

1. **Gehen Sie zu**: [qr-code-generator.com](https://www.qr-code-generator.com/)
2. **URL eingeben**: Ihre GitHub Pages URL
3. **QR-Code generieren** und herunterladen
4. **In Ihre Studienarbeit einfügen** mit Text:
   > "Scannen Sie den QR-Code für die interaktive Concept Map"

## 🖼️ Screenshot erstellen (optional aber empfohlen)

1. **Öffnen Sie** Ihre Concept Map im Browser
2. **Drücken Sie** `F11` für Vollbild (oder zoomen Sie raus)
3. **Screenshot machen**:
   - Windows: `Win + Shift + S` oder Snipping Tool
   - Mac: `Cmd + Shift + 4`
4. **Speichern als** `screenshot.png`
5. **Hochladen** zu GitHub (gleiche Methode wie vorher)

## ✅ Checkliste für Ihre Studienarbeit

- [ ] GitHub Repository erstellt und öffentlich
- [ ] `concept_map_wissen.html` hochgeladen
- [ ] `README.md` hochgeladen und angepasst
- [ ] GitHub Pages aktiviert
- [ ] Link getestet und funktioniert
- [ ] Screenshot erstellt und hochgeladen
- [ ] QR-Code generiert (optional)
- [ ] Link in Studienarbeit eingebaut

## 📖 Link in der Studienarbeit zitieren

### Im Text:
```
Die interaktive Concept Map wurde als webbasierte Anwendung entwickelt 
und ist online verfügbar (siehe Anhang A oder QR-Code).
```

### Im Anhang:
```
Anhang A: Interaktive Concept Map

Die vollständige interaktive Version dieser Concept Map ist online 
verfügbar unter:

https://IHR-USERNAME.github.io/concept-map-wissen/concept_map_wissen.html

Alternativ: QR-Code scannen [QR-Code hier einfügen]
```

### Im Literaturverzeichnis:
```
Nachname, V. (2024). Interaktive Concept Map: Wissen [Digitale Concept Map]. 
GitHub Pages. https://IHR-USERNAME.github.io/concept-map-wissen/
```

## 🆘 Häufige Probleme

### Problem: "404 - Seite nicht gefunden"
**Lösung**: 
- Warten Sie 2-3 Minuten nach der Aktivierung
- Prüfen Sie, ob der Branch "main" ausgewählt ist
- Aktualisieren Sie die Seite (Strg + F5)

### Problem: README wird nicht angezeigt
**Lösung**: 
- Datei muss genau `README.md` heißen (Großschreibung beachten)
- In GitHub im Repository sollte die README automatisch unten angezeigt werden

### Problem: Concept Map lädt nicht
**Lösung**:
- Prüfen Sie die vollständige URL mit `/concept_map_wissen.html` am Ende
- Öffnen Sie die Browser-Console (F12) für Fehlermeldungen

## 🎓 Tipps für die Präsentation

1. **Testen Sie vorher**: Öffnen Sie den Link auf einem anderen Gerät
2. **Backup**: Haben Sie die HTML-Datei auch lokal auf USB dabei
3. **Browser**: Verwenden Sie Chrome oder Edge für beste Kompatibilität
4. **Internet**: Stellen Sie sicher, dass Internet verfügbar ist

## 📧 Hilfe benötigt?

- **GitHub Dokumentation**: [docs.github.com/pages](https://docs.github.com/pages)
- **GitHub Support**: [support.github.com](https://support.github.com)

---

**Viel Erfolg mit Ihrer Studienarbeit! 🎓**