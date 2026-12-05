# awesome-adafruit-sparkle-motion

EspHub projects and firmware examples for Adafruit Sparkle Motion series.

## On EspHub

[EspHub](https://esphub.ai) gives coding agents such as Claude Code, Codex, and Cursor MCP tools to build, wirelessly OTA-flash, roll back, and remotely access ESP32 boards.

- **Board pages:** [Adafruit Sparkle Motion](https://esphub.ai/boards/adafruit/sparkle-motion) · [Adafruit Sparkle Motion Mini](https://esphub.ai/boards/adafruit/sparkle-motion-mini) · [Adafruit Sparkle Motion Stick](https://esphub.ai/boards/adafruit/sparkle-motion-stick)
- **Browse:** [All Adafruit boards](https://esphub.ai/boards/adafruit) · [All ESP32 boards](https://esphub.ai/boards) · [All projects](https://esphub.ai/projects)

## Supported Boards

- `adafruit/sparkle-motion`
- `adafruit/sparkle-motion-mini`
- `adafruit/sparkle-motion-stick`

## Projects

| Slug | Name | Boards |
| --- | --- | --- |

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
