# HYBRID Studio — editor guide

## Open Studio

From the Home Assistant sidebar, select **HYBRID Studio** (HS icon). The existing application uses Home Assistant ingress and restricts the panel to administrators.

## Configure a screen

Each Alexa display is registered when it opens the Skill. Studio lists the detected screens. Select one, then set:

| Setting | Current (v0.0.26) |
|---|---|
| Screen name | Editable; max 80 characters |
| Grid columns | 3 or 4 |
| Grid rows | 2 or 3 |
| Favorites | Drag reorder or use arrows; add/remove from discovered HA catalog |
| Theme | `Escuro` or `Claro` |
| Background | `HYBRID` or `Sólido` |
| Opacity | Integer from 70% to 100% |
| Temperature entity | Optional; choose from temperature sensors in the discovered catalog |
| Preview | Live representation of screen configuration and entity states |
| Save | Validated, revision-controlled update in SQLite |

Device names and room names come from Home Assistant and are not renamed by Studio.

## Safety and limitations

- A saved screen configuration is associated with its registered display, not automatically applied to every household screen.
- Concurrent saves with a stale revision are rejected; reload and reconcile changes rather than overwriting them.
- The panel displays user-selected light/switch favorites and sensor state, but it is not an HA entity-configuration editor.
- Do not delete `/data/hybrid_studio.sqlite3` to fix a visual issue; it contains screen configurations/history.
- Existing profiles do not have a `locale` field in v0.0.26.

## Planned for v0.0.27

A **Studio-only** language dropdown, saved **per display**. Preview and final screen shall follow that language. No language picker will appear in the user-facing TV/Echo dashboard. The Studio UI will also be localized, while custom Home Assistant entity names remain as entered.

See [internationalization](i18n.md).
