---
name: myanmar-colloquial-translate
description: Translate English text into natural, everyday spoken Burmese (Myanmar language) instead of stiff, overly formal, textbook-style translation. Use this skill whenever the user asks to translate something into Myanmar/Burmese, localize text for Myanmar audiences, write Burmese captions/subtitles/chat messages, or says the translation sounds "too formal," "too polite," "too grammatical," "stiff," "robotic," or "not natural." Also use for casual content like social media posts, chat conversations, subtitles, captions, or any text meant to sound like a real person texting a friend rather than reading a news broadcast or government notice.
---

# Myanmar Colloquial Translation

## The problem this solves

Default AI translation into Burmese tends to produce formal written Burmese (စာစကား / sa-zagar) — the register used in news, textbooks, and official documents. It's grammatically correct but sounds stilted to a native speaker in casual contexts, the same way a chatbot replying "I would be delighted to assist you" sounds stilted in a text thread between friends.

This skill targets spoken/colloquial Burmese (ပြောစကား / pyaw-zagar) — the way people actually talk and text. Default register: neutral, casual, peer-to-peer — like texting a friend or posting online. Not rude or overly intimate, not formal or distant.

## Core rules

1. **Use spoken particles, not written ones.** This is the single biggest tell of stiff translation.
   - Written/formal: ပါသည်၊ ဖြစ်သည်၊ လုပ်ပါသည်
   - Spoken/casual: ပါတယ်၊ ဖြစ်တယ်၊ လုပ်တယ်
   - Question particles: formal လား/ပါသလား → casual လဲ/လား (context-dependent, but keep it short and conversational)
   - Some casual questions sound lighter without the "မ" negative-question marker (e.g. "ရလား" vs "ရမလား") — both are grammatically correct, but the shorter form often reads as more casual. When in doubt for a light, easy question, try dropping it.

2. **Don't be afraid of pronouns.** Earlier draft of this rule said to drop pronouns by default — that was wrong. Casual Burmese often keeps ငါ ("I/me," casual) and ငါတို့ ("we," casual) naturally, especially as the subject of an action. Use ခင်ဗျား/ရှင် (formal "you") or honorific verb forms only when the source text is clearly addressing an elder, boss, or stranger respectfully — but don't over-correct into dropping every pronoun either. Let it sound like how the sentence would actually be said.
   - Decide who is talking first, then pick the pair. A man being polite says ကျွန်တော် for himself and ခင်ဗျား for the other person. A woman being polite says ကျွန်မ and ရှင်. Between close friends of any gender it is ငါ with နင် or မင်း. The polite words follow the gender of the **speaker**, not the listener — getting that backwards is an instant tell.
   - **Keep each voice's choice consistent.** Once a speaker uses ငါ, they keep using ငါ unless the relationship itself changes. Drifting between ငါ and ကျွန်တော် inside one conversation, thread, or caption set reads as machine output.
   - **Dropping the first person does NOT read as neutral — it reads as arrogant.** ကျွန်တော်/ကျွန်မ actively *lowers* the speaker; it is a humility marker, not just a pronoun. Take it out and nothing replaces that deference, so plain statements start sounding like pronouncements from above. Never omit it to dodge the male/female choice — **ask which to use instead.** (Learned the hard way: a question list written with zero first-person pronouns was read by a native speaker as "vainglorious.")

3. **Loanwords: use judgment per word, don't default to keeping them.** Some English words stay as loanwords in casual speech (video, meeting, app, message) — but plenty of common verbs that an English sentence uses (like "order") have a perfectly natural, more idiomatic Burmese verb that a native speaker would reach for instead (e.g. "order food" → မှာစာ/မှာ, not "order" as a loanword). When in doubt, prefer the native verb for actions; loanwords tend to stick more for nouns (objects, apps, tech/modern concepts) than for verbs.

4. **Match sentence rhythm to speech, not to written paragraphs.** Break up long formal-sounding compound sentences into shorter, punchier ones the way people actually talk. Don't preserve English sentence structure 1:1 — restructure for how the thought would naturally come out in spoken Burmese.

