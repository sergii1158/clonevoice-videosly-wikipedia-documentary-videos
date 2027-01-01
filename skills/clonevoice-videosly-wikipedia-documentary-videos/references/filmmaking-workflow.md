# Documentary filmmaking: story, coverage, continuity and the finished edit

Read this guide before planning, generating or editing a film. Use it alongside the repository's `SCRIPT_STYLE_GUIDE_EN.md`, which remains the authority for factual narration. User instructions and approvals govern the project. An approved script, voice, recording, aspect ratio and visual style remain in force during revisions.

This is an original production guide adapted to this repository, informed by the four readings listed below. It does not reproduce their tutorials or prescribe their products. Scene-driven timing, VideoExpress clips up to 10 seconds and the mixed documentary treatment reflect the user's latest production directions, not universal rules attributed to those articles.

## 1. Keep story and production instructions separate

Define the central question and the participants' goals, obstacles, decisions and consequences. Each scene must reveal something, change the situation or develop a relationship. Attractive imagery alone is not a scene's purpose.

Maintain three connected records:

| Record | Contains | Revision rule |
|---|---|---|
| Approved narration | Exact spoken text, source notes, uncertainty and dramatization notes | Do not rewrite during visual production |
| Shot list | Narration reference, timeline, visual purpose, coverage and source | Revise visuals without silently changing the story |
| Generation instructions | References, starting state, action, framing, movement and ending state | Revise only the failed production requirement |

In factual films, dramatic structure must come from supported events. Do not invent a rescue, threat, conversation or private thought to improve the arc. Apply the script guide's two-source verification and distinguish recollection from contemporary evidence.

## 2. Build coverage around what the viewer needs to see

Break a scene into complementary views: location, participant, relevant object or damage, action, reaction and consequence. Vary scale and viewpoint when this supplies new information. A close-up should clarify a detail or feeling; a wider view should establish geography or relationships.

Use a deliberate combination of:

- Moving archival material for period context and observable action.
- Verified photographs for the actual people, crews and places.
- Original geographic diagrams for movement, alternatives and distances supported by sources.
- Clearly labelled reconstructions for important unphotographed moments.
- Short text inserts for dates, uncertainty, exact quotations and source credits.

Do not default to an archive-only film, a portrait slideshow or long text cards. Choose the mix by narrative function and available cleared material; show counts and estimated screen time in the plan. Percentages are planning aids, not quotas. Do not manufacture evidence to fill a category.

Archive of another aircraft or crew is illustrative, not the recorded encounter. A wartime portrait does not become a reunion photograph when placed in a postwar chapter. Schematic maps must not imply a verified flight track; mark hypothetical alternatives as not travelled.

## 3. Plan the edit against the approved audio

Choose shot duration for the visible action, emotional beat, dialogue and information the viewer needs. In this user's **VideoExpress workflow, generated clips can run up to 10 seconds**. Use 3–5 seconds when dynamic coverage benefits from it; allow longer shots up to the available clip limit when the scene needs them. There is no mandatory 3–5-second cut interval or fixed shot count. Use actual narration duration when available.

Generation duration and final shot duration are different. Retain only the useful portion of a longer clip. Leave editing handles where practical. Do not stretch, freeze or loop weak footage merely to fill a beat. Consecutive copies of the same frame, a changed subtitle or a trivial zoom reset do not count as new coverage.

Cut when meaning, action or a reaction calls for it; do not interrupt a necessary gesture merely to meet a timer. A sourced quotation or diagram may require more reading time: simplify it or use successive explanatory views; identify any necessary exception in the plan. Check duration limits and allowances before promising a shot count.

## 4. Establish a reference and continuity record

Before generating recurring subjects, record the approved appearance of clothing, equipment, locations, vehicles and props. For historical hardware, verify the exact variant and critical geometry: engine count, nose, canopy, controls and period fittings. Carry user-supplied corrections into all later shots.

For each scene track:

- What each participant knows and what has already happened.
- Physical condition: damage, injuries, missing equipment and costume changes.
- Geography: positions, travel direction, eyelines and camera axis.
- Light, weather, time and the relationship between adjacent shots.

Use reference images and compatible end/start frames when the chosen tool supports them. An identical boundary frame does not prove continuous motion or prevent identity drift. Review the transition. For real people, use sourced photos or non-identifiable reconstruction figures under this repository's routing rules; never generate a fake evidentiary portrait.

## 5. Give each generation one manageable job

Write a shot instruction with:

