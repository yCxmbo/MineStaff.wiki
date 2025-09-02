# Configuration

MineStaff uses a single `config.yml` for customization.

### Key Sections
- **messages**: Edit plugin messages (supports MiniMessage & legacy colors).
- **tools.slots**: Define hotbar slots for staff tools.
- **sounds & effects**: Customize sound/particle effects for actions.
- **login**: Set staff login password and attempt limits.
- **alerts**: Format staff alerts (hover, click-to-teleport supported).

### Example
```yaml
tools:
  slots:
    teleport: 0
    freeze: 1
    inspect: 2
    vanish: 8
messages:
  vanish_on: "&aVanish enabled."
  vanish_off: "&cVanish disabled."
