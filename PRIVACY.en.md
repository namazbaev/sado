# Privacy policy

Effective date: December 26, 2026 · Version 1.5

Sado is an extension for Chrome and Microsoft Edge. It adds Uzbek subtitles and voice-over to online course videos.
This page explains what data Sado works with, where it is stored and who it is sent to.

## In short

- **Your lessons and API key never reach us.** Translation and voice requests go straight from your browser to the
  service you choose. You don't need to sign up either.
- **Everything stays in your browser.** Your API key, settings, glossary and saved lessons stay in this browser
  only. You can delete them at any time.
- **Text is sent only with your consent.** For translation, the lesson subtitles go to the service you choose
  (usually Google Gemini); for voice-over, the translated text goes to Google Gemini. This starts only after you
  click «Roziman» ("I agree").
- **No ads, no tracking.** Sado uses no cookies or ads, and your data is never sold. After you click «Roziman», usage data is also sent to us. It never includes your name, lessons, sites or API key, and you can turn it off at
  any time.

## 1. Who we are

Sado is developed and maintained by Shakhzod Namazbaev ("we"). This policy applies to the Sado extension in the
Chrome Web Store and Microsoft Edge Add-ons.

If you have questions, write to [namazbaevshakhzod@gmail.com](mailto:namazbaevshakhzod@gmail.com).

## 2. How Sado works

When you open a lesson on a course site, Sado takes the lesson's original subtitles (usually English) from that
site itself — from the subtitle file the page loads or, on Udemy, from the site's own API, just as the page does.
It then sends the subtitles to the translation service. The translation appears over the video as Uzbek subtitles.
In voice mode, Google Gemini reads the translation aloud; for this it must also be your translation service.

Requests go straight from your browser to the service, with the API key you entered. There is no Sado server in
between, so this data never reaches us.

If a lesson was translated before, Sado takes the translation from the Library and sends nothing to the service.
The tests in Settings ("Ulanishni tekshirish" — check connection, "Ovozni eshitish" — hear the voice, the pronunciation
preview) send only a sample sentence or a word you typed, not lesson text; the model list request contains no text at
all.

## 3. What data Sado handles

The table lists every type of data Sado uses.

| Data | Where it's stored | Who it's sent to | How long it's kept |
|---|---|---|---|
| **API key** — for the translation service (for example, Gemini) | In your browser, in extension storage | Only to the service that issued the key — with each request | Until you delete it |
| **Lesson subtitles** — original text and translation | In your browser, in Kutubxona (the Library) | Original — to the translation service. Translation — to Google Gemini if voice is on | Until you delete the lesson from the Library |
| **Lesson title and identifier** (on sites you turn on — the page address) | In the Library — to link a translation to the right lesson | No one | Until you delete the lesson from the Library |
| **Glossary and pronunciation list** | In your browser | Included in translation requests, so terms are translated and read the way you set them | Until you delete it |
| **Voice** — audio read by Gemini TTS | In your browser | No one: replaying a line doesn't send it to the service again | The oldest is removed when the size limit is reached |
| **Settings** — mode, voice, subtitle style, daily limit, consent | In your browser | No one | Until the extension is removed |
| **Usage measurements** — today's usage, Gemini TTS count, Gemini TTS request outcomes for the last 7 days (numbers only), translation and voice speed, counts for recent lessons (with the lesson identifier, no text) | In your browser | No one. Included in the Yordam (Help) report without the lesson identifier | Reset daily, or kept for the last 7 days or the last 10 lessons; not removed when you delete a lesson from the Library |
| **Diagnostics log** — error code, task type, time and site name (for example, udemy) | In your browser, last 50 entries | No one — unless you copy and send it yourself | Old entries are removed automatically |
| **Usage data** (you can turn it off) — how far setup got, which AI model was used, how many lessons were translated, time watched, error type, browser and Sado version | In your browser until it is sent, then in the overall totals on our server | Us, our server at Cloudflare. Details in section 7 | In the browser — until you turn it off; in the totals — up to 2 years |
| **Subtitle file address** — the subtitle file a page requested and that page's address | In your browser, temporarily | No one | Until the tab or browser is closed |

The diagnostics log and usage measurements never contain your API key or lesson text. The Gemini TTS count stores
a short one-way fingerprint of the key, not the key itself.

## 4. What we don't collect

- **Personal details** — your name, email and the like. Sado has no accounts.
- **Browsing history.** Sado doesn't keep your browsing history. It reads page content only on course sites and
  sites you turn on.
- **Video or audio.** Sado doesn't record the video or send it anywhere.
- **Payment details or location.**
- **Tracking that identifies you.** Sado uses no cookies, ads or tracking tools. We can't tell who sent the usage
  data.

