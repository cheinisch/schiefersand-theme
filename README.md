# Schiefersand

A calm, Nordic theme for Home Assistant in slate, sand and sage, with **light** and **dark** mode.

**[Live demo](https://dev.christian-heinisch.de/ha/schiefersand)** – the dashboard in the Schiefersand design, clickable in the browser.

![Schiefersand light](images/light.png)
![Schiefersand dark](images/dark.png)

The cards in the images are the [Schiefersand Cards](https://github.com/cheinisch/schiefersand-cards),
the symbols are the [Schiefersand Icons](https://github.com/cheinisch/schiefersand-icons).

*Schiefer* is German for slate.

## Requirement

Themes have to be included in `configuration.yaml`:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

## Installation via HACS

1. HACS → ⋮ → **Custom repositories**.
2. Enter `https://github.com/cheinisch/schiefersand-theme`, type **Theme**.
3. Download **Schiefersand**.
4. Restart Home Assistant or run the action `frontend.reload_themes`.

## Manual

Copy `themes/schiefersand.yaml` to `config/themes/` and reload the themes.

## Light and dark

In your user profile choose *Schiefersand* under **Theme**, then **Light**, **Dark** or **Auto**.

The *Inter* font is used if it is available on the device. Otherwise the system font applies.

## License

AGPL-3.0, see `LICENSE`.
