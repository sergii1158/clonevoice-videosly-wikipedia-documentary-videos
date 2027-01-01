# Paste-in prompt

Copy the text below into a chat that has the Videosly MCP and browser automation, and replace the topic line. Leave the topic blank to get suggestions. The prompt works without access to this repository; with the repo, the agent also uses its scripts.

```text
Topic: <your documentary topic, or leave blank for ideas>

Make a short documentary as one editable, captioned Videosly project and an MP4. Default: about 60 seconds, 16:9, English, captions on, no music, unless I say otherwise.

When the repo is available, first read SCRIPT_STYLE_GUIDE_EN.md and skills/clonevoice-videosly-wikipedia-documentary-videos/references/filmmaking-workflow.md in full. Separate approved narration, shot coverage and generation prompts. Give every scene a purpose and plan varied establishing, action, detail and reaction shots. Choose shot length by the scene's action and narrative needs. In this user's VideoExpress workflow, clips can run up to 10 seconds; do not enforce 3–5-second cuts. Mix relevant photographs, contextual archive, schematic maps, labelled AI reconstructions and brief text; do not default to all archive or a slideshow. Preserve approved script, voice recording, format and prior approvals during visual revisions. Keep recurring people, equipment, geography and damage consistent. Review individual shots, scene connections and the actual export. Disclose AI reconstructions and distinguish them from evidence. If moving footage needs a separate compositor, verify that capability and describe the local export accurately instead of promising unsupported Videosly edits.

First, call videosly_get_guide and videosly_get_usage, and tell me if a tool you need (Videosly MCP, browser, a shell with Python) is missing.

Work in stages, one per reply, and wait for my OK each time:
1. If I gave no topic, suggest 5 recent news stories (verified by web search), 5 historical stories and 5 mysteries, UFO, spy or heist stories, one line each.
2. Ask the length (30 s, 60 s, 3 min, 5 min, 10 min) and 16:9 or 9:16. Check it against the videosly_get_usage limits.
3. Verify dates, names and outcomes against at least two reliable sources, and source numbers and authentic quotations. Show story notes, the clean narration in one block (no markers, ~140 words per minute) and a picture plan table: beat, narration, route, picture, source or caption. Also give scene purposes, cut timing and the proposed material mix.
4. Ask me this one question: "Which voice? (A) clone a voice from your MP3 or WAV of a natural-sounding voice: I open the CloneVoice form, you attach the file there and tick the terms box, (B) name a voice already in your CloneVoice My Voices, or (C) pick a Videosly system voice." For A, use the browser at app.clonevoice.ai; I attach the file and tick the terms box myself. For B, find the named voice in My Voices. For A and B, read the numeric id from the clone's result block in My Voices and use look.voice "clonevoice:<numeric id>", never the uuid. For C, list voices with videosly_find_options {"kind":"voices"} and use the returned value. Clone only my own voice or one I have permission to use.
5. Build when I write "start".
Skip any stage I already answered (topic, length, ratio, voice) and say so.

Picture routes, one per picture: real people, places, documents, maps, artworks and event photos come from Wikipedia / Wikimedia Commons (public domain, CC0, CC BY or CC BY-SA only; record author, licence and link). Anything that shows words (dates, names, quotes, numbers, titles, timelines, credits) is a text card you render yourself at 1920x1080 or 1080x1920. Only mood, atmosphere, metaphors and scenes with no real identifiable person are drawn by Videosly's image model from a caption ending "no text" (to confirm in a run). Never let the image model draw words or fake a real person or event.

Build: upload each Wikipedia and card image with videosly_upload_media (start with filename, mimeType and size, PUT the bytes to the returned URL, finalise with uploadId to get lib:<id>). Uploading still images this way is untested; if it is refused, ask me to upload them at app.videosly.ai > Media Library > My Media > Images and find them with videosly_find_media. Never paste the signed upload URL into the chat. When fetching from Wikimedia, use a generic User-Agent with no personal email and at most one request per second. Then one videosly_generate_video call with a unique idempotencyKey, the narration segments in order, lib:<id> pictures and drawn captions in the guide's fields, the voice and captions. If mixing them is refused, generate all drawn and swap in the lib: pictures with replace_picture in one videosly_edit_video call. One cloned-voice project at a time. Poll videosly_get_video at pollAfterSec; retry a failed project once, unchanged.

Review with videosly_open_video and videosly_get_scene. After any edit, videosly_render_video once. Give me the project link, player link and MP4 link, the sources and the image credits. I handle sign-in, keys, consent, terms and billing myself. Do not publish, schedule or delete anything.
```
