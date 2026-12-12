# Datenschutzerklärung / Privacy Policy – FotoManager

**Stand / Last Updated:** 2026-12-05  
**Anbieter / Publisher:** Tollator  
**Kontakt / Support:** https://github.com/Tollator/foto-manager-releases/issues

---

## Deutsch

### 1. Grundsatz: 100 % lokal, keine Telemetrie, kein Cloud-Zwang
**FotoManager** ist eine lokale Windows-11-Desktop-Anwendung zur Verwaltung privater Foto-, Video- und Dokumentenbibliotheken (lokale Ordner und SMB-NAS).

- **Keine Telemetrie & kein Tracking:** FotoManager erhebt, speichert oder überträgt keinerlei Nutzungsstatistiken, Analysedaten, Werbe-IDs oder automatische Absturzberichte an den Entwickler oder Dritte.
- **Kein eigenes Backend:** Der Anbieter betreibt keine Server, auf denen deine Fotos, Videos, Gesichtserkennungsdaten, Kataloge oder Zugangsdaten gespeichert werden.
- **Lokale Speicherung:** Katalogdatenbank (`catalog.db`), Einstellungen (`settings.json`), Vorschaubilder, lokale Protokolle (`logs/`, `crashes/`) und nicht-destruktive `.xmp`-Sidecar-Dateien bleiben ausschließlich auf deinem PC bzw. in deinem selbst gewählten Bibliotheksordner.
- **Verschlüsselte Zugangsdaten:** Optional hinterlegte API-Schlüssel (Gemini, OpenAI) und OneDrive-OAuth-Tokens werden ausschließlich lokal auf deinem PC mittels Windows DPAPI (`DataProtectionScope.CurrentUser`) verschlüsselt gespeichert und niemals auf ein NAS oder an den Entwickler übertragen.

### 2. Optionale Netzwerkverbindungen (nur bei aktiver Nutzung)
FotoManager stellt **nur dann** Netzwerkverbindungen her, wenn du ausdrücklich eine der folgenden optionalen Funktionen nutzt:

1. **Kartenansicht & Ortsauflösung (Geocoding):**
   - Beim Öffnen der Kartenansicht werden Kartenkacheln (standardmäßig OpenStreetMap, optional vom Nutzer konfigurierte Anbieter wie MapTiler, Stadia Maps oder Thunderforest) sowie Leaflet-Kartenressourcen (`unpkg.com`) geladen.
   - Bei der Ortsauflösung (Reverse-/Forward-Geocoding) werden GPS-Koordinaten bzw. Suchbegriffe an OpenStreetMap Nominatim (`nominatim.openstreetmap.org`) übermittelt.
2. **Optionale Cloud-KI (Opt-in mit eigenem API-Key):**
   - Nur wenn du in den Einstellungen ausdrücklich einen eigenen API-Schlüssel für **Google Gemini** (`generativelanguage.googleapis.com`) oder **OpenAI** (`api.openai.com`) hinterlegst und manuell eine KI-Funktion startest (z. B. Bildanalyse, Verschlagwortung, KI-Bearbeitung, Best-Of-Video-Schnittliste), werden die ausgewählten Bild-/Videovorschauen an den von dir gewählten Anbieter übertragen. Es gelten die Datenschutzbestimmungen des jeweiligen Anbieters.
   - Bei Nutzung von **Ollama** (`http://localhost:11434`) verlassen keinerlei Daten deinen PC.
3. **Optionales Microsoft OneDrive Backup & Export (Opt-in):**
   - Nur wenn du dich ausdrücklich über Microsoft OAuth 2.0 (PKCE) anmeldest (`login.microsoftonline.com`) und ein Backup oder einen Upload startest, kommuniziert die App direkt mit der Microsoft Graph API (`graph.microsoft.com`), um Dateien in deinen eigenen OneDrive-Ordner hochzuladen.
4. **Optionale lokale KI-Modelle (ONNX-Download):**
   - Wenn du in den Einstellungen das Nachladen zusätzlicher lokaler ONNX-KI-Modelle (Gesichtserkennung, Fotocluster, OCR, lokale Motivsuche) auslöst, werden die Modellgewichte von GitHub (`github.com/deepinsight/insightface`) bzw. Hugging Face (`huggingface.co`) direkt in deinen lokalen App-Ordner geladen. Die eigentliche Bildanalyse erfolgt anschließend 100 % offline auf deinem PC.
