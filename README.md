# Ducktory

Ducktory ist ein Enten-Konfigurator im Browser: Die Ente wird aus mehreren übereinander gelegten PNG-Ebenen (Hintergrund, Körper, Füße, Mund, Augen, Hut, Vordergrund) zusammengesetzt. Pro Ebene wählt man ein Teil aus, ordnet die Ebenen neu an und lädt das fertige Bild herunter oder kopiert es.

Die App läuft komplett im Browser (Blazor WebAssembly) und ist live unter **https://benjaminbiber.github.io/Ducktory/** erreichbar.

## Funktionen

- Eine Zeile pro Ebene mit Teilauswahl über `<` / `>` (blättert durch alle Bilder der Ebene)
- Sichtbarkeit pro Ebene per Checkbox ein- und ausschaltbar
- Reihenfolge der Ebenen über die Ebenen-Nummer änderbar
- **Randomize**: wählt für jede Ebene zufällig ein Teil
- **Bild herunterladen** als `Ente.png`
- **Bild kopieren** in die Zwischenablage (auf schmalen Displays ausgeblendet)
- Live-Vorschau auf einem `<canvas>`, responsives Layout für Desktop und Mobilgeräte
- Ebenen und Teile werden aus `images.yaml` gelesen, neue Bilder erscheinen also automatisch nach dem Deployment
- Im Code vorhanden, aber in der Oberfläche derzeit ausgeblendet: Hochladen ins Repository (benötigt ein GitHub-Token mit Schreibrechten, das nicht im Code liegt) und Anlegen neuer Ebenen-Ordner

## Technik

- Blazor WebAssembly auf **.NET 9** (`MeinBlazorProjekt/MeinBlazorProjekt.csproj`)
- [YamlDotNet](https://github.com/aaubry/YamlDotNet) zum Einlesen von `images.yaml`
- Bildzusammenbau, Download und Zwischenablage über JavaScript-Interop (`wwwroot/pic.js`, Canvas-API)
- Python-Skript [.github/scripts/generate_yaml.py](.github/scripts/generate_yaml.py) erzeugt `images.yaml` aus den Ordnern unter `wwwroot/Enten`

### Projektstruktur

```
MeinBlazorProjekt/
├── Pages/
│   ├── Home.razor        Hauptseite: Canvas, Steuerung, Randomize, Download
│   ├── PartSwithc.razor  Steuerzeile für eine Ebene (Teil, Sichtbarkeit, Reihenfolge)
│   ├── Test.razor        Testseite (/Test)
│   └── Duckpart.cs       Datenmodelle (Ebene, YAML-Struktur)
├── Layout/MainLayout.razor
└── wwwroot/
    ├── Enten/            Bilder, je Ebene ein Ordner (01_bkg … 07_Foreground)
    ├── images.yaml       Liste aller Bilder pro Ebene (generiert)
    ├── names.yaml        Zusatzinfos zu einzelnen Bildern
    ├── pic.js            Canvas-Rendering, Download, Zwischenablage
    └── css/app.css
```

## Lokal starten

Voraussetzung: [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0).

```bash
cd MeinBlazorProjekt
dotnet restore
dotnet run
```

Die Adresse steht in der Konsolenausgabe (Ports in `Properties/launchSettings.json`).

Neue Bilder legt man als PNG in den passenden Ordner unter `wwwroot/Enten/` und erzeugt danach die Bilderliste neu (benötigt Python mit `pyyaml`):

```bash
pip install pyyaml
python .github/scripts/generate_yaml.py
```

## Deployment

Der Workflow [.github/workflows/test.yaml](.github/workflows/test.yaml) („Deploy to GitHub Pages“) läuft bei jedem Push auf `main` sowie manuell (`workflow_dispatch`):

1. `images.yaml` mit dem Python-Skript neu generieren und, falls geändert, committen
2. .NET 9 einrichten, `dotnet restore`, `dotnet build` und `dotnet publish -c Release`
3. den veröffentlichten Ordner `wwwroot` per `peaceiris/actions-gh-pages` auf GitHub Pages ausliefern

## Lizenz

MIT – siehe [LICENSE](LICENSE).
