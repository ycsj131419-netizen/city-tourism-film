# City Tourism Film — One City Name In, Finished Film Out

Trigger: the user names a city or region and wants a tourism promo film. Run the whole pipeline below autonomously and deliver a finished film. Defaults unless he says otherwise: ~49 seconds, 1920×1080, English narration with Chinese+English burned subtitles, opening big title + closing title, background music, scenery and people alternating. This skill exists because the Xinjiang film (v1–v13, 2026-11-30/12-01) taught every rule below through a rejection — follow them strictly, do not relearn them.

## 1. Research the place before writing anything

- List the place's signature scenery, named landmarks, food, crafts, music/dance, markets and modern life. Verify facts; cultural elements in frame must be real for that place (for Xinjiang it was flower hats, copper ware, naan ovens, dutar, daf, atlas silk).
- Portray the place as it is TODAY: renovated streets, modern tea houses and markets, young people in current clothes. Never default to a dilapidated 1980s/90s poverty look — the user rejected that outright ("新疆好像没那么落后吧"). Tradition lives in the architecture, crafts and clothes, presented fresh and prosperous.
- For every place NAMED in narration/subtitles/titles, find a real photo on Wikimedia Commons, open it and eyeball it yourself (search ranking misfires: a "Ping An" search once returned the wrong tower). Generate that shot from the verified photo (image-to-video), never from text alone, and never label an AI-invented building as a real landmark. Record sources in the goal's refs/SOURCES.md. (Full method: the real_landmark_video skill.)

## 2. Write narration and storyboard together

- Narration: ~8 short lines, people-centred, selling a feeling not a sight list ("Mountains make a land vast. But people make it unforgettable."). Alternate hero landscape ↔ local human close-ups. Structure each line as scenery + human beat where possible (tea, doors opening to friends, bread as fire+flour+hands, bazaar tastes, drums, caravans, horses).
- Every narration line gets at least 2 shots, 3–4 for rich lines. Every shot ≤3 seconds (aim 1.4–2.9s), one smooth continuous camera move per shot.
- Cut points land on the narration's breath pauses — EXACTLY (the user re-emphasised this on 2026-12-02: "台词和切镜一定要卡准了"): record the voice first, measure every pause with silencedetect, cut at pause midpoints, never mid-word. On the final file, verify every narration line's measured onset against its subtitle window — tolerance ≤0.05s; any drift beyond that gets fixed before delivery, not explained away. Total shots ~20–24 for 49s.
- Camera movement must feel premium and varied, NOT a film of lateral pans (the user, 2026-12-02: "镜头不要是净平移，要多一点穿越机那种高级质感的运镜"). One smooth continuous move per shot still holds, but vary the move TYPES across the film: FPV-style fly-throughs (through a gate, down a street, over a ridge line, across a lake toward the shore), forward push-ins, pull-back reveals, slow orbits, crane rises, tracking alongside the subject. A plain left-right pan is the exception, not the default — at most a couple per film. For photo-based shots, approximate the fly-through feel with eased forward dolly/scale moves and layered parallax instead of flat pans wherever the photo allows it; specify the FPV/fly-through move explicitly in generated-video prompts.
- Shot COMBINATIONS are a craft of their own, not a pile of good singles (the user, 2026-12-02: "切镜的时候，镜头组合一定要运用好"). Design each narration line's shots as a sequence with a logic: establish (wide) → approach (medium) → detail/reaction (close-up), or detail first as a hook → reveal wide. Keep screen direction and movement momentum continuous across a cut (an FPV push should land in a shot that keeps the forward energy; don't cut a leftward move into a rightward one without a neutral shot between). Use match-on-action where the material allows (a hand lifting incense → smoke rising wide). Alternate scenery and people on the beat, build each section to its strongest shot, and let the section's last shot be its widest or most emotional — never end a section on a leftover detail. In the pre-delivery audit, judge adjacent pairs AS TRANSITIONS (does this cut flow, clash productively, or jar by accident?), not only as still frames.
- HARD RULE (the expensive lesson): adjacent shots must differ in SUBJECT, ANGLE and SHOT SCALE. Cutting one source clip into several portions does NOT make several shots. The same person may hold at most one hero shot per section; a section may not circle one face/scene (the user caught: three Kashgar cuts all the same old man, three dance cuts all the same dancer/framing, four caravan cuts all the same aerial side view, the Sayram finale cut from one photo pan). Build variety into the shot list itself: wide → hands/detail close-up → different person → opposite angle.

