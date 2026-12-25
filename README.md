# خلي بالك — Khali Balak

**An Arabic voice scam detector.** Forward a suspicious voice note or a call recording; it tells you — by voice, in Egyptian Arabic — whether it is a scam, why, and the one thing to do next.

Live: https://zero-wabot.github.io/khalibalak/ · Demo video (78s): https://zero-wabot.github.io/khalibalak/khali-balak-demo.mp4
Built during **AI for Humanity** (Devpost), December 2026.

---

## The problem

Voice is how scams arrive for people who cannot read a sender, check a link, or search a number: a call from "the bank", a voice note from "your son" who is in trouble, a "courier" asking for a fee. Voice cloning has made the family-emergency script cheap to run at scale, and most victims are the least equipped to check — elderly people, people with low literacy, and anyone under time pressure.

Consumer scam-checking tools are English-first and text-first. There is almost nothing Arabic-first and voice-first, and the people who need it most are exactly the ones who will not read a wall of text.

## What it does

1. You send a voice note (or record the call, or paste the text).
2. It transcribes it, then scores it against the patterns real scams use.
3. It answers **by voice and by text** with:
   - a verdict — **نصب / مشبوه / يبان سليم** (scam / suspicious / looks safe),
   - a score out of 100,
   - the **exact phrases** from the message that triggered each flag,
   - the single next step, and a short "don't do this" list.

Nothing in the interaction requires reading: the verdict is spoken, the buttons are icons, and every screen has a "listen" control.

## How it works

```
voice note ──▶ Whisper (speech-to-text) ──▶ signal engine ──▶ optional model pass ──▶ verdict + TTS
                     │                          │                    │
              Arabic ASR              deterministic Arabic     paraphrase-aware
                                      pattern scoring          second opinion
```

**1. Speech to text.** Whisper large-v3, with a fallback chain: our own Cloudflare Worker first, then a hosted Whisper large-v3 endpoint, then on-device dictation (Web Speech), then pasted text. A scam checker that fails silently is worse than useless, so every link has a next link.

**2. The signal engine (the core, and it is not a wrapper).** Ten weighted signals, matched on soft-normalised Arabic (alef/ya/ta-marbuta unified, diacritics dropped) so `حالًا`, `حالا` and `حالاً` all hit, while the quote shown to the user is sliced from the **original** text:

| Signal | Weight | What it catches |
|---|---|---|
| OTP / credential request | 32 | كود التحقق, الرقم السري, CVV, بيانات الكارت |
| Irreversible payment rail | 22 | فودافون كاش, انستاباي, كارت شحن, USDT, ويسترن يونيون |
| Remote access / link install | 22 | AnyDesk, TeamViewer, نزّل التطبيق, افتح اللينك |
| Prize / windfall bait | 20 | كسبت, اخترناك, ورثة, تعويض, قرض |
| Family-emergency script | 18 | ابنك, حادثة, القسم, محتاج فلوس |
| Personal-data request | 18 | الرقم القومي, صورة البطاقة, تاريخ الميلاد |
| Secrecy request | 16 | متقولش لحد, بيني وبينك |
| Threat / consequences | 16 | هيتقفل, غرامة, قضية, هنجيبك |
| Urgency / time pressure | 14 | بسرعة, حالًا, آخر فرصة, متأخرش |
| Authority impersonation | 14 | خدمة عملاء, البنك, مباحث, النيابة, الضرائب |

Combinations add weight: OTP **and** a payment rail (+15), authority **and** urgency (+8), family **and** money (+8), authority **and** money/OTP (+10). Score is capped at 100; **≥55 = scam, ≥25 = suspicious, below that = safe**.

**3. Model pass.** A language model reads the same transcript for paraphrased scripts the rules do not cover (e.g. "لو ماسددتوش النهارده هيتحول الملف للقانوني" with no classic keyword). Its reasons are accepted only if the quoted phrase is literally present in the transcript, and its score is merged with — never substituted for — the rule score. If the model is unavailable, the verdict still stands and the UI says the model pass did not run.

**4. Voice out.** The verdict and next step are spoken in Arabic through TTS, with the device's own Arabic voice as fallback.

## Evidence in the answer

Every flag shows the quote it came from, highlighted in the transcript:

> 🔑 بيطلب كود أو بيانات سرية — «الكود»
> 🏛️ بيدّعي إنه جهة رسمية — «خدمة عملاء»
> 🤫 بيطلب منك تخبي الموضوع — «متقولش لحد»

That is the difference between "AI says it's a scam" and something a person can check.

## What is live, and what is not

- **Live:** the web app (installable, works on any phone browser), voice-note upload, live dictation, pasted text, three built-in example voice notes, the verdict/evidence/next-step flow.
- **Not live:** the WhatsApp channel. The same pipeline is a thin adapter (inbound voice note → STT → engine → TTS reply), but connecting a WhatsApp session needs a dedicated number and a QR scan, which is not done. Nothing here touches an existing WhatsApp session.

## Privacy and limits

- No account, no analytics, no tracking. The audio goes to the transcription engine and is not stored; the transcript stays in the browser.
- It never asks for the user's data. It reads only the message being checked.
- **Advisory, not a guarantee.** It can miss new scripts, misread poor audio or heavy dialect, and it is not a substitute for calling the bank or the police. The app says so on screen.

## Running it

Single file, no build, no keys:

```bash
python3 -m http.server 8080   # then open http://localhost:8080
```

Speech-to-text and the model pass are the only network calls; both have a fallback so the app still works without them.
