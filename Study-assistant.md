# Study assistant

**Assistant** is in the center of the menu bar, to the left of **Study**. Click it. The window can be dragged by the title bar, resized from the corner, and closed with **Hide**. It stays available on every tab.

The title is **Study assistant**. The pill reads **OpenAI ready** or **Not connected**. The line beside the pill shows the Build board, pot, stack, and the open Study decision.

## Key

1. Paste an OpenAI API key into the password box.
2. Click **Save**.
3. The pill changes to **OpenAI ready**.
4. **Clear key** removes it.

The compose box stays disabled until a key is saved.

The Windows app stores the key in `assistant_secrets.json` under the app config directory. A browser session stores it in `localStorage` under `holdem-study-openai-key`. The installer file contains no key.

## Send

Type in the box. Ctrl+Enter sends. On a Mac, Command+Enter sends. The send button does the same. A message longer than 2,000 characters is rejected.

The transcript lasts until you quit. The window position and size are kept.

## Write Build

A setup sentence writes the Build draft, switches to the **Build** tab, and lists each field that changed with the old value and the new value.

Examples that the app accepts:

- `Set up CO vs BB SRP with 100NL ranges`
- `Set up CO vs BB SRP`
- `Change the flop to As 7d 2c`
- `Use 33% and 75% flop bets for IP`
- `Duplicate this setup at 150bb`
- `Can you set the stack to 150?`
- `CO vs BB SRP, 100bb, flop Ks 8h 4s, CO opens 2.5bb`

A new study needs a pot type: `SRP`, `3BP`, or `4BP`. If the sentence omits it, the chat asks which one.

| Omitted on a new study | Filled value |
| --- | --- |
| Stack | 100bb |
| Stakes label | cEV |

`100NL` sets the catalogue stakes label. Solve rake changes when the sentence sets the rake rate and the rake cap.

`100bb` CO vs BB, single-raised pot, 2.5bb open, BB calls: pot `5.5`, stack `97.5`. The pot is the 0.5bb small blind, the 2.5bb open, and the 2.5bb call.

Range source, in order:

1. Seat-and-action charts for the two positions and the pot type, when those charts exist.
2. A catalogue id named in the sentence, on an exact match.
3. A blend of two saved packs that bracket the stack. The packs need the same seats, pot type, and rake label. A stack outside the two packs is rejected.
4. Range text from the model. The Build parser checks it. The chat marks the source `model_generated`.

Check **Board**, **Pot**, **Stack**, and the range text on Build before **Solve**.

A write that passes updates Build immediately. A blocked write shows **Apply to Build**. A conflict also shows **Apply anyway**. **Dismiss** drops it.

If you edit Build while the request is still running, the write is rejected. The message is `Setup changed while the assistant ran — regenerate the proposal`.

**Undo** in the assistant window restores fields from the last write that still hold the written value. A field you changed afterward stays at your value. The message lists those fields.

**Solve** stays on the status bar and the **Solve** menu.

## Read the open decision

With a solution open on **Study**, ask about the node on screen. The reply can include:

| Request | Data returned |
| --- | --- |
| Action mix | OOP or IP frequencies at this node |
| Bluff candidates | Combo, bet frequency, EV, equity |
| The selected hand | Strategy, mixed EV, per-action EV, equity |

EV and equity are whatever Study has loaded. The wait is 12 seconds. The selected node stays where you left it. Changing the node during the request drops that read.

Bluff-candidate defaults: node equity under 30%, bet frequency at least 1%, reach at least 0.005, 15 rows, cap 25, sorted by bet frequency.

**After call** equity is the **Value / Bluffs** tab. Runout rows are **Compare runouts**.

| Input | Result |
| --- | --- |
| `How do I set the stack to 150?` | Chat text. Build unchanged. |
| `Can you set the stack to 150?` | **Stack** on Build becomes 150. |

## What is sent

The solve runs on this machine. The chat request goes to OpenAI. The default model is `gpt-4.1-mini`.

The request includes the message, the Build summary, catalogue ids and labels, and the open Study decision. A question about that decision also includes the loaded frequencies, EV, and equity.

Code map: [[Assistant implementation]].
