---
'@matrix-widget-toolkit/react': patch
---

Don't request capabilities again in `CapabilitiesGuard` when the parent rerenders with an equal list of capabilities. This keeps the state of the children.
