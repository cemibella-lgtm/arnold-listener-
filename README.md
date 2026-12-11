# Arnold Listener

**Live app:** https://cemibella-lgtm.github.io/arnold-listener-/

Anyone who opens that link gets the current version of the app. GitHub Pages redeploys this repository on every push or merge to `main`, so the page updates automatically. After this workflow is on `main`, set the repository’s Pages source to **GitHub Actions** once (Settings → Pages). Later pushes publish by themselves.

Imported ebooks, bookmarks, and settings stay private in each person's own browser. They are saved only on that device and are never uploaded to this repository or to the published site. This repo contains the empty player only: no API keys and no book text.

The page at that URL is [`index.html`](index.html) in this repository.

---

# Arnold Listener — local setup guide

One file: **`index.html`**. Double-click it (Chrome, Edge, Safari or Firefox). No install, no build, no server.
It contains **no book text**. You load your own legally obtained free files and the app remembers them in *your* browser (IndexedDB).

## 1. Folder layout (put Inner Land first)

```
Arnold-Library/
├── App/
│   └── index.html                    ← open this
│       lib/                           (optional, for offline PDF/EPUB — see §5)
├── Inner-Land/                       ← your priority series
│   ├── 00-The-Inner-Land-Complete/   (one-volume / complete edition, if you have it)
│   ├── 01-The-Inner-Life/
│   ├── 02-The-Conscience/
│   ├── 03-Experiencing-God/
│   ├── 04-Fire-and-Spirit/
│   └── 05-The-Living-Word/
├── Other-Books/                      (Salt and Light, God's Revolution, The Early Christians, …)
├── Writings/                         (shorter essays, talks, pamphlets, Inner Land excerpts/chapters)
└── German-Originals/                 (e.g. Innenland — handy for Compare Editions)
```

Where the free copies come from (official sources only): **plough.com** (free ebook downloads, sometimes needing a free Plough login),
**eberhardarnold.com**, and public-domain / lendable scans on **archive.org** or **HathiTrust**. Always follow each site's terms.
Files in a subfolder like `01-The-Inner-Life/` can have any name — the app recognises *The Inner Life, The Conscience, Experiencing God, Fire and Spirit, The Living Word, Inner Land (complete)* and German *Innenland* from the title or file name.

## 2. Load your books

1. Open `index.html`.
2. Drag **`Arnold-Library/Inner-Land`** (or the whole `Arnold-Library`) onto the page — or press **Choose a folder**. PDF, EPUB, TXT and MD are all fine; a whole folder imports in one go.
3. **Books and Writings are kept apart.** Big pills at the top of the Library switch between **All**, **📚 Books** and **✍️ Writings** (All is the default, and your choice is remembered). *Books* holds full volumes, with *The Inner Land* (Complete / Vols. 1–5 / German *Innenland*) pinned at the top, then other full books. *Writings* holds shorter essays, talks, pamphlets and Inner Land excerpts or chapters. A file is filed as a Writing automatically if it sits in a `Writings/` folder, if its name contains a word like essay, talk, lecture, pamphlet or excerpt, or if it is shorter than about 4,000 words and is not one of the main Inner Land volumes. Everything else is a Book. If the guess is wrong, press **→ Writing** / **→ Book** on the item, or use **Edit → Shelf: Book or Writing**.
4. The Inner Land volumes file themselves into a **“The Inner Land”** collection at the top of the Library in order (Complete Edition, Vol. 1–5, then the German original). Missing volumes show as empty slots. Everything else lands under **Other books**.
5. Press **Resume / Start listening**. Your book, chapter and sentence are saved automatically.

Wrong grouping or title? **Edit** on any book lets you fix title, author, language and collection. Chapters odd? **Re-split chapters** (auto-detect, custom regex, or fixed ~1,200-word sections).

## 3. Everyday use (built for low distraction)

- **Big Play button**, one-tap **voice persona** pills right above it, and **speed presets** (0.75× … 2.0×, plus − / + in 0.05× steps and an exact readout). Speed changes apply instantly and are remembered. A persona never silently changes your speed — use *Reset to persona default* if you want its suggested pace.
- **Listen for 10 / 15 / 25 min (Pomodoro) / End of chapter** — a gentle countdown, then it finishes the sentence, pauses, chimes softly and says well done.
- **Karaoke** highlights the spoken word (exact when your voice reports word timing, otherwise a smooth estimate; for external AI voices it follows the audio time).
- **Focus Mode** (`F`): only the current passage, big controls, speed and Karaoke. `Esc` exits.
- **Bookmark** (`B`) saves the exact sentence in one click; type a quick note in the toast if you like.
- Shortcuts: `Space` play/pause · `←` `→` sentence · `[` `]` chapter · `,` `.` (or `−` `+`) slower/faster · `F` focus · `K` karaoke · `B` bookmark.
- Themes: Warm Paper, Sepia, High-Contrast Light, Dark Walnut. Advanced voice/API settings live in the ⚙ drawer.

## 4. Compare Editions (Inner Land workflow)

