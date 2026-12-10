---
'@matrix-widget-toolkit/events': minor
'@matrix-widget-toolkit/api': minor
---

Add `getRoomMemberDisplayNames` to calculate the display names of all room members in a single pass. Calling `getRoomMemberDisplayName` for every member compares every member with every other member, which is slow in large rooms.
