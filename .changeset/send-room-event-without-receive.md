---
'@matrix-widget-toolkit/api': patch
---

Don't wait forever in `sendRoomEvent` if the widget is not allowed to receive the sent event. In that case the returned event is created from the send result.
