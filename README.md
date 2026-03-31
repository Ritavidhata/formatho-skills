# Formatho Skills

Global skills and protocols for all Formatho development agents.

## Skills Included

| Skill | Description |
|-------|-------------|
| [Digital AI Twins](./digital-ai-twins.md) | Functional UI mascots for system messaging |
| [SSR Protocols](./ssr-protocols.md) | Browser API safety rules for SSR deployments |

## Installation

Copy the skill files to your OpenClaw skills directory:

```bash
cp *.md ~/.openclaw/skills/formatho-*/
```

## Digital AI Twins

Five functional UI mascots for system messaging:

| Twin | Animal | Color | Use For |
|------|--------|-------|---------|
| **Flowtho** | 🦚 Cyan Peacock | `#00BCD4` | Flow success, stability |
| **Morpho** | 🦊 Orange Fox | `#FF9800` | Automation, workflows |
| **Memo** | 🐘 Amber Elephant | `#FFC107` | Data, analytics |
| **Nexo** | 🐦 Emerald Crane | `#4CAF50` | APIs, integrations |
| **Halo** | 🕊️ White Dove | `#FFFFFF` | Onboarding, empty states |

## Usage

```javascript
import { useTwinMessage } from '@/composables/useTwinMessage'

const { showMessage } = useTwinMessage()

// Instead of generic alerts
showMessage('flowtho', 'Flowing smoothly! Changes saved.')
showMessage('nexo', 'Connection established!', { type: 'success' })
```

## License

MIT

---

*Part of the Formatho Platform*
