# ummon ESPHome firmware

The firmware is split into [ESPHome packages](https://esphome.io/components/packages/).
Each device gets its own small file in the Home Assistant ESPHome add-on that pulls the packages from this repository.

## Device file

Example `/config/esphome/ummon-wohnzimmer.yaml`:

```yaml
substitutions:
  name: ummon-wohnzimmer
  friendly_name: Wohnzimmer
  temp_offset: "-1.2"        # optional, SHT41 correction in K
  altitude: 120m             # optional, for the SCD41 CO₂ compensation

packages:
  ummon:
    url: https://github.com/JonaWe/ummon
    ref: main
    refresh: always
    files:
      - firmware/esphome/base.yaml
      - firmware/esphome/sensors.yaml
      - firmware/esphome/io.yaml
      - firmware/esphome/display.yaml
      - firmware/esphome/display-4.2inch.yaml   # or display-2.66inch / display-7.5inch
```

Secrets come from `/config/esphome/secrets.yaml`, see `secrets.yaml.example` for the keys.

## Displays

| Display                    | Package                 | SW4 (RESE) |
|----------------------------|-------------------------|------------|
| Waveshare 2.66" (SSD1680)  | `display-2.66inch.yaml` | 3 Ω        |
| Waveshare 4.2" V2 (SSD1683)| `display-4.2inch.yaml`  | 3 Ω        |
| Waveshare 7.5" V2 (UC8179) | `display-7.5inch.yaml`  | 0.47 Ω     |

## Local development

```sh
cp secrets.yaml.example secrets.yaml   # never commit
esphome run dev-device.yaml
```

The ESPHome dev shell is in `firmware/` (`direnv allow`).