5. **Optionales Feedback (`F11`):**
   - Feedback- und Fehlerberichte werden primär lokal gespeichert. Nur wenn du die Option *„Als GitHub Issue öffnen“* ausdrücklich aktivierst, wird dein Browser mit einer vorausgefüllten Issue-Seite unter `https://github.com/Tollator/foto-manager-releases/issues` geöffnet (private lokale Dateipfade und NAS-Pfade werden dabei automatisch entfernt).

### 3. Dateisystem-Zugriff
FotoManager benötigt Dateisystem-Zugriff ausschließlich, um die von dir ausgewählten lokalen und Netzwerk-Bibliotheksordner (Fotos, Videos, PDFs, `.xmp`-Sidecars) zu lesen, zu organisieren und auf deinen Wunsch hin Exporte oder Bearbeitungen durchzuführen. Originaldateien werden ohne deine ausdrückliche Bestätigung weder überschrieben noch gelöscht.

### 4. Löschung deiner Daten & Kontakt
Du hast jederzeit volle Kontrolle über alle lokal gespeicherten Daten. Beim Deinstallieren der Microsoft-Store-App entfernt Windows den App-Datencontainer automatisch; deine Original-Fotos und -Videos bleiben unberührt.

Bei Fragen zum Datenschutz wende dich bitte über https://github.com/Tollator/foto-manager-releases/issues an den Anbieter.

---

## English

### 1. Core Principle: 100% Local-First, Zero Telemetry, No Cloud Lock-In
**FotoManager** is a native Windows 11 desktop application for organizing private photo, video, and document libraries stored on local drives and SMB-NAS shares.

- **No Telemetry & No Tracking:** FotoManager does not collect, store, or transmit any usage analytics, advertising identifiers, personal profiles, or automatic crash reports to the publisher or third parties.
- **No Publisher Servers:** The publisher operates no backend servers storing your photos, videos, face recognition embeddings, catalog database, or credentials.
- **Local Storage Only:** Your SQLite catalog (`catalog.db`), settings (`settings.json`), thumbnail cache, local diagnostic logs, and non-destructive `.xmp` sidecar files remain strictly on your device or your chosen library folders.
- **Encrypted Local Credentials:** Optional API keys (Gemini, OpenAI) and Microsoft OneDrive OAuth tokens are stored exclusively on your local PC encrypted with Windows DPAPI (`DataProtectionScope.CurrentUser`).

### 2. Optional Network Connections (User-Initiated Only)
FotoManager initiates network requests **only** when you explicitly use one of the following optional features:

1. **Map View & Geocoding:**
   - Opening the map view loads map tiles (OpenStreetMap by default, or user-configured providers such as MapTiler, Stadia Maps, or Thunderforest) and Leaflet map assets (`unpkg.com`).
   - Reverse/forward geocoding sends GPS coordinates or place queries to OpenStreetMap Nominatim (`nominatim.openstreetmap.org`).
2. **Optional Cloud AI (Opt-In with Your Own API Key):**
   - Only when you enter your own API key for **Google Gemini** (`generativelanguage.googleapis.com`) or **OpenAI** (`api.openai.com`) and explicitly invoke an AI feature are selected media previews sent to that provider under their respective privacy policy.
   - Local **Ollama** (`http://localhost:11434`) stays strictly on your machine.
3. **Optional Microsoft OneDrive Backup & Export (Opt-In):**
   - Only when you sign in via Microsoft OAuth 2.0 PKCE (`login.microsoftonline.com`) and trigger an upload or backup does FotoManager communicate directly with Microsoft Graph (`graph.microsoft.com`) to write to your own OneDrive.
4. **Optional Offline AI Model Downloads (ONNX):**
   - When you choose to download optional offline ONNX models in Settings, model weights are fetched directly from GitHub (`github.com/deepinsight/insightface`) and Hugging Face (`huggingface.co`) into your local app data folder. All inference runs 100% offline thereafter.
5. **Optional Feedback (`F11`):**
   - Feedback reports are saved locally by default. Only if you explicitly check *"Open as GitHub Issue"* does your browser open a pre-filled issue page on `https://github.com/Tollator/foto-manager-releases/issues` with private file/NAS paths automatically scrubbed.

### 3. File System Access
File system access is used solely to browse, index, edit non-destructively (via `.xmp` sidecars), and export media in folders explicitly chosen by you. Original media files are never deleted or overwritten without explicit user confirmation.

### 4. Data Deletion & Contact
Uninstalling the Microsoft Store app removes its local container data automatically without affecting your original photo/video libraries. For privacy inquiries, please contact the publisher via https://github.com/Tollator/foto-manager-releases/issues.
