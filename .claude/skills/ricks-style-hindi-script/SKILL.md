---
name: ricks-style-hindi-script
description: Write a one-video Hindi "true story with a twist" Short in the Ricks Clips style: a little-known real story, a mocker who gets proven wrong, everyday Hindi, and a last line that hooks viewers into replaying. Use for any single-episode factual or story Short for YouTube Shorts and Reels, before film.json is written.
---

# Ricks-style Hindi script (one video, one true story, one twist)

Use this when the person wants a standalone Short about a real, little-known story, told like a friend explaining it. Output is a script that then becomes `film.json` (see CLAUDE.md and the supertonic-voice / supertonic-script-writing skills for voices, `<breath>` tags and linting).
Nobody can guarantee a video goes viral. The goal is to remove the known reasons people swipe away: slow start, no open question, no turns, a weak ending.

## 0. Rules
- Study formats, never copy. Do not reuse another creator's script, title, jokes or characters. Every video gets its own cast and story.
- The story must be **real and checkable**. Search for it first (web_search), confirm every number and claim in at least two sources, and write down the source links in `research.md`. If you cannot confirm a detail, leave it out.
- Dramatised parts (invented officer, invented lines, composite characters) are allowed but must be labelled. Put this in the description: **"सच्ची घटना पर आधारित, नाट्य रूपांतरण"**.
- Do not make real, named private people say things they never said. Use generic roles ("एक अफ़सर", "ट्रेनर") instead of names. At most one real name, only if it is public and essential.
- No dates or year numbers in the narration. Use "एक रात", "कुछ साल बाद". Numbers that matter (700 kabootar, 55 km) are fine and are shown big on screen with `nums`.
- No moral or "सीख" at the end. The last line is the reveal and the video loops.

## 1. Pick the topic
A good topic passes all five tests:
1. **Strange on first hearing**: one sentence makes people ask "wait, why?" ("पुलिस ने बंदूक के साथ कबूतर भी रख लिए").
2. **Has a mocker and a proven-right hero**: someone does something that looks silly, people laugh, and later it is exactly what saved the day.
3. **Verifiable**: reputable sources exist (news, government, museum, books).
4. **Visual in a cartoon**: it works with round-head characters, 3-4 simple places and 2-3 props.
5. **Indian or Hindi-relatable**: ghar, thana, sadak, shaadi, mausam, school, train. Untapped in Hindi compared with English channels.
Good sources of stories: unusual government services, tribal or local knowledge that outsiders mocked, old inventions kept alive on purpose, jugaad that beat expensive technology, disasters where the "outdated" thing worked.
Skip: celebrity gossip, politics, religion, anything that needs a villain real person, anything you cannot source.

## 2. The structure (target 55 to 70 seconds, about 160 to 200 Hindi words)
| # | Beat | Job | Example (Police ke Kabootar) |
|---|------|-----|------------------------------|
| 1 | Hook, first 2 seconds | The strangest fact, reason hidden | पुलिस ने बंदूकों के साथ... दो सौ कबूतर भी रख लिए. |
| 2 | Setup with one number | Make it concrete | थानों में सात सौ कबूतर हो गए. |
| 3 | Detail that makes it real | One tiny object | पैर में छोटी सी कैप्सूल, अंदर पतला काग़ज़ |
| 4 | The mocker | Someone laughs, in his own voice if possible | अब क्या चोंच से चिट्ठी लिखवाओगे? |
| 5 | Hero stays calm | No speech. One small action | ट्रेनर ने कुछ नहीं कहा. बस, दाना डाला. |
| 6 to 8 | Three escalations | Each one makes the old way look more useless | टेलीफ़ोन आया, रेडियो आया, ताने बढ़े |
| 9 | "देखो..." | Explain the science or logic with something everyone knows | आँख बंद करके भी घर का रास्ता पहचान लेते हो ना? |
| 10 | The crisis | Cut to danger. Music and sound change | बहुत बड़ा तूफ़ान आ गया |
| 11 | Everything modern fails | Short, hard lines | खंभे गिर गए. फ़ोन बंद. रेडियो भी बंद. |
| 12 | The mocker turns | The same person needs the thing he laughed at | उसी अफ़सर ने काँपते हाथों से लिखा, "मदद भेजो" |
| 13 | Last line | Biggest reveal, slow, nothing after it | बाहर की दुनिया से जुड़ने का... बस एक ही रास्ता बचा था. यही कबूतर. |

Turn rule: something new (a new fact, place, voice, sound or picture) every 6 to 8 seconds. If two beats in a row feel the same, cut one.

