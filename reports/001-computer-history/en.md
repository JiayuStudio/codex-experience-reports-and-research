[Project home](../../README.md)　/　[中文](zh-CN.md)　/　[Upstream issue #69522](https://github.com/openai/codex/issues/69522)

# 001　Why did the Logic Pro menu disappear?

**Excluding Logic Pro and Finder from Computer History restored menu selection and file renaming.** Both workflows passed a manual retest. Computer History kept running. Neither the apps nor the helper needed a restart. This is a single-Mac observation. The underlying cause remains open.

| Environment | Scope |
| --- | --- |
| Platform | macOS 27.x |
| Desktop app | ChatGPT / Codex 26.1215.41732 |
| Affected workflows | Choosing a note value in ChromaVerb in Logic Pro 13.0.x and renaming a file inline in Finder |
| Starting condition | Computer History was enabled and both apps were eligible for collection. |

## Restore normal editing

1. In the desktop app, open **Settings → Computer history → Permissions**.
2. Under **Exclude these apps**, keep the existing entries and add the affected apps. In this case we added **Logic Pro** and **Finder** together. If you use **Include only these apps**, remove the affected apps from that list and keep the same mode.
3. Try selecting a different note value. Check that the filename stays editable until you confirm it and that the new name persists.

**Trade-off and rollback**　New activity in the excluded apps will be absent from Computer History, so future recall will have less context. Existing history and macOS permissions were left intact. To restore collection, return one app at a time to its previous setting. If the problem recurs, exclude that app again. See [OpenAI’s permission controls](https://learn.chatgpt.com/docs/customization/computer-history).

## Where did focus go?

In the recording, tempo sync was enabled for ChromaVerb’s Predelay. Clicking the current value, `1/64`, briefly opened a list. It disappeared before another value could be selected. macOS reported the following visibility changes for the associated windows.

| Attempt | Time from `visible` to `occluded` | Keyboard focus chain |
| --- | ---: | --- |
| 1 | 129 ms | Logic Pro |
| 2 | 118 ms | Logic Pro |
| 3 | 120 ms | Logic Pro |

These intervals describe the visibility states reported by the system. They cannot tell us when the menu object was destroyed or whether another app covered it. The recording shows Logic Pro only. The Finder symptom and recovery were reported by the person testing the workaround. We have no equivalent timing data for Finder.

## What might explain it?

macOS can continue routing keyboard input to Logic Pro while the visibility of a transient menu changes. Looking only at the frontmost app would miss this distinction. We saw no foreground switch to Codex during the three attempts.

[Computer History](https://learn.chatgpt.com/docs/customization/computer-history) combines interaction events such as clicks with context that macOS makes available through accessibility features. The corresponding menu-item clicks appeared in history during the same interval. This establishes that observation was taking place. It does not show that the helper sent a click or an Escape keystroke.

**Hypothesis**　Collecting context around a click might interfere with a temporary menu or inline editing state. Both exclusions took effect together. We did not reverse them individually to induce a recurrence. The evidence cannot identify a specific system call or establish that the two apps share a single failure mechanism.

## How to check on a test system

This is a proposed controlled test. The two-second pause makes the result easy to observe. The full sequence of individual controls was not performed in this case.

| Test | Action | Pass condition |
| --- | --- | --- |
| Menu | In an empty project, insert ChromaVerb and enable [Predelay sync](https://support.apple.com/guide/logicpro/lgcp11de9ce7/mac). Click the note value once, wait two seconds without moving the pointer and choose a different value. | The menu stays open and the control shows the new selection. |
| Rename | Select a disposable file in Finder, press Return, type a new name, wait two seconds and press Return again. | Editing remains active until confirmation, then Finder displays the new name. |

Start with a baseline on a test system where collection is already permitted. Change one app’s exclusion per round, keeping the other setting fixed. Record successful attempts, the frontmost app and the resulting value or filename. Keep any reversal test away from live recording or editing sessions.

## Related reports

- [#39116](https://github.com/openai/codex/issues/39116) describes interrupted drags and fader movements in Logic Pro.
- The follow-up in [#60176](https://github.com/openai/codex/issues/60176) reports that manual dragging worked after excluding Logic Pro and restarting the desktop app.
- [This case, #69522](https://github.com/openai/codex/issues/69522), adds timings for a single-click menu, a Finder rename symptom and recovery without restarting. The reports may have different causes.
