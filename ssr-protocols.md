# Formatho SSR Development Protocols

Mandatory architectural constraints for Vue/Nuxt SSR applications deployed to DigitalOcean.

## ⚠️ CRITICAL: These Rules Are Non-Negotiable

These protocols **supersede all previous logic** regarding browser APIs and component imports.

---

## 1. SSR Browser API Safety

**RULE:** NEVER access `window`, `document`, or `localStorage` at the root level of `<script setup>`.

### ❌ WRONG - Will Crash SSR

```vue
<script setup>
const theme = localStorage.getItem('theme')
const width = window.innerWidth
</script>
```

### ✅ CORRECT - Safe for SSR

```vue
<script setup>
import { onMounted, ref } from 'vue'

const theme = ref(null)
const width = ref(0)

onMounted(() => {
  theme.value = localStorage.getItem('theme')
  width.value = window.innerWidth
})
</script>
```

---

## 2. The `onMounted` Rule

All browser API interactions MUST be wrapped in `onMounted()`.

**Browser APIs requiring `onMounted`:**
- `window`, `document`, `localStorage`, `sessionStorage`
- `navigator`, `location`
- `IntersectionObserver`, `ResizeObserver`

---

## 3. Strict Import Pathing

Always use exact alias or relative paths:

```vue
<script setup>
// ✅ Correct
import MyComponent from '@/components/MyComponent.vue'
import BaseButton from '@/components/base/BaseButton.vue'

// ❌ Wrong - assuming auto-imports
import MyComponent from 'MyComponent'
</script>
```

---

## Quick Checklist

- [ ] No `window` at root level
- [ ] No `document` at root level
- [ ] No `localStorage` at root level
- [ ] All browser APIs in `onMounted()`
- [ ] Exact import paths (`@/...` or `./...`)

---

*Protocol Version: 1.0 | 2026-03-31*