## 5. Third-party services

For translation and voice-over, Sado works with the services below. They process the text you send under their own
terms and privacy policies, which we don't control.

- **Google Gemini API** — translation (default) and the Gemini TTS voice.
  [Gemini API Terms](https://ai.google.dev/gemini-api/terms) ·
  [Google Privacy Policy](https://policies.google.com/privacy)
- **Another translation service you choose** — Anthropic, OpenAI, OpenRouter or Groq. That service's terms apply.

> **About the Gemini API free tier.** On the free tier, Google uses the text you send to improve its products, and
> people may review it. Don't use the free tier for lessons that contain confidential or personal information. Paid
> tiers have different terms — see Google's terms for details.

## 6. Consent

Before sending any text to a service for the first time, Sado shows what will be sent and where, and asks for your
consent. Neither text nor usage data is sent until you click «Roziman» ("I agree"). Consent covers the selected
service: if you switch to another one, Sado asks again.

If the list of services or this policy changes significantly, Sado asks for consent again.

You can stop sending at any time: turn off subtitles and voice, or click «Rozilikni qaytarib olish» (withdraw
consent) in Settings → Maxfiylik (Privacy). After that nothing is sent to the service, and translation and voice stop at
once in open lessons. Withdrawing consent stops this too.

The «Roziman» button also turns on usage data: what it contains is written next to the button. You can turn
off only this and keep translation (section 7).

## 7. Usage data

Sado tells us how it is used and where errors happen. This starts after you click
«Roziman» ("I agree"). If you turn this off, every Sado feature still works.

**What is sent:**

- how far setup got and the day you agreed: whether an API key was entered, translation was connected, the first lesson
  started translating, and a lesson was watched on another day;
- the name of the AI service and model used for translation and voice;
- how many lessons were translated and how many seconds of voice were generated;
- how many seconds you watched a lesson with Uzbek subtitles or voice;
- the type of an error (for example, a limit was reached or the API key was rejected) and how many times it happened;
- the browser name (Chrome, Edge or other) and the Sado version;
- the day this belongs to (without the time) and how many days have passed since the previous use, so that one person
  isn't counted twice.

**What is never sent:** your name, email, API key, the lesson's title or text, the site's name or address. The
data also contains no ID tied to you or your device.

**Where they go and how long they are kept.** The numbers are sent to our server at Cloudflare at most once every half
hour. When you reach a new stage of setup, they are sent without waiting. The server adds the numbers to daily totals and
doesn't store the report itself. The totals are kept for up to 2 years. So that a report isn't added twice, its one-time
random number is kept for 7 days and then deleted. Your IP address is used only to stop an excessive number of requests
and is not stored. This data is never sold or used for advertising.

**How to turn them off.** At any time click «O'chirish» (Turn off) in Settings → Maxfiylik (Privacy) → «Foydalanish ma'lumotlari» (Usage data). It stops at once, and numbers not sent yet are deleted from your
browser. Clicking «Roziman» again later doesn't turn them back on: only you can do that, in the same place. Numbers
already sent can't be deleted separately: they are part of the totals, and we don't know which ones are yours.

## 8. Browser permissions

Sado asks the browser for the permissions below and uses each one only for the stated purpose.

| Permission | When it's requested | Why it's needed |
|---|---|---|
| **Read and change data on course sites** — the sites where Sado always works (Udemy, Frontend Masters) | At install | To read lesson subtitles and show Uzbek subtitles over the video |
| **Translation and speech service addresses** — Gemini, Anthropic, OpenAI, OpenRouter, Groq | At install | To send requests straight to the service you chose. Nothing goes to the other services |
| **Access to this site only** — for YouTube and Coursera | When you turn the site on | Same as above, but only on the site you turned on |
| **Access to all sites** — for other course sites | When you turn on a site that isn't listed | On such sites the subtitle file is often loaded from another address. The Sado panel runs only on sites you turned on; if another tab requests something that looks like a subtitle file, its address stays only temporarily in your browser |
| **Storage** (`storage`, `unlimitedStorage`) | At install | To keep your API key, settings, glossary and Library in your browser; the Library can grow past the usual 10 MB limit |
| **Observe network requests** (`webRequest`) | At install | To find the subtitle file the lesson page loads. Requests are never blocked or changed |
| **Run scripts** (`scripting`) | At install | To start Sado on sites you turned on and in open tabs without reloading the page |
| **Current tab** (`activeTab`) | At install | To know the current site's address when you open the Sado window, so it can offer to turn Sado on there |
| **Side panel** (`sidePanel`) | At install | To show the lesson transcript in the browser's side panel |
| **Offscreen document** (`offscreen`) | At install | To play the Gemini TTS voice inside the extension when the page doesn't allow audio playback, and to compress audio for the voice cache |

To turn Sado off on a site you turned on, click «Bu saytda o'chirish» (turn off on this site) in the Sado window.
The permission for that site is removed as well; "access to all sites" is removed when the last site turned on with
it is turned off.

## 9. Viewing and deleting your data

You can view and delete the main data in Sado's settings:

- **API key** — Settings → Tarjima (Translation) → the «O'chirish» (Delete) button
  next to the API key.
- **Saved lessons** — Settings → Kutubxona (Library) → a single lesson or «Hammasini o'chirish» (Delete all).
- **Glossary** — Settings → Atamalar (Terms).
- **Consent** — Settings → Maxfiylik (Privacy) → «Rozilikni qaytarib olish» (withdraw consent).
- **Usage data** — Settings → Maxfiylik (Privacy) → «Foydalanish ma'lumotlari» → «O'chirish» (Turn off).
- **Everything at once** — remove Sado from your browser. The browser deletes everything Sado stored. It then opens
  a short feedback page on GitHub; nothing is added to its address.

The voice cache, usage measurements and diagnostics log have no separate delete button: they expire on their own at
their size or count limits and are not removed when you delete a lesson from the Library. All of them are deleted when
you remove Sado from your browser.

Text sent to the services is kept under their own rules. To delete it, contact that service.

## 10. Security

- All requests are sent over an encrypted HTTPS connection.
- Your API key is kept in extension storage — websites can't read it. It isn't protected by a separate password,
  though: anyone with access to your browser profile on this computer could see it. If you used a shared computer,
  delete the API key when you're done.
- Never share your API key. If it leaks, delete it on that service's website (for Gemini — Google AI Studio) and
  create a new one.

## 11. Children

Sado is not intended for anyone under 18: under the Gemini API terms, only people aged 18 or older may use it. We
don't collect personal data from anyone, including children.

## 12. Chrome Web Store requirements

Sado's use of data complies with the Chrome Web Store User Data Policy, including the
[Limited Use](https://developer.chrome.com/docs/webstore/program-policies/limited-use/) requirements. This means
data is used only for Sado's single purpose — translating lessons and reading them aloud — and usage data only
to improve it. It is never sold, never used for advertising and never used to determine creditworthiness.

## 13. Changes to this policy

If this policy changes, the new text appears on this page with a new date and version number. If the change is
significant (for example, a new service is added or the usage data includes something new), Sado tells you in the
extension and asks for your consent again. Previous versions are listed at the end of the page.

## 14. Contact

For privacy questions, suggestions or data deletion requests, write to
[namazbaevshakhzod@gmail.com](mailto:namazbaevshakhzod@gmail.com) or to the Sado support bot on Telegram,
[@sado_support_bot](https://t.me/sado_support_bot). Please include your Sado version: Settings → Yordam
(Help) → «Texnik ma'lumotni nusxalash» (copy technical details) adds it for you.

Messages you send to the bot, along with your name and Telegram username, are passed to the Sado author so they can
reply. A small program on Cloudflare relays them. It does not store message text: to avoid repeating the "delivered" reply,
it keeps only your Telegram ID and the time, and deletes them within 7 hours. The conversation stays in Telegram
chats.

If you join the Sado Pro list in the bot, your Telegram ID and the day you joined are kept on our Cloudflare server for up
to one year, so we can message you when Pro is out. Send `/bekor` to the bot and they are deleted right away.

---

This policy is published in Uzbek, English and Russian: [O'zbekcha](PRIVACY.uz.md) · [English](PRIVACY.en.md) ·
[Русский](PRIVACY.ru.md). If the versions differ, the Uzbek text prevails.

### Version history

- **1.5** — December 26, 2026. Contact: what the Sado Pro list in the Telegram bot stores and for how long.
- **1.4** — December 23, 2026. Usage data was added: it is sent after you click «Roziman» and can be
  turned off separately. Section 7 says what is sent and how long it is kept.
- **1.3** — December 23, 2026. The Microsoft Edge voices were removed: Sado no longer sends anything to Microsoft.
  In Edge, as in Chrome, Google Gemini reads the translation aloud, only when it is also your translation service.
- **1.2** — October 28, 2026. Contact: the Sado support bot on Telegram instead of a personal account; how messages
  to the bot are delivered.
- **1.1** — October 25, 2026. The Azure Speech voice was removed: Sado no longer sends anything to Azure, and a
  previously saved Azure API key and region are deleted from your browser after the update.
- **1.0** — October 25, 2026. Policy rewritten: summary, data and permissions tables, version number.
