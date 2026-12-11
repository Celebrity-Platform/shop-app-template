# Shop app (individueel)

Dit is **jouw eigen** repository voor de shop app. Enkel jij werkt hierin. Ze staat nu enkel op GitHub. Om eraan te werken, maak je er eerst een kopie van op je computer: dat heet **clonen**.

## 1. Kopieer de url van deze repository

1. Klik bovenaan deze pagina op de groene knop **Code**.
2. Kies het tabblad **HTTPS**.
3. Kopieer de url. Die eindigt op `.git`.

## 2. Kies een plek op je computer

Gebruik een vaste map `projecten` **rechtstreeks in je persoonlijke map** (de map met je gebruikersnaam):

- **Mac:** `/Users/jouwnaam/projecten`. In Finder: **Ga > Thuismap** (`Cmd+Shift+H`).
- **Windows:** `C:\Users\jouwnaam\projecten`. Typ in de adresbalk van Verkenner `%USERPROFILE%` en druk op Enter.

⚠️ Kies **geen** map die gesynchroniseerd wordt met OneDrive, iCloud, Dropbox of Google Drive. Die diensten en git zitten elkaar in de weg. **Documenten** en **Bureaublad** worden vaak automatisch gesynchroniseerd, dus gebruik die niet.

## 3. Clone de repository

Kies **één** van de twee manieren.

### Manier A: via VS Code

1. Open VS Code.
2. Open het Command Palette: `Ctrl+Shift+P` (Mac: `Cmd+Shift+P`).
3. Typ **Git: Clone** en druk op Enter.
4. Plak de url en druk op Enter.
5. Kies de map uit stap 2.
6. VS Code vraagt of je de repository wil openen. Kies **Open**.

### Manier B: via de terminal

Open een terminal: op een Mac **Terminal**, op Windows **Git Bash**.

Typ deze commando's, één per keer, en druk na elk commando op Enter. Gebruik **jouw** url uit stap 1.

```bash
cd projecten
git clone https://github.com/naam-van-organisatie/naam-van-repository.git
cd naam-van-repository
code .
```

- `cd projecten` gaat naar je map uit stap 2. Een terminal start in je persoonlijke map, dus daar staat ze meteen in. Bestaat de map nog niet, maak ze dan eerst met `mkdir projecten`.
- `git clone` downloadt de repository naar een nieuwe map met dezelfde naam.
- `code .` opent die map in VS Code. Werkt dat niet, open de map dan via **File > Open Folder** in VS Code.

## 4. Controleer

Open in VS Code een terminal (**Terminal > New Terminal**) en typ:

```bash
git status
```

Zie je `On branch main` en `nothing to commit, working tree clean`? Dan is alles in orde en kan je beginnen. 🎉

## 5. Zo werk je verder

- **Commit vaak**, telkens je een klein stukje af hebt, met een duidelijke boodschap.
- **Push voor je stopt.** Je werk op GitHub is je back-up als je laptop het laat afweten.
- Werk je aan een groter onderdeel (bv. `winkelmandje`)? Maak er een **branch** voor. Zo staat er op `main` altijd een versie die werkt.

## Hulp nodig?

- **Git vraagt om een wachtwoord?** Meld je in VS Code aan bij GitHub: klik linksonder op het **Accounts**-icoon (het poppetje) en kies **Sign in with GitHub**.
- **`git: command not found`?** Git is nog niet geïnstalleerd. Installeer het via [git-scm.com/downloads](https://git-scm.com/downloads).
- Lukt het niet? Vraag het aan je docent.
