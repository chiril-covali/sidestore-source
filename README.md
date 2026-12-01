# Chiril SideStore / LiveContainer Source

Sursă personală de aplicații IPA pentru **SideStore** și **LiveContainer**.

## Link-ul sursei (de adăugat în SideStore / LiveContainer)

```text
https://raw.githubusercontent.com/chiril-covali/sidestore-source/main/apps.json
```

### Cum adaugi sursa:
- **În SideStore:** tab-ul **Sources** (sau **Browse** → **Sources**) → apasă **`+`** → lipește linkul de mai sus → **Add Source**.
- **În LiveContainer:** apasă **`+`** în managerul de surse → lipește linkul de mai sus.

## Cum adaugi o aplicație nouă în listă

1. Mergi la **Releases** în acest repository → **Draft a new release**, încarcă fișierul `.ipa` și publică release-ul.
2. Copiază linkul direct al fișierului `.ipa` din release (`https://github.com/chiril-covali/sidestore-source/releases/download/.../app.ipa`).
3. Editează [`apps.json`](apps.json) și adaugă un nou obiect în lista `"apps": [ ... ]`:

```json
{
  "name": "Nume Aplicație",
  "bundleIdentifier": "com.example.app",
  "developerName": "Dezvoltator",
  "subtitle": "Descriere scurtă",
  "localizedDescription": "Descriere detaliată a aplicației.",
  "iconURL": "https://raw.githubusercontent.com/chiril-covali/sidestore-source/main/icons/youtube.png",
  "tintColor": "#21486b",
  "version": "1.0.0",
  "versionDate": "2026-12-01",
  "versionDescription": "Descriere versiune.",
  "downloadURL": "LINK_DIRECT_IPA",
  "size": 12345678,
  "versions": [
    {
      "version": "1.0.0",
      "date": "2026-12-01",
      "localizedDescription": "Descriere versiune.",
      "downloadURL": "LINK_DIRECT_IPA",
      "size": 12345678
    }
  ]
}
```
