# Schiefersand

Ein ruhiges, nordisches Theme für Home Assistant in Schiefer, Sand und Salbei, mit **Light** und **Dark**.

![Schiefersand Light](images/light.png)
![Schiefersand Dark](images/dark.png)

Die Karten in den Bildern sind die [Schiefersand Cards](https://github.com/cheinisch/schiefersand-cards),
die Symbole die [Schiefersand Icons](https://github.com/cheinisch/schiefersand-icons).

## Voraussetzung

Themes müssen in der `configuration.yaml` eingebunden sein:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

## Installation über HACS

1. HACS → ⋮ → **Benutzerdefinierte Repositories**.
2. `https://github.com/cheinisch/schiefersand-theme` eintragen, Typ **Theme**.
3. **Schiefersand** herunterladen.
4. Home Assistant neu starten oder die Aktion `frontend.reload_themes` ausführen.

## Von Hand

`themes/schiefersand.yaml` nach `config/themes/` kopieren und die Themes neu laden.

## Light und Dark

Im Benutzerprofil unter **Theme** *Schiefersand* wählen, darunter **Hell**, **Dunkel** oder **Automatisch**.

Die Schrift *Inter* wird genutzt, wenn sie auf dem Gerät vorhanden ist. Sonst greift die Systemschrift.

## Lizenz

AGPL-3.0, siehe `LICENSE`.
