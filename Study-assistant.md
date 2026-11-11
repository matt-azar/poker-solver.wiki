# Study assistant

Menu bar **Assistant**. The window moves, resizes, and hides. It is available on Study, Build, Equity, Compare, and Library.

| UI | State |
| --- | --- |
| Title | **Study assistant** |
| Pill | **OpenAI ready** or **Not connected** |
| Context line | Build board, pot, stack, and the open Study decision |

Example: [[Build a solution]]. Code: [[Assistant implementation]].

## Key

Paste an OpenAI API key. **Save**. **Clear key** removes it. The compose box is disabled with no key.

| Runtime | Store |
| --- | --- |
| Windows app | `assistant_secrets.json` in the app config directory. Unix mode 0600. |
| Browser | `localStorage` key `holdem-study-openai-key` |

The installer ships no key.

## Send

Ctrl+Enter sends. Command+Enter on a Mac. The send button sends. Limit 2,000 characters.

The transcript lasts for the session. Position and size are stored in `holdem-study-help-chat-v1`.

## Open decision

Help requests return chat text. Build is unchanged.

Reads on the open Study node:

| Read | Fields |
| --- | --- |
| Action mix | OOP or IP action frequencies |
| Bluff candidates | Combo, bet frequency, EV, equity |
| Selected hand | Strategy, mixed EV, per-action EV, equity |

EV and equity are the values loaded for that node. Wait limit 12 seconds. The selected node is unchanged. A node change during the request drops the read.

Bluff-candidate defaults:

| Filter | Value |
| --- | --- |
| Equity | Node equity under 0.30 |
| Bet frequency | At least 0.01 |
| Reach | At least 0.005 |
| Rows | 15. Cap 25. |
| Sort | Bet frequency, descending |

**Value / Bluffs** shows After-call equity. **Compare runouts** shows runout rows.

| Input | Result |
| --- | --- |
| `How do I set the stack to 150?` | Chat text. Build unchanged. |
| `Can you set the stack to 150?` | Build stack 150. |

## Build writes

A setup request writes the Build draft, switches to Build, and lists each changed field with the value before and after.

| Input |
| --- |
| `Set up CO vs BB SRP with 100NL ranges` |
| `Set up CO vs BB SRP` |
| `Change the flop to As 7d 2c` |
| `Use 33% and 75% flop bets for IP` |
| `Duplicate this setup at 150bb` |
| `CO vs BB SRP, 100bb, flop Ks 8h 4s, CO opens 2.5bb` |

A new study requires pot type `SRP`, `3BP`, or `4BP`. A missing pot type returns a question for one of those three.

| Omitted on create | Value |
| --- | --- |
| Stack | 100bb |
| Stakes label | cEV |
| `100NL` | Catalogue stakes label |

`rakeRate` and `rakeCap` change when the request sets them.

100bb CO vs BB SRP, 2.5bb open, BB calls: pot 5.5bb, stack 97.5bb. The pot is 0.5bb + 2.5bb + 2.5bb.

Range source, in order:

1. Seat-and-action charts composed into OOP and IP, when pot type, both positions, and the charts exist.
2. Named catalogue id on an exact match.
3. Linear blend of two catalogue packs around the target stack. Same seats, pot type, and rake label. A target outside the two stacks is rejected.
4. Model range text. The Build range parser checks it. Provenance `model_generated`.

A passing write updates Build immediately. A blocked write shows **Apply to Build**. A conflict also shows **Apply anyway**. **Dismiss** drops the pending write.

A Build edit during the request rejects the write. Message: `Setup changed while the assistant ran — regenerate the proposal`.

## Undo

**Undo** restores fields from the last assistant write that still equal the written value. Fields changed later stay at the later value. The message lists those fields.

Solve, Pause, Stop, and Continue are on the Solve menu.

## OpenAI payload

The solve runs locally. The chat request goes to OpenAI. Default model `gpt-4.1-mini`.

Sent: the message, Build summary (board, pot, stack, solve rake, range preview), catalogue ids and labels, and the open Study decision. A node read also sends the loaded frequencies, EV, and equity.

Catalogue loads send the profile id. Model-generated ranges send the range text. The app parses that text before Build accepts it.
