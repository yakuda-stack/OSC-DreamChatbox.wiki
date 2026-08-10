# Textbox & Translator

The **Textbox** page is everything that puts *your words* into the
chatbox, rather than a value the app read somewhere. Three cards, in an
order you can drag: **Chat**, **To Text**, **Presets**.

---

## Chat

Type a message, press Send, it goes to VRChat immediately.

While a manual message is shown, the apps pause so nothing overwrites
it. **Pause apps for** (default 10 sec) sets how long. After that the
apps come back on their own.

The Chat card always takes over the chatbox — that is what typing a
message and pressing Send means. It has no routing options; those belong
to the To Text card below.

## Presets

Up to 20 saved messages with a Send button each; **Number of presets**
(default 5) controls how many rows are shown. They behave exactly like a
typed chat message.

---

## To Text

One card, two modes, switched with the toggle in its header:

| Mode | Input |
| --- | --- |
| **Speech to Text** | Your microphone |
| **Text to Text** | A text field — type, get it translated |

Both run through the same pipeline: capture → recognise (speech only) →
translate → send.

### Speech to Text

Speech recognition uses the `SpeechRecognition` library. It is **not**
bundled — the app installs it on demand into
`~/.config/OSC-DreamChatbox/extras/` when you press the install button
on the card. Recognition itself goes through Google's free endpoint.

| Setting | Default | What it does |
| --- | --- | --- |
| Microphone | system default | Which input device to use |
| Strict microphone | on | Refuse to start when the chosen device is gone |
| Spoken language | `de-DE` | What you are speaking |

**Strict microphone** matters more than it sounds. Falling back to the
system default on a machine that just lost an audio device — which is
what leaving VR looks like — frequently lands on the device that hangs.
Refusing to start and saying so is the better failure.

### Block apps

A toggle on the To Text card: while ON, **no app sends anything** over
OSC. It covers the four apps, the plugins and the Custom Box frame, with
an exception list for anything that should keep running anyway.

### Send as

How a spoken or typed-to-text message reaches the chatbox.

| Mode | Behaviour |
| --- | --- |
| **Standard** | The message takes over the chatbox; apps pause |
| **Line** | The message becomes one line in the normal payload |
| **Variables** | The message goes nowhere by itself; a template decides |

`Line` adds a **Position** setting — which app the line sits above.
`Line` and `Variables` add **Keep for**, the number of seconds the text
stays (0 = until cleared or replaced) plus a *Clear now* button.

**Variables** is the interesting one. It parks the text and exposes it
as placeholders, so an All-in-one string or a node graph decides where
it goes, how it is styled, and whether it appears at all:

```
{stt_input}   {stt_output}     spoken:      before / after translation
{ttt_input}   {ttt_output}     typed:       before / after translation
{chat_input}  {chat_output}    Chat card
{text_input}  {text_output}    whichever of them was last
```

So speech can be placed somewhere different from typing, or styled
differently, or shown only while something else is true.

---

## Translator

Translation is built in and applies to both speech and typed text.

### Setup

Set **your language** (what you speak or type) and **target language**
(what should be sent). Leave the target empty to send without
translating.

### Backends

| Backend | Key needed | Notes |
| --- | --- | --- |
| **Lingva Translate** | no | Anonymous proxy in front of Google. Default |
| **Google Translate** | optional | Direct, fastest; a Cloud key raises limits |
| **LibreTranslate** | no | A local instance — fully offline |
| **LibreTranslate Online** | optional | A hosted server, nothing to install |
| **DeepL API** | yes | Best quality, own API key |

The app can install and manage a **local LibreTranslate** instance for
you, which is the option to pick if you would rather nothing left the
machine. The hosted variant offers a preset public instance or your own
URL.

If a backend fails, the app falls back rather than dropping the message:
a failed translation sends the original text and says so in the status
line.

### Show original + translation

Off by default. When on and a translation actually happened, both
languages go out:

```
Wie geht es dir? → How are you doing?
```

### "Say when a translation is running"

**On by default.** Translating is a network call, so between speaking
and the text arriving there is a gap that the chatbox spends showing the
previous message — which reads, to everyone else in the instance, as
nothing happening.

With this on, the gap says `Translate …` instead. The wording is
editable next to the toggle.

The notice goes out the same way the message itself does, so
`{text_output}`, `{stt_output}` and `{ttt_output}` show it too, and the
Line and Variables routes work unchanged.

### Use cases

| Situation | Setup |
| --- | --- |
| Speaking German in an English instance | Speech to Text, `de-DE` → `en` |
| Typing to someone whose language you do not speak | Text to Text |
| Subtitling yourself for everyone | *Show original + translation* on |
| Nothing may leave the machine | LibreTranslate, local instance |
| Best quality, willing to pay | DeepL with an API key |
| Speech as one line among the apps | Send as → Line |
| Speech placed by a template | Send as → Variables, then `{stt_output}` |