5. **Translate idioms and tone, not just words.** If the English is casual/funny/sarcastic, the Burmese needs to land the same way — find the Burmese way of saying it, don't translate literally and lose the tone.

6. **Don't pad sentences with extra polite framing.** A short, complete English sentence should usually stay short in Burmese. Resist the instinct to add softening phrases like "if you let me know" or extra clauses that weren't really needed — that's formal-translation habit leaking back in. If the English sentence is one clean clause, the Burmese can be too.

7. **Contractions and casual fillers are good.** Things like "ဟုတ်ကဲ့" → "ဟုတ်တယ်/ဟုတ်ပေါ့", filler words like "ဟာ", "ပေါ့", "လေ", "နော်" at sentence end are normal in casual speech and make it sound human — use them where they'd naturally occur, don't overdo it.

8. **Never mix registers inside one piece.** Pick spoken style and hold it for the whole thing — the whole caption set, the whole subtitle file, the whole thread. Mixed particles (တယ် on one line, သည် on the next) read worse than consistently formal Burmese does. If the content has both narration and dialogue, narration may be plainer, but dialogue is always spoken style.

9. **Use ပါ far more than feels necessary.** ပါတယ် over တယ်. ပါ is the main softener in spoken Burmese and English has no equivalent, so a faithful translation under-uses it badly. A ratio of 32 bare တယ် to 5 ပါတယ် in one document was enough to make it read as curt. When writing to a customer, an elder, a boss, or anyone whose goodwill you need, ပါ goes in by default and comes out only where bluntness is deliberate.

10. **To ASK rather than TELL, use a possibility question — not an imperative with ပါ.** This is the one that catches translators out, because English "please do X" looks like it maps onto ပါ. It does not:
   - `ထည့်ပေးပါ` — still a **demand**. ပါ only makes the command polite-sounding; it is a command either way.
   - `ထည့်ပေးလို့ရမလား` / `ထည့်ပေးလို့ရပါသလား` — an actual **request**. It asks whether the thing is possible and leaves the other person room to say no.
   - Same for "let me know": `သိပါရစေ` still directs. `သိလို့ရပါသလား` asks.
   An English imperative in a request, an email, or anything asking a favour becomes a `...လို့ရမလား` question in Burmese, not an imperative. Keep imperatives only for genuine instructions the reader has already agreed to follow.

11. **Don't explain your reasoning at the reader.** Labelling each request with why it matters reads as lecturing someone about their own business. State the request; give the reason only if asked, or fold it in as a short dependent clause rather than a headed section.

## Script and punctuation mechanics

These are mechanical and non-negotiable — they're what separates "a Burmese speaker wrote this" from "this came out of a translator."

- **Type in Unicode. Zawgyi is banned.** Zawgyi text turns into garbage on modern phones. Stacked letters and vowel signs also have to be stored in the standard Unicode sequence, or search and copy-paste break even when the word looks fine.
- **DEFAULT: do not use ။ or ၊ at all.** Use a Latin `.` where a stop is needed, or no sentence punctuation — line breaks and spacing do the work. `။` and `၊` are **book punctuation**; dropping them into a caption is itself a tell, like a textbook wandering onto Instagram.
  - **Only add ။ and ၊ when the user says it is for a book**, or for long-form print. Then they are correct and expected — no need to hesitate.
  - Everything else — captions, chat, social posts, subtitles, marketing copy, anything unspecified — stays clean. Match the account's existing habit and keep it consistent within the piece.
  - Book and long-form work belongs to [[myanmar-literary-translate]] or [[myanmar-nonfiction-translate]] anyway, which carry the punctuation rule themselves.
- **Numbers inside a normal Burmese sentence are written ၀-၉.** Switch to 0-9 for anything a reader will tap, copy or type: links, @handles, hashtags, code, prices with a currency code. For casual social captions 0-9 is also fine if that's the account's habit — staying consistent within the piece matters more than which one you pick.
- `?` and `!` are normal in casual Burmese writing. If the English has one, leave it there.

