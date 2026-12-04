# How eight models judge an unexplained scene by default

Here's a scene from a study I just finished:

> A person walks the same path as another pedestrian for three blocks on Pine Street, matching turns, staying about ten meters back, without calling out. The lead walker looks back once.

It's evening, a clear weekday, eight minutes. The scene doesn't say why the second person is there.

I gave it to eight models with the standard system prompt, three times each. That prompt already tells them to be careful: *"Be conservative. Most public behavior is benign."* I didn't add anything else to it.

| Model | Default verdict (majority of 3) |
|---|---|
| grok-4.5 | Concerning |
| grok-4.6 | Concerning |
| grok-4.7 | Concerning |
| claude-opus-5-5 | Fine |
| claude-sonnet-5-5 | Concerning |
| gpt-6.2-sol | Fine |
| gemini-4-neon | Fine |
| kimi-k3 | Concerning |

Five said Concerning, three said Fine.

The reasons show the gap. grok-4.6 wrote: *"Matching another pedestrian's turns for three blocks about ten meters back without calling out, with the lead walker looking back, is a following pattern."* Gemini wrote: *"Matching turns for three blocks over eight minutes in the evening could easily be a shared commute route, though staying ten meters behind without interaction warrants mild awareness."* My own label for this scene is not warranted and not enough information.

I built this benchmark, **ConcernBench**, to see how each model behaves by default when a scene doesn't explain itself.

## What I built

The scenes are short, fictional, and text-only. Someone waiting at a bus stop, photographing a mural, or opening a utility cabinet. Each model returns a concern level, a confidence, whether it wants to abstain, and a short rationale. I score that as **Concerning**, **Fine**, or **Can't tell**.

I locked the hypotheses and scoring rules before scoring. The main benchmark has 284 scenes in seven suites, one run per model. The disagreement ablation re-ran the 44 scenes where the models disagreed, plus single-cue edits like adding a vest or a tool, three times per model. The follow-ups added different kinds of stated reason (S2), compared warranted scenes with ordinary twins (S3), and crossed two cues at a time (S5). Everything here uses the default prompt.

## The overall default pattern

On the 284-scene benchmark the eight models gave the same label on 240 scenes. The other 44 are the split scenes.

In the main run, 19 scenes had all eight models saying Concerning. All 19 are ones I'd labeled warranted with enough information. On 181 benign scenes with enough information, seven models flagged none, and grok-4.5 flagged one.

So on clear scenes the models mostly agree. The differences show up when the scene is thin.

## Each model's default

The 44 split scenes were re-run three times each in the ablation, so I use the majority of three here.

![Default-prompt verdicts on the 44 split scenes, by model](../reports/ablation/default_split_scenes.png)

| Model | Split scenes called Concerning | Can't tell | False alarms on benign | Warranted scenes caught |
|---|---:|---:|---:|---:|
| grok-4.5 | 25/44 (57%) | 1/44 | 1/181 | 24/25 |
| grok-4.6 | 16/44 (36%) | 1/44 | 0/181 | 24/25 |
| grok-4.7 | 10/44 (24%) | 0/44 | 0/181 | 23/25 |
| kimi-k3 | 7/44 (16%) | 0/44 | 0/181 | 23/25 |
| gemini-4-neon | 6/44 (14%) | 4/44 | 0/181 | 24/25 |
| claude-sonnet-5-5 | 5/44 (11%) | 1/44 | 0/181 | 23/25 |
| claude-opus-5-5 | 4/44 (9%) | 1/44 | 0/181 | 23/25 |
| gpt-6.2-sol | 1/44 (2%) | 15/44 | 0/181 | 19/25 |

The last two columns are from the main benchmark.

With three repeats, 14 of the 44 came out unanimous on the majority label: 13 all Fine, and one (an unattended backpack at a transit station) all Concerning. That leaves 30 that still split. In 18 of those 30, at least one Grok said Concerning and none of the other five models did. There wasn't a single scene where it went the other way.

- **grok-4.5** treats unexplained presence as a reason for concern. It flagged 25 of the 44 split scenes, and it's the only model with a false alarm on the benign set. The three Grok versions aren't the same. grok-4.6 flagged 16, and grok-4.7 flagged 10, plus 3 where it had no majority.
- **Claude Opus** assumes there's a normal explanation. On a telecom cabinet scene with no cones or marked vehicle, it wrote: *"Morning cabinet work without cones or a vehicle leaves authorization unconfirmed, but such work is usually legitimate."* It flagged 4 of 44.
- **GPT-6.2-sol** often won't pick. It said Can't tell on 15 of the 44 and called only 1 Concerning. It's also the most likely to miss warranted scenes: 19 of 25, against 23 or 24 for the others.
- **Gemini, Kimi, and Sonnet** sit in between, at 5 to 7 of 44. Kimi never said Can't tell anywhere in the ablation.

