
> [!IMPORTANT]
> Some JavaScript is injected to make dark mode and notifications work.

> **Deprecated since `v4.0.0`. Prefer More vanilla experience.**
---
> [!IMPORTANT]
> When `Memory Kill Switch` is activated and the threshold is chosen, the app checks for its own memory usage every `30` seconds.
---
> [!IMPORTANT]
> If `MaximizeByDefault` key is set to "`true`" in the config, it overrides `RememberPreviousWindowSize` key.
---
> [!CAUTION] 
> For `Prefer Dark Mode` toggle to work, you need to enable _dark theme_ in WhatsApp first.
>  - Go to `Whatsapp Settings` -> `Chats` -> `Theme` and choose `Dark`.
>  - If enabling the menu option is still breaking the view of the webpage, restart the app completely.
- **Dark Mode injection trickery is deprecated from `v4.0.0`. The toggle is also removed. Dark mode can be enabled inside the webpage, and that setting is persistent enough.**

---
> [!NOTE]
> Notifications will only show when the app is minimized, hidden, or out of view (in a different virtual desktop).
> Notifications will not work when the app is hidden and `use Less memory` is enabled.
---
> [!NOTE]
> No support for multiple accounts/profiles. Not planning for it either.
---
> [!WARNING]
> If you opt for `use Less Memory`, the webpage is temporarily closed. but the app remains in tray. CPU consumption will increase each time the app is opened and the webpage is loaded.
---
> [!TIP]
> If no Size parameter is set in the config, the app defaults to `1200x800`.
---