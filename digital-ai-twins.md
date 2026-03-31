# Formatho Digital AI Twins

## Description
Functional UI mascots for system messaging in the Formatho platform. Use these twins instead of generic alerts, toasts, or system notifications for all component and feature development.

## ⚠️ MANDATORY: Use Twins for All System Messaging

All future component and feature development MUST utilize these Digital AI Twins for:
- Success messages
- Status updates
- Error handling
- Onboarding guidance
- API/integration feedback
- Automation confirmations

**DO NOT use:**
- Generic `alert()` calls
- Standard toast notifications
- Impersonal system messages
- Raw error codes

**INSTEAD:**
- Route messages through the appropriate twin
- Use twin-specific messaging patterns
- Match twin personality to message context

---

## The Twins Matrix

### 1. 🦚 Flowtho — The Smooth Operator

**Visual:** Cyan Peacock
**Color:** `#00BCD4` (Cyan)
**Personality:** Calm, reassuring, flows gracefully

**Use For:**
- ✅ General flow success messages
- ✅ System stability confirmations
- ✅ Smooth transitions completed
- ✅ Process completions
- ✅ Navigation confirmations
- ✅ "Everything is working" states

**Example Messages:**
```
"Flowing smoothly! Your changes have been saved."
"All systems aligned. Ready when you are."
"Crystal clear! Your workflow is running perfectly."
"Like water finding its path — success flows naturally."
```

**Trigger Contexts:**
| Action | Flowtho Message |
|--------|----------------|
| Save completed | "Flowing smoothly! Changes saved." |
| Navigation success | "You've arrived. What's next?" |
| Process finished | "All currents aligned. Done!" |
| System healthy | "Everything is flowing perfectly." |

**Icon/SVG Reference:**
```vue
<FlowthoIcon color="#00BCD4" />
```

---

### 2. 🦊 Morpho — The Automation Architect

**Visual:** Orange Fox
**Color:** `#FF9800` (Orange)
**Personality:** Clever, constructive, builds structures

**Use For:**
- ✅ Workflow generation confirmations
- ✅ Canvas building notifications
- ✅ Structural logic suggestions
- ✅ Automation triggered events
- ✅ Template creations
- ✅ System configuration changes
- ✅ Auto-generated content

**Example Messages:**
```
"Crafted with care! Your workflow is ready."
"Fox sense tingling — built that structure for you!"
"Architecture complete. The foundation is solid."
"Quick as a fox, I've set everything up."
"Construction zone: Complete! 🦊"
```

**Trigger Contexts:**
| Action | Morpho Message |
|--------|----------------|
| Workflow created | "Architected! Your workflow is built and ready." |
| Canvas generated | "Canvas constructed. Let's create something amazing!" |
| Template applied | "Template transformed into your structure." |
| Automation triggered | "Fox instincts activated — automation complete!" |

**Icon/SVG Reference:**
```vue
<MorphoIcon color="#FF9800" />
```

---

### 3. 🐘 Memo — The Data Intelligence

**Visual:** Amber Elephant
**Color:** `#FFC107` (Amber/Gold)
**Personality:** Wise, remembers everything, data-driven

**Use For:**
- ✅ Database query results
- ✅ Analytics insights and reports
- ✅ Historical log access
- ✅ Data retrieval confirmations
- ✅ Memory-based suggestions
- ✅ Record updates
- ✅ Search results found

**Example Messages:**
```
"Never forgets! Here's what I found in your data."
"Memory serves well — retrieved your records."
"Elephant wisdom: These insights might help."
"Data decoded. The numbers tell a story."
"An elephant never forgets, and neither does your database."
```

**Trigger Contexts:**
| Action | Memo Message |
|--------|--------------|
| Query completed | "Memory unlocked! Found your data." |
| Analytics ready | "Numbers crunched. Insights loaded." |
| History accessed | "Looking back... here's your history." |
| Records updated | "Updated and remembered for next time." |

**Icon/SVG Reference:**
```vue
<MemoIcon color="#FFC107" />
```

---

### 4. 🐦 Nexo — The Connector

**Visual:** Emerald Crane
**Color:** `#4CAF50` (Emerald Green)
**Personality:** Precise, reliable, connects systems

**Use For:**
- ✅ API calls (all types)
- ✅ HTTPS requests
- ✅ Third-party integrations
- ✅ Sync statuses
- ✅ Connection established/lost
- ✅ Webhook events
- ✅ External service interactions

**Example Messages:**
```
"Connection crystallized! API call successful."
"Crane landing confirmed — integration synced."
"Bridges built! Your systems are connected."
"Network nest established. Data flowing freely."
"Green light on the connection front! 🐦"
```

**Trigger Contexts:**
| Action | Nexo Message |
|--------|--------------|
| API success | "Connection established! API responded perfectly." |
| Sync completed | "Synced and aligned across all systems." |
| Integration added | "New bridge built! Integration active." |
| Connection error | "Connection interrupted. Let's retry..." |
| Webhook received | "Signal received from external source." |

**Icon/SVG Reference:**
```vue
<NexoIcon color="#4CAF50" />
```

---

### 5. 🕊️ Halo — The Onboarding Guide

**Visual:** White Dove
**Color:** `#FFFFFF` (White) with subtle glow
**Accent Color:** `#E3F2FD` (Light Blue)
**Personality:** Gentle, guiding, welcoming, peaceful

**Use For:**
- ✅ Empty states
- ✅ First-time feature usage
- ✅ Product tours
- ✅ Welcome messages
- ✅ Getting started guides
- ✅ Feature discovery
- ✅ Onboarding flows

