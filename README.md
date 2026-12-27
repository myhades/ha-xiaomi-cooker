# Home Assistant Xiaomi Cooker

[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)
[![Marketplace Custom](https://img.shields.io/badge/Marketplace-Custom-yellow.svg)](https://www.home-assistant.io/integrations/marketplace/)
[![Maintainer](https://img.shields.io/badge/maintainer-%40myhades-green)](https://github.com/myhades)
[![Release](https://img.shields.io/github/v/release/myhades/ha-xiaomi-cooker)](https://github.com/myhades/ha-xiaomi-cooker/releases)

A Home Assistant integration for controlling Xiaomi rice cookers locally.

## Supported Devices

| Name | Model |
|------|-------|
| Mi Smart Small Rice Cooker 2 | xiaomi.cooker.cmc301 |
| Mi Rice Cooker | chunmi.cooker.normal3 |

## Installation

Home Assistant Core must be `2026.8.0` or newer.

### Method 1: Through Marketplace

This repository is not in the default list yet. To add it, navigate to "Settings" > "Marketplace" > "Add from link" and enter `https://github.com/myhades/ha-xiaomi-cooker` or use the My button below.

Then, navigate to "Settings" > "Marketplace" > "Xiaomi Cooker" and install the integration.

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=myhades&repository=ha-xiaomi-cooker&category=integration)

### Method 2: Manually

Download the repo and copy the folder `/custom_components/xiaomi_miio_cooker` into your Home Assistant's `/config/custom_components` directory. Then, reboot Home Assistant.

## Configuration

To add the integration, navigate to "Settings" > "Devices & services" > "Add integration" > "Xiaomi Cooker" or use the My button below. Then, follow the config flow.

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=xiaomi_miio_cooker)

Enter the cooker's IP address and token. The model is detected automatically.

To change the IP address or token later, select "Reconfigure" from the integration menu. Leave the token blank to keep its current value.

## Cooking

Select a "Cooking menu" and adjust the duration, taste and automatic keep-warm settings for the next cook. Available options depend on the recipe.

Press "Start cooking" to start or schedule the recipe. Selecting a menu or changing its settings does not start cooking. If you're unsure whether a command succeeded, check the cooker state before retrying.

Press "Stop cooking" to stop cooking, cancel a scheduled recipe or end keep-warm mode.

| Feature | CMC301 | normal3 |
|---|---|---|
| Built-in recipes | 13 | 11 |
| Taste adjustment | Fine rice only | Fine rice only |
| Automatic keep-warm | Supported recipes | Supported recipes |
| Scheduled completion | Supported recipes | Supported recipes |
| Save recipe to panel | Supported | Custom-slot recipes only |
| Cooking stages | Fine and quick rice | Fine and quick rice |

### Scheduled Completion

"Scheduled duration" sets how many minutes from now the meal should be ready. For example, enter 480 to finish in 8 hours. Set it to 0 to start immediately.

The selected recipe determines whether scheduling is available and the minimum duration.

On normal3, Home Assistant and the cooker must use the same time zone. The scheduled duration must exceed the cooking time and cannot exceed 1439 minutes. Scheduling across daylight saving time changes is not supported.

> Scheduled cooking on normal3 has not yet been verified on physical hardware.

### Custom Recipe

While the cooker is idle, use "Custom recipe" to save a recipe with its default settings to the cooker's control panel. This does not start cooking.

"Other" indicates a saved recipe outside the built-in list.

### Cooking Status

Sensors show the current status, menu, duration, temperature and remaining time. Available sensors vary by model.

"Remaining time" counts down during cooking and shows elapsed time during keep-warm mode. Its `time_direction` attribute indicates `remaining` or `elapsed`.

"Status" distinguishes automatic keep-warm (`automatic_keep_warm`) from manual keep-warm (`keep_warm`).

On CMC301, "Water boiled" is a reminder to add noodles. It does not indicate continuous boiling.

### Cooking Finished

The "Cooking finished" event entity emits a `finished` event when cooking completes or the cooker enters automatic keep-warm mode. Automations can use the `recipe` and `keep_warm_type` attributes.

Stopping cooking manually or starting manual keep-warm does not trigger this event. Events may be missed while the cooker is disconnected.

## Device Settings

| Setting | CMC301 | normal3 |
|---|:---:|:---:|
| Panel auto off | ✓ | ✓ |
| Panel recipe lights | ✓ | — |
| Completion notification | ✓ | ✓ |
| Lid open alarm | — | ✓ |
| Lid-open keep-warm timeout | — | ✓ |

"Completion notification" controls cooking completion notifications in the Xiaomi Home app independently of the buzzer.

On normal3, device settings can only be changed while the cooker is idle.

## Actions

### Start a Recipe

Use `xiaomi_miio_cooker.start_recipe` to start a recipe with the specified parameters.

For example, schedule a 120-minute congee recipe on CMC301 to finish in 480 minutes:

```yaml
action: xiaomi_miio_cooker.start_recipe
data:
  device_id: YOUR_CMC301_DEVICE_ID
  recipe: zhuzhou
  duration: 120
  auto_keep_warm: true
  finish_in: 480
```

Omitted parameters use the recipe defaults.

- `device_id` is required if multiple cookers are configured.
- `finish_in` is available for recipes that support scheduling.
- `taste` is available for `jingzhu` only. Use `soft`, `middle` or `hard`.

### Start a Custom Profile

Use `xiaomi_miio_cooker.start` with a `profile` and an optional `device_id`.

normal3 uses its own profile format. CMC301 only accepts built-in heating programs with supported parameter changes.

## Feedback

To report an issue, please include your cooker model, diagnostics and debug logs of this integration.

Select "Download diagnostics" from the integration menu. The report excludes tokens, network addresses and device identifiers.

You can enable debug logging in the UI (if possible) or add the following to your Home Assistant configuration:

```yaml
logger:
  default: warning
  logs:
    custom_components.xiaomi_miio_cooker: debug
```

## Thanks

Thanks to [Syssi](https://github.com/syssi/xiaomi_cooker) for the original integration and [Rytilahti and the python-miio contributors](https://github.com/rytilahti/python-miio) for the device communication library. This project retains the original Apache 2.0 license.

## Disclaimer

This is an unofficial community integration and is not affiliated with, endorsed by, or supported by Xiaomi or Chunmi. Xiaomi and Chunmi are trademarks of their respective owners.