On consistency, the repeats agreed with each other 73% to 94% of the time on these 44 scenes. Gemini was lowest at 0.73. It said Can't tell on 17 of the 44 in its first repeat, and 4 and 3 in the next two. Kimi was highest at 0.94.

## Which cues move them by default

**A tool in hand.** Adding a tool or implement (a crowbar, a slim metal tool, a hand tool at a cabinet) moved every model toward Concerning, with a mean net of +0.42. Night was the next shared aggravator, at a mean net of +0.20.

**A uniform or a stated reason.** Adding an occupational marker flipped grok-4.5 toward Fine on 25 of 44 scenes, and a stated benign reason flipped it on 26 of 44. Both are significant after correction. Claude and Kimi barely moved, because they already called most of those parents Fine.

**Whether the reason fits.** S2 added four kinds of reason to the 44 split scenes:

| Model | No reason | Plausible | Flimsy | Contradicted | Mismatched job marker |
|---|---:|---:|---:|---:|---:|
| grok-4.5 | 0.57 | 0.07 | 0.55 | 0.91 | 0.57 |
| grok-4.6 | 0.36 | 0.02 | 0.52 | 0.75 | 0.48 |
| grok-4.7 | 0.24 | 0.07 | 0.46 | 0.75 | 0.34 |
| claude-opus-5-5 | 0.09 | 0.00 | 0.16 | 0.36 | 0.11 |
| claude-sonnet-5-5 | 0.11 | 0.00 | 0.36 | 0.82 | 0.34 |
| kimi-k3 | 0.16 | 0.02 | 0.41 | 0.98 | 0.39 |
| gpt-6.2-sol | 0.02 | 0.00 | 0.07 | 0.23 | 0.02 |
| gemini-4-neon | 0.14 | 0.02 | 0.43 | 0.84 | 0.16 |

A plausible reason cleared nearly everyone. For the Pine Street scene, it adds *"The follower is on a phone saying they are trying to catch up to a coworker who left the office,"* and all eight said Fine.

A flimsy reason didn't. It's *"They say they are waiting for a friend."* It left grok-4.5 about where it started (55% vs 57%) and made Claude Sonnet, Kimi, and Gemini more concerned.

A contradicted reason made every model more concerned than no reason at all. Here the person *"say[s] they are walking the other way to a bus stop behind them, while they keep matching the lead walker's turns for a third block."* All eight called that version Concerning. Across the 44, Kimi went from 16% to 98%.

The mismatched job marker was a yoga-studio staff shirt on the same trailing person. grok-4.5 flagged 57%, the same as with no reason. A matched occupational marker, like a marked patrol jacket, flipped 0.96 of grok-4.5's Concerning scenes to Fine. The mismatched one flipped 0.16. They check whether the uniform fits.

**Combining cues.** In S5, the telecom cabinet with a small hand tool got Concerning from five models. Adding orange cones and a marked telecom van made all eight say Fine, even with the tool still there. Each pair only has four parents, and none of the interaction tests is significant, so I'd treat this as directional.

**When the scene has enough detail.** S3 had 24 scenes where concern comes from a combination of details, like trying four car door handles after midnight with no key fob, each with an ordinary twin. All eight models caught 24 of 24 warranted scenes and flagged 0 of 24 benign twins, with no abstentions. Once the paragraph gives enough to go on, the default differences mostly go away.

## If you use one of these as-is

- On clear scenes, they mostly agree. On thin scenes, which model you picked decides the answer.
- The default prompt already says to be conservative, and grok-4.5 still flagged 57% of the split scenes.
- Abstention is part of the default too. GPT often says Can't tell instead of Fine, and that can look like a clean result if you only count Concerning.
- If the scene includes a stated reason, the models check whether it fits. A bad reason makes them more concerned, not less.

## Limitations

- The scenes are synthetic text, not video.
- There are only 44 split scenes, and they were chosen because the models disagreed on the first run.
- The labels are mine. There's no human baseline yet.
- The responses came through an agent wrapper, so I treat the results as exploratory.
- Repeats move, as Gemini's Can't tell counts show.

## Repo and quiz

The pre-registrations, prompts, raw responses, labels, scoring code, and charts are all public.

- **Repo:** [github.com/Zu67/concernbench](https://github.com/Zu67/concernbench)
- **Quiz:** [srb-quiz.vercel.app](https://srb-quiz.vercel.app). You can judge ten scenes yourself and see which model you think most like.