## 3. Everyday Hindi (this matters as much as the structure)
Write the way people talk at home, not the way a textbook or newsreader talks.
- Keep English words people already say: phone, police, message, radio, tension, signal, army, mobile, school, hospital, boss. Do not force "दूरभाष" or "आरक्षी".
- Short sentences, 6 to 14 words. One idea per line.
- Replace heavy words:
  | Avoid | Say |
  |---|---|
  | भर्ती कर लिए | रख लिए |
  | ठहाका मारकर हँसा | ज़ोर से हँस पड़ा |
  | भयानक तूफ़ान | बहुत बड़ा तूफ़ान |
  | ख़ामोश | बंद, चुप |
  | अत्यंत, परंतु, अतः, किंतु | बहुत, पर, इसलिए, लेकिन |
  | प्रारंभ करना | शुरू करना |
- Use real spoken glue: "तो हुआ ये कि", "अब सुनो", "देखो", "पता है क्या हुआ?", "बस", "एकदम", "सीधा", "अरे".
- Sound like one friend telling another. Never address "दर्शकों" or say "आज हम जानेंगे".
- Numbers and units as people say them: "पचपन किलोमीटर", "सात सौ".
- Read each line out loud. If you would not say it to a friend over chai, rewrite it.

## 4. Hook craft (first line decides everything)
Write 10 first lines, then choose one that passes: (a) a picture in the first second, (b) an unanswered question, (c) a number or odd object, (d) the audience's first guess is wrong, (e) the first frame of the film matches it.
Patterns that work in Hindi:
- "X ने Y के साथ Z भी रख लिए" (unexpected pairing)
- "जिसे सब बेकार समझते थे, उसी ने ..." (proven wrong)
- "ये चीज़ आज भी चलती है. वजह जानकर चौंक जाओगे." (only if the reveal is real)
Do not use: "क्या आप जानते हैं", "आज की कहानी", long greetings, "like और subscribe" in the first 10 seconds.

## 5. Making the audience stay and replay
- Open loop in line 1, answered only in the last line.
- Never give the answer early. Use "देखो..." to explain the how, not the result.
- The mocker's voice is a separate voice (a deeper or flatter Supertonic voice) so the cut feels like a new character.
- Use sound as a beat: music drops out right before the biggest line, a hit on the last word, a chime after it.
- Last line slow, then 1 to 2 seconds of silence on a held shot. No card, no moral. The video loops cleanly because the first line is the question the last line answers.
- Keep captions to 1 to 3 words at a time (the engine's caption groups do this).

## 6. Turn it into film.json
1. Voice: one narrator for the whole film (an energetic male such as M1 or a darker female such as F3). Give the mocker a separate voice via the beat's `voice` field and `speaker`.
2. Delivery per beat: hook, story, setup, rush, reveal, whisper, hit, final. Speed between 0.95 and 1.05. Get slowness from `pause`, not low speed.
3. Add `<breath>` before 2 or 3 confessions or reveals, and one `<sigh>` on a sad turn (the lint will remind you).
4. Music: light/comic start, wonder in the calm middle, storm or dark in the crisis, silence just before the reveal, triumph or a single hit at the end. Optional thriller bed: `music.bed="thriller"`, `bedUntil` a beat id.
5. SFX per beat with `sfx:[{"name":"knock","at":0.5}]`. Cinematic extras added in soundkit: `riser`, `braam`, `sting`.
6. Props: if a story needs a new object, add it to `studio/stage/kit/props.js` (the kabootar and coop were added this way) and place it in the place's `extra` or `props`.
7. Run: `python tools/supertonic_lint.py <film.json>`, then `python studio/make_video.py <film.json>`, look at `output/Storyboard.jpg`, fix framing, then `--steps sound`, then render in chunks of about 4 minutes with `python studio/render.py --full --budget 255` (re-run until `remaining 0`), then `--steps finish`.

## 7. Publishing pack (write it with the script)
- Title under 100 characters, with a curiosity gap and one emoji: "पुलिस ने कबूतर क्यों पाले? 🕊️".
- YouTube description: 2 lines, the "सच्ची घटना पर आधारित, नाट्य रूपांतरण" line, 3 to 5 hashtags.
- Instagram: at most 5 hashtags. First comment from you: a question that invites a guess.
- Cover frame: the most curious image (the object or the red warning card), not a face.

## 8. Self-check before you hand over
Score 0 to 2 each, aim for 16 of 18:
1. Line 1 makes a question. 2. One number in the first 10 seconds. 3. A mocker. 4. Calm hero. 5. Three escalations that get bigger. 6. "देखो" explanation with an everyday comparison. 7. The mocker is proven wrong. 8. Last line is the biggest reveal and nothing follows. 9. Every line passes the "say it to a friend" test.
Also confirm: sources listed, dramatised parts labelled, no dates in narration, no unsourced claim.