Open the **Compare Editions** tab, choose any two imported books — e.g. **Edition A** = newest Plough English volume, **Edition B** = an older Archive.org / HathiTrust English copy or the 1918/modern German *Innenland* — and pick a chapter on each side independently (numbering often differs). Read side by side, **Listen to Edition A / B / My Notes**, and record *Preferred wording* and *Comparison notes* per chapter pair (saved locally; export from the tab or ⚙ → Your data). German text is read with a German voice if your system has one. No text is built in — it only shows files you loaded.

## 5. PDF / EPUB libraries and offline use

PDF.js and JSZip are fetched from **cdnjs.cloudflare.com** the first time you import a PDF/EPUB. TXT and MD need nothing. If you are offline you will see a friendly notice. To work fully offline, save these next to the HTML in a `lib/` folder:
`pdf.min.js`, `pdf.worker.min.js` (pdf.js 3.11.174) and `jszip.min.js` (3.10.1) — the app tries `lib/` automatically after the CDN.
Scanned PDFs without selectable text cannot be read; use the text/EPUB version instead.

## 6. Getting the best voices

**Recommended for authentic accents (bring your own key), best first:**

1. **Google Gemini 3.8 Flash TTS — top pick (free tier via Google AI Studio).** ⚙ → **★ Authentic Accents (Recommended)** → **Set up Gemini / ElevenLabs / OpenAI**. Paste your Gemini API key, choose **Gemini 3.8 Flash TTS (Recommended — Free Tier)** as the engine, then press **✨ Design Voice** on each persona. That creates a saved custom voice with the persona’s exact gender and accent description (taken from its accent prompt), and the returned preview plays if there is one. You can also pick a prebuilt voice or paste a Gemini voice ID per persona. Defaults are male prebuilt voices (`Orus`, `Puck`, `Charon`, `Iapetus`, `Fenrir`, `Algieba`, `Algenib`) for the seven main personas and the Male DJ, and `Kore` for the Female DJ. A short style cue (for example “warm male narration, Mexican-American accent”) is sent alongside the text; the text itself is read word for word. Gemini returns WAV audio, which plays through the same player as the other AI voices, so live speed control and Karaoke timing work the same way.
2. **ElevenLabs.** Paste your API key plus a Voice ID (per persona if you like); pick voices matching the accent and gender you want. Tip: switching the model field to `eleven_v3` (or v4) enables accent tags.
3. **OpenAI `gpt-4o-mini-tts`.** Still works with all 9 personas and their accent prompts, but it is **scheduled to shut down on Jan 6, 2027**, so plan to move to Gemini or ElevenLabs before then.

**Meta Muse Voice:** Meta’s Muse voice features live in the Muse app, and the Meta Model API’s voice model (Muse Voice Transcribe) is speech-to-text only. There is no public text-to-speech API, so it cannot be connected to this app.

**Accent Prompts (OpenAI & Gemini Design Voice).** In the same settings section, each persona has an editable *Accent Prompt*. They also feed Gemini’s “Design Voice”. Change it to make an accent stronger or subtler; it is saved in this browser. **Reset default** restores the built-in prompt.

**Free, local (default): browser / OS voices.**
- **Accented OS Voice** (on by default) — for **Mexican-American**, **Puerto Rican American** and **German-American** the app prefers a closer regional *system* voice: a Mexican/Latin-American Spanish voice (e.g. Juan, Jorge, Carlos), a Puerto Rican/Caribbean Spanish voice (e.g. Victor, Alonso), or a German voice (e.g. Markus, Conrad, Stefan). Those voices read English with that accent. It is a compromise: pronunciation can be less clear than an AI voice. Toggle it off to go back to a plain English voice. The toggle and the hint are right under the persona pills, and in ⚙ → Voices.
- Add voices in your OS for more choice: **Windows** Settings → Time & language → Speech (Edge “Online (Natural)” voices sound best); **macOS / iOS** Settings → Accessibility → Spoken Content → System Voice → Manage Voices (Enhanced/Premium); **Android / Chrome** Settings → Text-to-speech output. Installing a Spanish (Mexico / Puerto Rico) or German voice pack gives the accented mode more to work with.
- ⚙ → Voices lets you choose any installed voice per persona, and every persona has a **▶ Test Voice** button.

**Voice gender.** By default the seven main personas (Mexican-American, Puerto Rican American, German-American, Southern US, Eastern/Northern American, Cheech-style, Chong-style) use **male** voices: male system-voice names are preferred and the OpenAI defaults are male-sounding voices (`ash`, `echo`, `onyx`, `ballad`, `verse`, `fable`) with a “male narrator” instruction. The DJs are **one male** (Late-Night Smooth FM, `onyx`) and **one female** (Morning Drive High-Energy, `nova`). You can still pick any voice yourself in ⚙ → Voices.

API keys stay in this browser's `localStorage` and go only to the provider you pick (Google, OpenAI or ElevenLabs); sentences you hear are sent to it and may incur cost. AI voices are synthetic. If a key fails, the app falls back to your browser voice.

## 7. Notes

- Your data lives in this browser profile. Clearing site data removes it; use *Export notes & bookmarks* for a backup. Your original files are never changed.
- Don't redistribute copyrighted books or a library pre-filled with them; share only the empty app.
- Tested logic: run `node test.js` in this folder (needs only Node.js; it reads the logic straight out of the HTML).