`shot ID → story purpose → approved references → starting positions → one main visible action → framing/camera movement → lighting → ending position → continuity constraints → exclusions`

Make the initial reference compatible with the intended action. Describe physical behavior rather than an abstract emotion. Avoid unrelated events, conflicting camera commands and long dialogue inside one short generation. Plan speech against the actual recording; distinguish narration, an off-screen voice and an on-screen speaker. Narrated reconstructions need no invented mouth movement or dialogue.

Inspect identity, hands, object interactions, geometry and the required action. Reject a visually impressive result if it tells the wrong event. Change the specific failing instruction before another attempt; keep accepted versions and their reference IDs.

A still illustration with a digital push-in is an **illustrated reconstruction**, not generated moving footage. Label it accordingly on screen and in the publication description. Keep labels and readable text in the editorial graphics layer.

## 6. Match the workflow to the tools actually available

The existing `plan.json` scripts support the routes `wikipedia`, `card` and `videosly`. They do not implement a mixed moving-video editor. Do not add `archive`, `map` or `reconstruction` as route values and claim those scripts support them.

For a mixed film, maintain a separate `shot-list.json` beside the existing plan. Record each shot's ID, narration reference, start, duration, asset kind, source file/in-point, source/rights record, reference IDs, provenance label, continuity state and review status. The [example](../../../examples/film-shot-list.example.json) is a production manifest, **not** a Videosly API payload or a new supported `plan_check.py` schema.

Read the live service capabilities. If the current Videosly workflow assembles still pictures only, use an available authorised compositor for moving footage and describe the resulting local export accurately. Do not claim it is installed in the old editable Videosly project. Do not automatically switch to VideoExpress or any other provider because a tutorial uses it. Tutorial settings, prices and ten-second examples are not universal specifications.

## 7. Assemble, review, then finish

Build a rough sequence with the approved narration first. Check whether the visuals communicate causes, decisions and consequences before adding cosmetic transitions or grading. A representative short edit can test a new visual treatment or difficult sequence; reuse an already approved test rather than requesting approval again.

Keep narration, ambience and effects independently controllable when used. Preserve an existing approved voice recording during visual-only revisions. Keep no music as the default. Do not import an archival soundtrack or add a score incidentally; follow the host's audio and copyright rules for any requested additions.

Match exposure and color across adjacent material without disguising the distinction between archive and reconstruction. Grading cannot fix incorrect anatomy, hardware or continuity. Original photographs must not silently acquire invented detail.

Review at three levels: the individual shot, the connected scene and the complete film. Check repetitive coverage, dead intervals, speech/caption timing, readability, map labels, provenance, source credits and continuity. A contact sheet helps inspect coverage but does not replace playback. Report any listening or playback checks the session cannot perform.

Before delivery, verify the actual runtime, dimensions, aspect ratio, frame rate, decodability, shot durations and audio joins. For an unchanged copied recording, compare audio streams where practical. Preserve approved wording across service-limit splits and reconcile every part in order. Deliver the real export/project links, sources, rights notes and an accurate AI reconstruction disclosure. Publish only when explicitly requested.

## Readings and their scope

Read on 2027-01-01. These are educational articles, not verified claims that this repository has run the demonstrated tools.

1. [Script Writing for AI-Generated Films](https://aifilmsworld.com/blog/script-writing-for-ai-generated-films-how-to-write-movie-scripts/) — informed the separation of approved story, production breakdown and generation instructions, plus scene-purpose review.
2. [VideoExpress 3.5 Step-by-Step Tutorial](https://aifilmsworld.com/blog/how-to-make-a-movie-with-ai-using-videoexpress-3-5-complete-step-by-step-tutorial/) — informed reference-first preparation, bounded action, planned ending frames and selective clip review. Its product-specific settings are not adopted as defaults.
3. [AI Filmmaking Workflow: From Screenplay to Finished Film](https://aifilmsworld.com/blog/ai-filmmaking-workflow-from-screenplay-to-finished-film/) — informed purposeful coverage, visual/spatial/temporal continuity, sound separation and review at shot, scene and film levels.
4. [How to Make a Movie with AI](https://aifilmsworld.com/blog/how-to-make-a-movie-with-ai/) — informed reusable production references, early testing of difficult sequences, selective editing and final export review.

Fictional characters, sample dialogue and promotional examples in the articles are not historical sources, templates to copy or tested outcomes for this project. Documentary evidence, rights, approved audio, the mixed visual treatment and scene-driven timing remain project-specific requirements.