## 3. Generate the shots

- Landscape shots of named places: image-to-video from the verified real photos. Generic scenery may be generated, but must stay fact-true and match the real look.
- Opening shots are the exception the user granted on Wutai (v5): a real-photo opening can look flat and cheap next to the rest. For the OPENING (and other pure-scenery establishing shots that name no specific landmark), an AI-DESIGNED epic still is allowed and often better — god rays, cloud sea, layered ridges, a generic temple town in the valley, generated via the user's API pool (gpt-image-2) and animated image-to-video, in the same premium look as his covers. Landmark hero shots later in the film stay photo-anchored regardless. If a designed landscape happens to include a small generic pagoda/temple as scenery, disclose that in the delivery note.
- Human shots: text-to-video, prefer medium/wide, side, back and hands framings for reliability; faces/hands get frame-checked at several timestamps (consistency, finger count, no melting). No readable text, signage, price tags or logos anywhere in frame — garbled text means regenerate or reframe.
- One generation channel per project consistency; keep every source clip and build script in the goal's hidden_files/work/.

## 4. Voice — natural only, never processed

- English: Microsoft Edge TTS via ~/workspace/tools/zh-tts/edge_ws.py, voice en-GB-RyanNeural (British documentary warm male, chosen by audition over Christopher/Eric/Brian). Chinese narration: Edge TTS zh-CN voices only (never the video generator's built-in Chinese voice, never Muse built-in TTS for Chinese video narration).
- ZERO processing: no pitch-shift, no reverb, no EQ thickening, no compression chains — the v3 pitch×0.90 + reverb chain produced a trembling "weird voice" and was rejected. Only rate may move (0% to −5%) to fit time slots. (`--rate` with a negative value must be written `--rate=-3%`.)
- Record line by line; verify each line's duration and volume after recording.

## 5. Music — Suno or Gemini, the user chooses; never Muse's own music tools

- Do NOT compose the score with Muse's built-in music generation. The score must come from Suno or from Gemini (Lyria) — ask the user which one to use for this film and follow their choice; do not silently default. (the user set this rule on 2026-12-02: "能用suno就用suno，能用Gemini就用Gemini，让用户去做选择。")
- Suno (when chosen): generate the instrumental track on the user's account with a cinematic travel-documentary prompt (local ethnic colour, gentle opening → rising middle → peak → resolve, no vocals). If the download works, use it. Suno's free download quota was exhausted (0 since 2026-11-27) and downloads hit a paywall — NEVER pay, subscribe or start a trial; if the download is blocked, tell the user plainly and offer to switch to Gemini instead.
- Gemini (when chosen): use Create music (Lyria) in the user's own Chrome (their Google AI Pro account) with the same style of prompt. Have the user download the MP3 (track ⋮ → Download track → Audio only) and send the file into the chat — reading the download back off their PC does not work.
- Edit whichever track arrives to the film's arc (gentle under opening/city, peak under the grand scenery, resolve under the closing title); splice at narration-section boundaries on the beat grid with 1.5–2s equal-power crossfades.
- Mix documentary-style: duck music ~11 dB under narration via envelope automation (attack ~120ms / release ~550ms), swell in gaps and the final seconds, master −15.5 LUFS, true peak ≤ −1.2 dBFS. Narration + music only, no sound effects (the user removed them: "音效太假").

## 6. Colour grade — unified, applied before text

- Never ship the sources' raw mixed colours: photos from different cameras/seasons side by side read as cheap (the user rejected Wutai v4 for exactly this: "档次很低"). Apply ONE unified premium grade to the whole picture — clean cinematic family: teal-leaning shadows, warm highlights, lifted saturation and clarity (starting chain: eq=contrast=1.07:saturation=1.12, colorbalance bs=0.05:bm=0.02:rh=0.04:gh=0.01:bh=-0.04, curves='0/0.02 0.5/0.51 1/0.99', vibrance≈0.2).
- Grade the picture FIRST, burn titles/subtitles AFTER, so text stays pure white. Shots from an off-season source (e.g. winter-brown among summer greens) get one extra gentle nudge toward the film's palette — coherent, never faked into another season. Check skin tones on graded frames before the full build.

## 7. Titles and assembly

- Opening title over the first scenery shot: big elegant city name (calligraphy/serif) + romanised name letterspaced + one subtitle line capturing the city's essence; fade in ~0.3s, full by ~1.3s, out by ~4.5s, positioned to never cover the burned subtitles. Closing title lockup over the final shot, landing with the music's resolve.
- Subtitle spec for phone viewing (settled over Wutai v1→v4, the user rejected v1 too small, v2 outline too heavy and block too low, v3 shadow too weak on bright frames): at 1920×1080 — Chinese 60px, English 42px (longest line must fit one line), outline THIN and light (2px dark grey ~70% opacity — never a thick opaque black edge), shadow 4px at ~65% opacity to carry legibility on bright/busy frames, MarginV ~100px (block floats clearly above the bottom edge). Measure rendered glyph height on frames, not nominal sizes (an ASS 46px style rendered only ~28px of ink). Audit subtitle frames yourself against the brightest and busiest backgrounds in the film before delivery.
- Build in SEGMENTS and concat (a single-pass full re-encode of a ~49s film gets killed; segmented builds survive). Keep frame counts exact; when replacing a shot, measure boundaries by frame differencing on the current version, not by nominal seconds.
- Audio assembly: place lines sample-accurately on a silent canvas. NEVER mux narration with adelay+amix — that once produced a corrupt audio stream (8 packets, garbage timestamps) and a silent delivered film.

## 8. Mandatory self-audit before delivery — no exceptions

Do not deliver until YOU (the main agent, not a subagent's word) have done all of this on the FINAL file:

- Extract a mid-frame of EVERY shot and view them side by side yourself. Judge subject/angle/scale from the frames, never from build-script labels or a subagent's audit table. Any adjacent pair repeating subject+angle = defect: replace the shot before delivery. (This rule exists because three "all checked" reports in a row were wrong and the user caught each one.)
- Check every face and hand in human shots; check colour continuity between neighbouring shots (one purple-sky shot once clashed with its golden neighbours — grade the odd segment to match).
- Check the audio ON THE FINAL FILE: ffprobe (start_time ≈ 0, thousands of packets, duration ≈ runtime), volumedetect/ebur128 in range, all narration line starts within 0.05s of their subtitles. Verifying intermediates does not count — the v6 silent-film failure came from trusting them.
- Check title frames (full title visible ~2s, gone ~5s, closing lockup clean) and every splice for black/ghost frames.
- Report measured numbers with the delivery, and describe honestly any remaining flaw you know about.

## 9. Covers and prompt handouts (when the user asks)

- Covers: generate through the user's own API pool (gpt2api/gpt-image-2 on his Uberspace — he will say "用API出图"; never silently use the built-in image tool when he asked for API). Two ratios (16:9 = 1536×864, 4:3 = 1344×1008). Typography must be refined — thin serif, pure white, generous spacing; NO gold-glow heavy brush calligraphy (rejected as ugly). If the user supplies his own cover prompts, use them VERBATIM, unedited.
- The pool's CHAT models are broken (they echo the input instead of answering, found 2026-12-01) — do not promise "let GPT design it" via the pool; if he wants an AI to design, use Gemini in his Chrome or say the channel is down.
- When the user asks for "the prompts", he wants HIS brief instructions kept short, the storyboard detailed, everything merged into ONE copyable paragraph/block — not a scattered document, not my production internals, and NEVER his name, account names or email in a shareable prompt.