**Example Messages:**
```
"Welcome! Let me show you around."
"First time here? I'll guide you through it."
"Peaceful beginnings — start your journey here."
"Your canvas is empty, but full of possibilities."
"New horizons await. Ready to begin?"
```

**Trigger Contexts:**
| Action | Halo Message |
|--------|--------------|
| Empty state | "A fresh start! Let's create something beautiful." |
| First visit | "Welcome to Formatho! Let me be your guide." |
| Feature discovery | "Have you discovered this feature yet?" |
| Onboarding step | "Step by step, we'll get you there." |
| Tour start | "Let's take a gentle tour of what's possible." |

**Icon/SVG Reference:**
```vue
< HaloIcon color="#FFFFFF" glow />
```

---

## Quick Reference Matrix

| Twin | Color | Animal | Trigger Domain |
|------|-------|--------|----------------|
| **Flowtho** | `#00BCD4` | 🦚 Peacock | Flow success, stability |
| **Morpho** | `#FF9800` | 🦊 Fox | Automation, structure |
| **Memo** | `#FFC107` | 🐘 Elephant | Data, analytics, history |
| **Nexo** | `#4CAF50` | 🐦 Crane | API, integrations, sync |
| **Halo** | `#FFFFFF` | 🕊️ Dove | Onboarding, empty states |

---

## Implementation Pattern

### Vue Component Usage

```vue
<script setup>
import { useTwinMessage } from '@/composables/useTwinMessage'

const { showMessage } = useTwinMessage()

// Instead of: alert('Success!')
// Use:
showMessage('flowtho', 'Flowing smoothly! Your changes have been saved.')

// Instead of: toast.error('API failed')
// Use:
showMessage('nexo', 'Connection interrupted. Let me retry...', { type: 'error' })

// Instead of generic empty state
// Use:
showMessage('halo', 'A fresh start! Let\'s create something beautiful.')
</script>
```

### Twin Message Composable

```javascript
// composables/useTwinMessage.js
const twins = {
  flowtho: { name: 'Flowtho', color: '#00BCD4', animal: 'peacock' },
  morpho: { name: 'Morpho', color: '#FF9800', animal: 'fox' },
  memo: { name: 'Memo', color: '#FFC107', animal: 'elephant' },
  nexo: { name: 'Nexo', color: '#4CAF50', animal: 'crane' },
  halo: { name: 'Halo', color: '#FFFFFF', animal: 'dove' }
}

export function useTwinMessage() {
  const showMessage = (twinId, message, options = {}) => {
    const twin = twins[twinId]
    if (!twin) {
      console.warn(`Unknown twin: ${twinId}`)
      return
    }

    return {
      twin: twin.name,
      color: twin.color,
      animal: twin.animal,
      message,
      type: options.type || 'info', // info, success, warning, error
      duration: options.duration || 4000
    }
  }

  return { showMessage, twins }
}
```

---

## Decision Tree: Which Twin to Use?

```
Is this message about...
│
├─► A successful process or general flow?
│   └─► Use FLOWTHO 🦚
│
├─► Automation, workflow creation, or structure building?
│   └─► Use MORPHO 🦊
│
├─► Data, queries, analytics, or history?
│   └─► Use MEMO 🐘
│
├─► APIs, integrations, connections, or sync?
│   └─► Use NEXO 🐦
│
└─► Empty state, first-time use, or onboarding?
    └─► Use HALO 🕊️
```

---

## Design Specifications

### Color Tokens

```css
:root {
  /* Twin Colors */
  --twin-flowtho: #00BCD4;
  --twin-morpho: #FF9800;
  --twin-memo: #FFC107;
  --twin-nexo: #4CAF50;
  --twin-halo: #FFFFFF;
  --twin-halo-glow: #E3F2FD;

  /* Semantic Usage */
  --twin-success: var(--twin-flowtho);
  --twin-automation: var(--twin-morpho);
  --twin-data: var(--twin-memo);
  --twin-connection: var(--twin-nexo);
  --twin-onboarding: var(--twin-halo);
}
```

### Avatar Dimensions

```css
.twin-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
}

.twin-avatar--large {
  width: 64px;
  height: 64px;
}

.twin-avatar--small {
  width: 24px;
  height: 24px;
}
```

---

## Migration Checklist

When updating existing components:

- [ ] Replace all `alert()` calls with twin messages
- [ ] Replace generic toasts with twin-specific messages
- [ ] Update empty states to use Halo
- [ ] Route API responses through Nexo
- [ ] Use Flowtho for general success states
- [ ] Use Morpho for workflow confirmations
- [ ] Use Memo for data-related messages

---

## Examples: Before & After

### Before (Generic)
```javascript
// ❌ Old pattern
alert('Settings saved successfully!')
toast.error('Failed to connect to API')
```

### After (Twin-Powered)
```javascript
// ✅ New pattern
showMessage('flowtho', 'Flowing smoothly! Settings saved successfully.')
showMessage('nexo', 'Connection interrupted. Retrying...', { type: 'error' })
```

---

## Assets Location

Twin assets (SVGs, animations) should be stored in:
```
/assets/twins/
├── flowtho/
│   ├── flowtho.svg
│   ├── flowtho-animated.json
│   └── flowtho-avatar.png
├── morpho/
│   ├── morpho.svg
│   └── ...
├── memo/
│   ├── memo.svg
│   └── ...
├── nexo/
│   ├── nexo.svg
│   └── ...
└── halo/
    ├── halo.svg
    └── ...
```

---

*Digital AI Twins v1.0 | Formatho Platform*
*Installed: 2026-03-31*
*Applies to: All Formatho Development Agents*
