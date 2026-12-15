# qr

## Template variables

In **Create**, enable **Use variables** and enter a template. **Generate code** captures your device’s local date and time.

| Variable | Shortcut | Format |
|---|---|---|
| `{year}` | `%Y` | `YYYY` |
| `{month}` | `%m` | `01`–`12` |
| `{day}` | `%d` | `01`–`31` |
| `{hour}` | `%H` | `00`–`23` |
| `{minute}` | `%M` | `00`–`59` |
| `{second}` | `%S` | `00`–`59` |
| `{date}` | `%F` | `YYYY-MM-DD` |
| `{time}` | `%T` | `HH:MM:SS` |
| Literal `%` | `%%` | `%` |

Choose **+ Add variable** to define a custom name and value. Reference the name in braces. **Save template** stores the template and custom values in this browser.

Example: With `batch` set to `MAPLE`, `{batch}-%F` generates `MAPLE-2026-04-18` on April 18, 2026.