# awesome-adafruit-sparkle-motion

EspHub projects and firmware examples for Adafruit Sparkle Motion series.

## Supported Boards

- `adafruit/sparkle-motion`
- `adafruit/sparkle-motion-mini`
- `adafruit/sparkle-motion-stick`

## Projects

| Slug | Name | Boards |
| --- | --- | --- |

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
