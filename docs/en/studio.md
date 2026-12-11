# HYBRID Studio — editor guide

## Open Studio

From the Home Assistant sidebar, select **HYBRID Studio** (HS icon). The existing application uses Home Assistant ingress and restricts the panel to administrators.

## Configure a screen

Each Alexa display is registered when it opens the Skill. Studio lists the detected screens. Select one, then set:

| Setting | Current (v0.0.27 pilot) |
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
| Screen language | English (US) or Portuguese (Brazil); selected and saved in Studio for each display |

Device names and room names come from Home Assistant and are not renamed by Studio.

## Safety and limitations

- A saved screen configuration is associated with its registered display, not automatically applied to every household screen.
- Concurrent saves with a stale revision are rejected; reload and reconcile changes rather than overwriting them.
- The panel displays user-selected light/switch favorites and sensor state, but it is not an HA entity-configuration editor.
- Do not delete `/data/hybrid_studio.sqlite3` to fix a visual issue; it contains screen configurations/history.
- Profiles created before v0.0.27 may lack `locale`; legacy values are handled without deleting their saved configuration.

## Language in v0.0.27

The single **Screen language** dropdown is in Studio, saved **per display**. Choose a screen first, select **English (US)** or **Português (Brasil)**, check the preview, then click **Save**. The final Alexa dashboard should use that profile's locale on the next launch or supported refresh. The owner confirmed English on Fire TV 4K after the final saving fix. There is **no end-user language picker** on TV/Echo Show, and HA device names are not translated.

**Past issue resolved:** a previous patch returned **Save failed: 400** because translated option labels changed persisted theme enum values. The final patch keeps stored options stable and translates display labels only. Owner confirmed **Configuration saved. Revision 40**. See [v0.0.27 report](../releases/v0.0.27.md).

See [internationalization](i18n.md).