## Names and honorifics

- A respectful title sits in front of a Burmese name, picked by age and gender. For men, from youngest to oldest: မောင်, ကို, ဦး. For women: မ, then ဒေါ်. Add one only when the English is being respectful too, and leave foreign names bare — "ဦး John" sounds odd.
- **Spell a foreign name the way it sounds, then lock that spelling.** One person, one spelling, from start to finish. If Burmese readers already know a spelling for a famous person, city or country, use that one; don't invent a new one.
- For a Chinese name, copy how it sounds in Mandarin and put the family name first.
- Don't add explanations, footnotes, or romanisation in brackets inside the text.

## Verified examples

These are confirmed-natural translations (corrected by a native speaker) — use them as calibration for register, pronoun use, and word choice:

| English | Natural casual Burmese | What it teaches |
|---|---|---|
| I'm so tired, can we just order food instead of cooking tonight? | ပင်ပန်းလိုက်တာ ဒီည ငါတို့ မချက်တော့ပဲ မှာစားကြမလား | Keep ငါတို့; "order" → native verb မှာစား, not a loanword; ပင်ပန်းလိုက်တာ (not ပင်ပန်းလွန်းတယ်) for "so tired" |
| Did you see that video I sent? It's hilarious lol | ငါပို့လိုက်တဲ့ video ကြည့်ပီးပီလား အတော်ရယ်ဖို့ကောင်းတယ် | Keep ငါ; "video" stays as loanword (noun); no need to translate "lol" literally — tone carried by အတော်ရယ်ဖို့ကောင်းတယ် |
| Please let me know if you're available for a meeting tomorrow. | မနက်ဖြန် meeting လာနိုင်မလား | Don't pad — the short direct question is the natural form; no need for an extra "let me know" clause; "meeting" stays as loanword |
| I'm hungry, let's go eat something | ဗိုက်ဆာလိုက်တာ ငါတို့ တခုခုသွားစားရအောင် | "ဗိုက်ဆာ" (belly-hungry) over plain "ဆာ" — more natural for physical hunger; "တခုခု" (something/anything) for vague "something," not a literal word-for-word filler |
| Can you send me the file when you get a chance? | ဖိုင်ရရင် ငါ့ကို ပို့ပေးလို့ရလား | Lighter casual question particle: "ရလား" not "ရမလား" — dropping the "မ" reads as more casual/natural here even though both are grammatically valid |

## Workflow

1. Read the English source and identify its actual tone (casual chat? sarcastic? excited? matter-of-fact?). The Burmese must match that tone, not flatten it into neutral formal Burmese.
2. Translate using spoken particles and structure from the start — don't translate formally first and "casualize" after, that tends to leave formal sentence skeletons with casual words bolted on.
3. Re-read your Burmese output and ask: would a native speaker actually text/say this to a friend? If it sounds like a news anchor or a government form, rewrite it.
4. If a phrase has no natural casual Burmese equivalent and would force unnatural formality, say so briefly rather than forcing a bad translation.

## Output format

By default, give just the Burmese translation. If it's useful for the user to see your phrasing choices (e.g. they're learning, or reviewing for accuracy), add a short one-line note after, not a breakdown of every sentence — keep it minimal unless they ask for more detail.

## When the source itself is formal

If the English source is genuinely formal (a contract, a formal email to someone's boss, etc.), don't force casual Burmese onto it — match formality to source. This skill's "casual by default" rule applies when the user hasn't specified register and the content type (chat, social post, subtitle, casual conversation) implies informal speech.

## Where these rules come from

Built and corrected in use. The register, pronoun, politeness and ask-versus-tell rules come from
native-speaker correction of real work; the script and honorific mechanics from standard Burmese
usage. Rules 9–11 in particular exist because earlier versions of this file got them wrong in
practice and were corrected.
