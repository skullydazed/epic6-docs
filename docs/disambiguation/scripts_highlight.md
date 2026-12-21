# highlight

## Status in EPIC6

The `highlight` script was removed in revision 3120. Its commands are not available in a current EPIC6 installation; this page records the former script for users updating old configuration.

## Former interface

```text
/load highlight
/highlight
/highlight <pattern>
/nohighlight <pattern>
```

## Description

The script supplied local display highlighting using replacement event handlers. It was written to reproduce the former highlighted-ignore display style, but did not require or restore EPIC6's removed ignore subsystem. It highlighted selected nicknames, userhosts, or destinations; it did not search arbitrary message bodies for keywords.

`highlight` without arguments displayed `Highlight List:` and the stored patterns. With an argument it appended the first word to `highlights.list`; extra words were ignored and duplicates were not removed. Loading the script initialized the list to empty, so reloading lost existing patterns. The list was in memory, not automatically saved.

Patterns use case-insensitive EPIC wildcard matching, covering the whole field. For example, `Alice*` matches nicknames beginning with Alice and `*@example.test` matches userhost strings ending in that host. Nickname and `user@host` are tested separately, not as a combined `nick!user@host` mask. Channels and other destinations are tested only where the event handler supplies one.

For each pattern in list order, the helper checked nickname, then userhost, then destination. It returned after the first match, so it chose one field to highlight rather than independently marking every matching field. The marker was the ordinary script variable `highlights.hl`, initialized to the bold control character. It was placed both before and after the selected field; existing formatting could affect the result.

## Removing patterns

`nohighlight` was intended to remove an exact stored pattern, not every pattern matching a wildcard. However, the alias called `remw` with the literal text `highlights.list` instead of the list's value. It therefore normally replaced the list with the single literal word `highlights.list` rather than removing the requested pattern.

Historically, the list could be cleared without reloading the script by removing its ordinary assignment:

```text
/assign -highlights.list
```

Re-add the desired patterns afterward. This clears the list but leaves the replacement display hooks installed.

## Display facility and current limitations

The script installs suppressing serial-zero hooks for topic changes, public messages, group messages, private messages, signoffs, joins, invites, nickname changes, modes, kicks, and notices. They replace normal display even when no highlight pattern matches. It is not an additional styling pass that automatically preserves all of EPIC's default formatting.

| Event paths | Current behavior |
| --- | --- |
| `public`, `public_other`, `msg_group`, `msg`, `notice`, `public_notice`, `signoff` | Nickname matches normally highlight the printed nickname. A userhost match usually highlights that nickname too. Channel/destination highlighting is visible only when that field is actually printed. |
| `join`, `invite` | The printed nickname, userhost, or channel can be highlighted according to the selected match type. |
| `topic`, `public_msg` | The handlers receive `channel` but print an unrelated variable named `chan`. The channel in their output can consequently be empty or incorrect, including when channel highlighting was selected. |
| `nickname` (registered as `nick`) | Old and new nicknames can be highlighted. A matched userhost is modified but never printed. |
| `mode` | Nickname or target can be highlighted; a matched userhost is modified but never printed. |
| `kick` | Tests the victim and kicker nicknames and the channel; it supplies `*` in place of a userhost, so it does not perform a real host comparison. |

The source attempts `on wallops`, but the current event is [wallop](../on/wallop.md); `wallops` is not a recognized event name and that registration produces a diagnostic. No working wallop highlighting should be inferred from this file. Incoming actions have no handler in this script.

The private-message replacement calls an undefined `tia()` helper. This file does not provide a working timestamp implementation, and its formatting does not reliably reproduce the built-in away-message timestamp behavior.

Other scripts can replace or compete with these handlers under ordinary [on](../command/on.md) rules. An earlier suppressing event can prevent a later specialized event from running, and a different handler that supplies its own output does not automatically use this script's highlighting. Incoming fields and event availability still depend on server messages and the client's cached state. No IRC request is sent just by adding or listing patterns.

## Example

```text
/load highlight
/highlight Alice*
/highlight *@example.test
/highlight
```

On an older EPIC release, this installed the replacement displays, added a nickname pattern and a separate userhost pattern, and listed them. Current EPIC6 no longer includes the script.

## History

This script first appeared in EPIC5-0.0.8 and was removed in EPIC6 revision 3120.

## Source references

- Historical `script/highlight` before revision 3120: list commands, marker, match priority, event-specific fields, and bugs.
- `source/hook.c`: supported event names, prefix lookup, suppression, and hook dispatch.
- `source/functions.c` and `source/reg.c`: `remw`, event userhost lookup, and wildcard matching.
- `source/parse.c`: incoming event fields and ordinary message classification.
