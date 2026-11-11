# Study assistant

**Assistant** in the menu bar opens a chat window. Drag the title bar to move it, drag the corner to resize it, and press **Hide** to close it. The window is available on Study, Build, Equity, Compare, and Library.

The title reads **Study assistant**. The pill reads **OpenAI ready** when a key is saved, and **Not connected** when it is empty. The text beside the pill names the Build board, pot, and stack, and the Study decision when one is open.

[[Build a solution]] includes a short example. This page is the full behavior. The code map is [[Assistant implementation]].

## Connect a key

Paste an OpenAI API key into the box and press **Save**. **Clear key** removes it. The chat box stays disabled until a key is saved.

The Windows app writes the key to `assistant_secrets.json` in the app config directory. On Unix that file is mode 0600. A browser session stores the key in `localStorage` under `holdem-study-openai-key`. The installer contains no key.

## Send a message

Ctrl+Enter sends. On a Mac, Command+Enter sends. The send button does the same. A message longer than 2,000 characters is rejected.

The transcript lasts for the session. Position and size are kept on this machine under `holdem-study-help-chat-v1`.

## Ask about the app or the open decision

Questions about the screens, the labels, and general poker ideas (pot odds, blockers, range advantage) get an answer in the chat.

A question about the decision open in Study can use that decision:

| You ask about | The answer can use |
| --- | --- |
| The action mix | Frequencies for OOP or IP at that decision |
| Bluff candidates | Betting hands, with bet frequency, EV, and equity when those numbers are loaded |
| The selected hand | Mix, mixed EV, EV of each action, and equity for the matrix hand you selected |

Bluff candidates use equity at the current node. The default filter keeps hands under 30% equity, with bet frequency at least 1% and reach at least 0.005. You get 15 hands unless the request sets another length. The cap is 25. The default order is bet frequency, highest first.

After-call equity is on **Value / Bluffs**. Runout ranks are on **Compare runouts**.

The answer should name the seat and the line before the numbers. A missing EV or equity is reported as missing. A shown 0 is the value that came back from the solve.

Those reads wait up to 12 seconds for the analysis Study already runs. They leave the selected decision where you left it. If you change the decision while the request is in flight, ask again.

A question that starts with "How do I" stays a question. "How do I set the stack to 150?" explains the control. "Can you set the stack to 150?" writes Build.

## Fill in Build

An explicit request writes the Build draft. The window then switches to Build, and the chat lists each field that changed, with the value before and the value after.

Examples:

- `Set up CO vs BB SRP with 100NL ranges`
- `Set up CO vs BB SRP`
- `Change the flop to As 7d 2c`
- `Use 33% and 75% flop bets for IP`
- `Duplicate this setup at 150bb`
- `CO vs BB SRP, 100bb, flop Ks 8h 4s, CO opens 2.5bb`

A new study needs a pot type: SRP, 3BP, or 4BP. Leave it out and the assistant asks which one.

`100NL` selects catalogue ranges for that rake environment. Stack depth is a separate number. A new study with no stack uses 100bb. A new study with no rake environment uses cEV for the catalogue lookup. Solve rake rate and solve rake cap stay as they are until you ask to change them.

For a 100bb CO vs BB single-raised pot with a 2.5bb open, the draft pot is 5.5bb and the stack behind is 97.5bb. That pot is the small blind (0.5bb) plus the 2.5bb open plus the BB call. Check the pot, the stack, and the range source on Build before you solve.

Ranges are chosen in this order:

1. Seat-and-action charts composed into an OOP range and an IP range, when the pot type and both positions are known and those charts exist.
2. A catalogue entry you name, when the id matches.
3. A linear blend of two catalogue packs that sit on either side of the target stack. The packs need the same seats, pot type, and rake label. A target outside those two stacks is rejected.
4. Range text proposed by the model. Build's range parser checks it. The chat marks the source as model-generated. Read the weights before you solve.

A write that goes through lands immediately. If the write is blocked, **Apply to Build** appears. A conflict also shows **Apply anyway**. **Dismiss** drops the pending write.

Edit Build while a request is still running and the write is refused. The chat says the setup changed and to send the request again.

## Undo

**Undo** restores each field from the last assistant write when that field still holds the value the assistant wrote. A field you edited afterward stays at your value, and the chat names it.

Solve, Pause, Stop, and Continue stay on the Solve menu. The assistant leaves them there.

## What reaches OpenAI

The solve runs on your machine. The chat request goes to OpenAI. The default model is `gpt-4.1-mini`.

The request carries your message, a Build summary (board, pot, stack, solve rake, a short range preview), catalogue ids and labels, and the current Study decision. A question about that decision also sends the frequencies, EV, and equity loaded for the answer.

When a catalogue id is enough, the full range text stays on your machine. A model-generated range is the case where the model proposes the text and the app checks it before Build takes it.
