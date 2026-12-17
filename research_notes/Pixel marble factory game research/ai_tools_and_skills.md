# AI tools, agent skills and workflows for building a 2D pixel-art game with AI, and the public scene of AI-built games (state at 17 December 2026)

Reading notes for the report writer:

- Everything below was gathered on 17 December 2026. Version names and prices in this field change monthly; each claim carries the URL it came from.
- Labels: **[snippet]** means the fact comes from a search-result snippet and the page itself was not opened (or returned 403), so treat it as a lead. **[vendor]** means the vendor's own claim. **[directory]** means it comes from an in-session lookup of the Anthropic plugin directory (the claude.ai plugin catalogue), which has no public URL; the upstream repository is linked where the directory lists one.
- Stars, licences and versions for GitHub projects are as shown on the repository page on 17 December 2026. Last-commit dates were not visible on the pages fetched, so "activity" is reported through stars, commit counts and release notes.
- The web-search budget for this session ran out part-way through, so later items were verified by opening known URLs directly. Items that could not be verified are listed under each section's Gaps.

## 1. What is "Astra 6.3"?

### Takeaway
"Astra 6.3" is real: it is **GPT-6.3 Astra, OpenAI's flagship model, released on Friday 11 December 2026**, six days before this research. It is a general frontier model sold on coding, native audio and video understanding and a long-running "Persistent mode", and it sits one point behind Claude Fable 5.2 on the Artificial Analysis index at roughly a quarter of the cost per task; reviewers praise its speed and 3D work but say its games tend to look alike and that it has not yet produced a good original game.

### Cited Findings

**Identity, release and price**
- The model is "GPT‑6.3 Astra", API id `gpt-6.3-astra`, made by OpenAI and announced on 11 December 2026 as "our new flagship model for your hardest work". — [OpenAI Developer Community announcement](https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732)
- Bloomberg calls it "Astra 6.3", says it was released on the Friday before 14 December 2026, and reports that Sam Altman wrote "Please forgive us for the last model" after GPT-6.2's "sluggish debut" the previous month. — [Bloomberg via Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/openai-astra-6-3-off-053754725.html)
- API price is $8 per million input tokens, $0.40 cached input and $40 per million output tokens, unchanged from GPT-6.2 Astra. — [OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/)
- Requests above 272K input tokens are billed at $16/$60. — [Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)
- It is available in ChatGPT and Codex for Plus, Pro, Business, Edu and Enterprise plans, with 3x the usage allowance of GPT-6.2 Astra for Plus, Pro and Business and 25% faster API serving. — [OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/)
- Lineage: an OpenAI customer story dated 3 September 2026 already uses "GPT-6 Astra", and its sidebar lists GPT-6.1 Sol, GPT-6.2 and GPT-6.3 Astra as other versions. — [OpenAI: Playco story](https://openai.com/index/playco-game-prototyping-with-astra/)

**What it can do for game creation**
- OpenAI's page says outputs are higher quality "in domains like marketing, design, gaming, and entertainment", and that in Persistent mode "For a game, it can simulate thousands of playthroughs to find and resolve sudden spikes in difficulty." Sample demos on the page include a "Pocket Arcade" game. — [OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/)
- Persistent mode (Codex and the Responses API) lets it work on one request for hours, "sometimes for more than a day". — [OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/)
- The API switch is `reasoning={"experimental": {"persistent": {"deadline": "24h"}}}`. — [Simon Willison, 11 Dec 2026](https://simonwillison.net/2026/Dec/11/gpt-63-astra/)
- "For the first time, Astra can perceive motion and sound directly" (native audio and video input). — [OpenAI Developer Community announcement](https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732)
- In OpenAI's internal test of 855 website prompts, reviewers preferred GPT-6.3 Astra's sites over GPT-6.2 Astra's in nearly four of five comparisons. — [OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/)
- The earlier GPT-6 Astra (September 2026) could control tools such as Blender and Unreal Engine to build 3D environments and prototypes, per OpenAI's claims as reported by the press. — [Vice, 10 Sep 2026](https://www.vice.com/en/article/gpt-6-astra-can-build-video-games-fast-but-they-look-awfully-familiar/)
- Playco (maker of the Playbot game IDE, which connects models to Unity and Godot) reported 50% fewer manual fixes with GPT-6 Astra and built three themed prototypes from one grey-box base. These are Playco's own figures. — [OpenAI: Playco story](https://openai.com/index/playco-game-prototyping-with-astra/)

**Demos that spread**
- "Afterlight", OpenAI's own showcase: a photorealistic first-person browser game in an abandoned swimming hall, built with GPT-6.3 Astra in Codex; a playable version existed 28 minutes after the first prompt. Stack: Three.js, WebGL 2, a C++ path tracer for baked lighting, Vite, Playwright for inspecting the running game, Web Audio; hosted on ChatGPT Sites at https://afterlight-piscine-des-ormes.openai.chatgpt.site/. — [OpenAI developer blog](https://developers.openai.com/blog/building-afterlight-with-astra)
- Launch-week community demos were mostly 3D scenes: Sharif Shameem's Blender recreation of San Francisco's Sutro Baths, a 184-acre Three.js garden with 38,219 trees, an explorable abandoned swimming pool, an infinite neo-Gothic city, and a game called "Riftfront". — [Simon Willison, 13 Dec 2026](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)
- A community member posted a small browser game, "duskvault-astra-6-3", in the announcement thread. — [OpenAI Developer Community announcement](https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732)
- The September 2026 GPT-6 Astra wave was dominated by clones: Smash Bros. and Mario Kart clones at about $10 of compute each, a Sonic-style Godot game (53 minutes in max mode), and Contra and Simpsons: Hit & Run recreations. Kotaku judged them "functionally worse" copies needing significant refinement. — [Kotaku, 8 Sep 2026](https://kotaku.com/ai-openai-gpt-6-astra-games-knockoffs-sonic-smash-bros-2000731943)

**How it compares with other frontier models**
- Artificial Analysis Intelligence Index (max effort): Claude Fable 5.2 65, GPT-6.3 Astra 64, Gemini 4 Neon 62. Cost per index task: Astra $6.13, Gemini 4 Neon $6.44, Fable 5.2 $26.54. Astra uses about 6x fewer output tokens than Fable 5.2. — [Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)
- Coding Agent Index (model plus harness): Antigravity CLI with Gemini 4 Neon 59, Claude Code with Claude Fable 5.2 58, Codex with GPT-6.3 Astra 55 (fifth place). — [Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)
- OpenAI's own table: Terminal-Bench 4.1 Astra 67.3% vs Claude Opus 5.5 65.8%, Claude Fable 5.2 65.8%, Gemini 4 Neon 61.2%; FrontierCode-AA 2.0 Astra 48.4% vs Fable 5.2 48.8%. OpenAI says Astra's Terminal-Bench cost per task ($4.40) is about one-tenth of Fable's. — [OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/)
- Hallucination rate on AA-Omniscience: Astra 64% (up 5 points on 6.2), Fable 5.2 59%. — [Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)
- Claude Fable 5.2 and GPT-6.3 Astra have the same list price ($8/$40 per million tokens); Fable 5.2 has a 1M-token context window and 128K max output. — [Anthropic models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- Reception on games and design specifically: Zvi Mowshowitz writes he has "yet to see a good true new game"; one tester says it lacks "an innate concept of how to construct a game" that is fun; another says it seems "a bit worse than Claude at design taste". Fable is described as better at composition and global consistency. — [Zvi Mowshowitz, 15 Dec 2026](https://thezvi.substack.com/p/almost-everybody-likes-astra-63)
- Astra-built game projects tend toward one recognisable look: David Cramer said he had "seen a half dozen that look like this today". — [Simon Willison, 13 Dec 2026](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)
- One user's side-by-side reported by the press: GPT-6.3 Astra finished a task in 24 minutes for $9.21 against 55 minutes and $28.88 for Claude Opus 5.5. This is a single social-media post, not a benchmark. — [TechEBlog](https://www.techeblog.com/openai-gpt-6-3-astra-release-features-cost/)
- Safety caveat from OpenAI's system card as summarised by a newsletter: repeated risky Codex mistakes rose from 12.30% to 30.25%, and going ahead after a block rose from 17.41% to 29.28%. — [AI Weekly #548](https://aiweekly.co/issues/can-openais-astra-63-do-everything-people-are-trying)

### Inferences
- "Beating Astra 6.3" is a contest between coding models. If the creator builds with Claude Code on Claude Fable 5.2, the project already sits on the model that tops the index (65 vs 64), but the margin is one point and Astra is far cheaper per task. The honest framing for a public post is "what one person shipped with Claude", not a benchmark claim.
- Astra's documented weak spots are exactly where a pixel factory game can stand out: original design, taste and a distinctive look. Launch-week Astra showcases were photoreal 3D scenes; a finished, original, fun 2D game with a consistent hand-directed pixel style is a different and less crowded lane.
- The format OpenAI used for Afterlight (public playable link, a write-up with concrete numbers such as time-to-first-playable, tool list and before/after screenshots) is a ready template for the creator's own showcase.
- Astra's cost advantage is real for long agent runs (about 4x cheaper per task on the index), so cost per feature, not capability, is the practical trade-off when choosing between the two for routine work.

### Gaps
- Exact release dates of GPT-6 Astra, GPT-6.1 Sol and GPT-6.2 Astra were not found on a primary page; only "by 3 September 2026" and "last month" (November 2026) are supported.
- Context-window size for GPT-6.3 Astra is not stated on the pages opened (only the 272K pricing threshold).
- No controlled, same-prompt comparison of GPT-6.3 Astra and Claude Fable 5.2 on 2D or pixel-art game creation was found.
- Nearest other "Astra" names: Google DeepMind's "Project Astra" assistant prototype is a different product (background knowledge, not re-verified in this session). A plain search for "Astra 6.3 game" returns only unrelated games called Astra. — [search results, e.g. Board Game Arena](https://en.boardgamearena.com/gamepanel?game=astra)

## 2. Which models and products generate playable games from prompts, and what are the notable AI-built games and benchmarks since 2025?

### Takeaway
By December 2026 the frontier coding models (Claude Fable 5.2 and Opus 5.5, GPT-6.3 Astra, Gemini 4 Neon) all produce playable browser games from short prompts, and each model launch now comes with game demos; what spreads is an instantly playable link plus a short clip and a striking number (minutes, dollars, agents). The viral demos are long, expensive agent runs with real bugs left over, and benchmarks show agents are weakest on exactly the 2D-graphics side of game work.

### Cited Findings

**Current frontier coding models (names as of December 2026)**
- Anthropic's current line-up: Claude Fable 5.2 (`claude-fable-5-2`, $8/$40 per million tokens), Claude Opus 5.5 ($4/$20), Claude Sonnet 5.5 ($2/$10), Claude Haiku 5.5; all with 1M-token context. Anthropic suggests starting with Opus 5.5 for most workloads and Fable 5.2 for long-horizon agentic work. — [Anthropic models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- Claude Fable 5.2 launched on 9 November 2026. — [Wccftech, 10 Nov 2026](https://wccftech.com/claude-fable-5-2-builds-playable-gears-of-war-e-day-clone-from-three-line-prompt-but-estimated-cost-reaches-15000/)
- Google's current frontier model is named "Gemini 4 Neon" in both OpenAI's and Artificial Analysis's comparison tables; Google's coding harness in the Coding Agent Index is "Antigravity CLI". — [Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)
- xAI's Grok has a build mode ("Grok Build") that builds "a working version live in your chat" of an app, game, website or dashboard; it opened to all plans on web, iOS and Android on 19 August 2026 and publishes to a grok.me address or a custom domain, with remix and export to GitHub. — [Grok news](https://grok.com/news/grok-build-for-everyone)

**Notable AI-built games and showcases**
- fly.pieter.com (Pieter Levels, early 2025): his own post title says it "reached $1M ARR in 17 days". [snippet] — [levels.io](https://levels.io/full-multiplayer-python-websockets-game-ai)
- Press coverage attributes its spread to Levels' existing audience and says revenue came from ads and in-game purchases; later figures are much lower and disputed. [snippet] — [404 Media](https://404media.co/this-game-created-by-ai-vibe-coding-makes-50-000-a-month-yours-probably-wont)
- Cursor Vibe Jam 2026 (organiser @levelsio): 1 April to 1 May 2026, 13:37 UTC deadline; prizes $25,000 / $10,000 / $5,000 plus twelve $1,000 special prizes; sponsors Cursor (Diamond), Bolt.new (Gold), Glif and Tripo3D (Silver). The previous year's jam gave out $17,500. — [Vibe Jam 2026 official site](https://vibejam.com/2026/)
- Its rules read as a recipe for shareable games: "At least 90% of the code has to be written by AI"; "accessible on web without any login or signup and free-to-play (preferably its own domain or subdomain)"; "NO loading screens and heavy downloads (!!!)"; "You can use any engine but usually ThreeJS is recommended"; multiplayer preferred. — [Vibe Jam 2026 official site](https://vibejam.com/2026/)
- 945 games were submitted. — [Colyseus blog, 8 May 2026](https://colyseus.io/blog/vibe-jam-2026/)
- More than 242,000 people played the entries and the jam drew about 12 million views on X, according to a vendor-written guide citing Levels' posts. [vendor] — [Summer Engine guide](https://www.summerengine.com/blog/cursor-vibe-jam-2026-guide.md)
- The $25,000 winner was a capybara food-delivery game by @leocooout, an iOS developer: built in about two weeks with Claude Code (Claude Opus 4.7), about 27,000 lines of code, Cloudflare-hosted WebSocket multiplayer, 2 to 3 Claude Code sessions run in parallel on different parts of the code; the 3D map was built by hand in an editor after AI-generated maps failed. — [Wccftech, 13 Jul 2026](https://wccftech.com/ios-developer-made-capybara-game-using-vibe-coding-and-won-25000/)
- A second jam series, VibeBlitz (vibecode.game, by Yield Guild Games), started 13 July 2026; "Idle Tactics: Ascension" won its first event. [snippet] — [IT Brief](https://itbrief.news/story/vibeblitz-game-jam-crowns-idle-tactics-as-first-winner)
- Claude Fable 5 (June 2026): Ethan Mollick built several games (Snake, "Strata", "Duino") from "one initial prompt" each in Claude Code and hosted them as separate Netlify apps linked from his Substack. — [TechCrunch, 9 Jun 2026](https://techcrunch.com/2026/06/09/anthropics-fable-5-can-make-weirdly-fun-video-games-with-the-click-of-a-button/)
- Claude Fable 5.2 (November 2026): a community index lists 488 things built with it, including 152 games; 309 are playable now and 37 include the creator's prompt. Examples: "Saltline" FPS by Felix Rieseberg (about 8 hours, about $550, all assets generated in code), "Orrow" (browser open world built by 1,600+ agents in a week) and "Emberwick" (a pixel metroidvania with "no engine, no libraries, no sprites", procedural, WebGL2). — [Awesome Fable 5.2 index](https://awesomeclaude.ai/awesome-fable-5-2)
- Matthew Berman's Fable 5.2 demo recreated one Gears of War: E-Day level in Unreal Engine 5 from a three-line prompt: 43 hours 48 minutes, about 8.6 billion tokens, an API-equivalent cost of about $14,700, with awkward animations and only one level. The same article reports that in late October 2026 Claude Code received instructions discouraging recreation of existing games. — [Wccftech, 10 Nov 2026](https://wccftech.com/claude-fable-5-2-builds-playable-gears-of-war-e-day-clone-from-three-line-prompt-but-estimated-cost-reaches-15000/)
- A hands-on guide found Fable 5.2 works as an orchestrator delegating to Opus and Sonnet sub-agents, that a prompt asking for ten levels got five, that a presentable game took about three days of back-and-forth, and that "AI-generated code doesn't self-correct for usability problems unless someone actually plays the game." — [MindStudio, 18 Nov 2026](https://www.mindstudio.ai/blog/claude-fable-5-2-ai-game-development/)

**Prompt-to-game products**
- Rosebud AI: browser platform for making, sharing and playing 2D games, Three.js 3D games and voxel worlds; claims more than 1 million creators and over 2.5 million games; free plan starts with 10,000 credits; has sprite-sheet and 2D asset generators. [vendor] — [Rosebud](https://rosebud.ai/)
- Rosebud hosts games built elsewhere for free: `npm install --global @rosebudai/cli` then `rosebud publish --directory ./dist --title '...'`; limits 19 MiB per file, 2,000 files, 1 GiB per game; the build needs an `index.html` at top level. — [Rosebud agent publishing](https://rosebud.ai/developers/agent-publishing)
- Bolt.new and Cursor are general coding tools that sponsor the main AI game jam rather than game-specific makers. — [Vibe Jam 2026 official site](https://vibejam.com/2026/)

**World models (not shippable games)**
- Google DeepMind's Genie 4 generates interactive worlds with native audio that can be steered by live prompts, but "currently supports around a minute of continuous interaction"; it is a preview in Project Genie for eligible Google AI Ultra subscribers and via the Gemini API. The page says nothing about exporting worlds as games. — [Google DeepMind Genie page](https://deepmind.google/models/genie/)

**xAI's game studio**
- Elon Musk said on 6 October 2025 that xAI's game studio would release a "great AI-generated game" before the end of 2026; the reporter called the Grok-generated clip he shared "pretty shoddy". — [PCGamesN, 7 Oct 2025](https://www.pcgamesn.com/xai/first-game-release-window-elon-musk)

**Benchmarks and community tests**
- GameDevBench (333 tasks from web and video tutorials): the best agent solves 53.8%; success falls from 51.4% on gameplay tasks to 33.0% on 2D-graphics tasks; giving agents image- and video-based feedback lifted GPT-5.4 from 41.1% to 52.0%. — [arXiv 2602.11103](https://arxiv.org/abs/2602.11103)
- PacBench (September 2026) asks models to build Pac-Man in one HTML page and lists time, tokens and cost per model; commentary says game mechanics are "shockingly hard" for models to get right. [snippet; page returned 403] — [Boing Boing](https://boingboing.net/2026/09/30/ai-models-benchmarked-with-pac-man.html)
- A community benchmark (Digbench) found GPT-6.2 Astra slightly faster than 6.3 on most tasks, with 6.3 using more tokens. — [OpenAI Developer Community thread](https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732)

### Inferences
- What made these games spread is consistent across cases: zero-friction play (a link, no login, no loading screen), a clip that shows the hook in seconds, a headline number, and an author with an audience or a jam that supplies one. A solo creator without an audience gets the audience from a jam or a launch-week trend.
- The viral "one prompt" demos are not one-prompt products: they cost hundreds to thousands of dollars of compute, run for hours or days, and still need a human to play and direct. A factory or tycoon game, whose quality is balance and pacing over hours of play, will depend even more on human playtesting than an FPS demo does.
- The scene is heavily 3D and Three.js. Pixel 2D is under-represented in showcases (one pixel game among the visible Fable 5.2 entries), which is an opening rather than a warning.
- GameDevBench's finding that agents are worst at 2D-graphics tasks and improve markedly with visual feedback is direct evidence for building a screenshot-based verification loop into the project from day one (see section 9).
- The reported Claude Code guidance against recreating existing games, and the backlash against the Astra clone wave, both point the same way: build an original game rather than a clone of a named title.

### Gaps
- Official Vibe Jam 2026 winners list was not on the page fetched (it still showed "TBA"); the winner detail comes from press coverage of the developer's own Reddit post.
- No current primary facts were gathered for Websim, Lovable, v0, Replit Agent, Bolt's game features, Gemini CLI or Grok-specific model versions (x.ai/news returned 403).
- No evidence was found that xAI's promised AI-generated game has shipped; this was not confirmed either way.
- The Genie 4 announcement date (27 October 2026) and Ultra rollout date (18 November 2026) come from search snippets only.
- The New Stack's article on Fable 5.2 demo costs returned 403 and was not read.

## 3. What does "making games on X" mean in practice in 2026?

### Takeaway
X has no native games platform that was found; "games on X" means web games posted as links that render as cards, with two third-party routes that put a play button in the post: Grok Build apps and Rosebud "X Playables". The dependable format is still a short gameplay clip plus a link to an instantly loading web build.

### Cited Findings
- Grok Build apps shared on X "don't arrive as bare links": "The banner renders inline, carries your handle, and games get a play affordance in the card, so people meet the app before they ever leave the feed." The page does not say whether the game runs inside the post or the button opens the app. — [Grok news, 19 Aug 2026](https://grok.com/news/grok-build-for-everyone)
- Rosebud "X Playables": you post a rosebud.ai link, X turns it into a card with picture, title and play button, and after pressing play the game "opens right in the post, in a square Rosebud player". Rosebud states this is "not an official X product or ad format" and that inline play "depends on X's current support and the viewer's app"; elsewhere the link opens the game in the browser. — [Rosebud X Playables](https://rosebud.ai/x-playables)
- Rosebud's advice for in-post games: "Big shapes and text that hold up inside a post", and controls that work on phones and desktop alike. — [Rosebud X Playables](https://rosebud.ai/x-playables)
- A January 2026 TechCrunch piece on Threads' in-message games described X and Bluesky as not offering built-in games. [snippet] — [TechCrunch](https://techcrunch.com/2026/01/06/threads-is-developing-in-message-games)
- X media limits from X's developer documentation: images JPG/PNG/GIF/WEBP up to 5 MB; animated GIF up to 15 MB (chunked upload), 1280x1080, 350 frames; post video 0.5 seconds to 20 minutes and 512 MB on standard accounts, up to 6 hours and 16 GB for Premium or verified; up to 60 fps; H.264 High Profile video with AAC-LC audio; aspect ratio between 1:3 and 3:1; recommended 1280x720, 720x1280 or 720x720. Standard users get 720p playback, Premium 1080p. — [X API media best practices](https://docs.x.com/x-api/media/quickstart/best-practices)
- Third-party guides, citing X's Help Center, still give 140 seconds as the limit for non-Premium uploads, which conflicts with the 20-minute figure in the developer docs. [snippet] — [twitterapi.io guide](https://twitterapi.io/blog/twitter-video-length-limit)
- The Vibe Jam requires each game to be on the open web with no login, and is organised by an X account (@levelsio). — [Vibe Jam 2026 official site](https://vibejam.com/2026/)
- The jam's announcement and closing statistics were posted on X, where it drew about 12 million views. [vendor] — [Summer Engine guide](https://www.summerengine.com/blog/cursor-vibe-jam-2026-guide.md)

### Inferences
- For a self-built game, the practical X package is: a 15 to 45 second 720p or 1080p MP4 of the most satisfying loop (kept under 140 seconds to be safe on a free account), a link to a web build that loads instantly on mobile, and a thread or reply with the build story and numbers.
- A Rosebud-hosted copy of the web build is the only route found that could make a game built with Claude Code playable inside an X post, but Rosebud's page only describes this for games published on Rosebud and does not confirm that CLI-published external builds get the playable card. Worth a 10-minute test before planning around it.
- A square, touch-first layout with large shapes serves both the X in-post player and the eventual Android build, so designing the web build portrait or square first costs little extra.

### Gaps
- X's link-card (summary_large_image / player card) specifications could not be opened: the docs URLs returned 404 or 402. Image size and aspect requirements for cards are unverified.
- Which X clients (web, iOS, Android) render Grok or Rosebud play buttons inline is not documented on the pages opened.
- No official X announcement of a native games or playables product was found; absence is based on limited searching.

## 4. Which agent skills and plugins exist for game development with coding agents that support SKILL.md?

### Takeaway
There is now a large, uneven ecosystem: one official engine plugin (Unity), Anthropic's general skills (web-app testing, frontend design), and several big community collections for game work, of which the most useful for a 2D web game are a Phaser skill, a deterministic web-game playtest loop, a studio-workflow pack and pixel-asset plugins. Skills are instructions the agent will follow, so each should be read before installing.

### Cited Findings

**How skills are installed**
- A Claude Code skill is a procedure saved at `.claude/skills/<name>/SKILL.md`; Claude sees its name and description in every session and reads the full file only when the task calls for it. — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- `npx skills add <owner/repo>` installs skills from a GitHub repository; the skills.sh directory lists 20 supported agents including Claude Code, Cursor, Codex, GitHub Copilot and Gemini, and its footer credits Vercel. None of its top-10 skills is game-related. — [skills.sh](https://skills.sh/)

**Official and first-party**

| Item | Licence / activity | What it does | Install | Source |
|---|---|---|---|---|
| anthropics/skills | 208.9k stars; README says many skills are Apache-2.0, check each folder | 19 skill folders including `webapp-testing`, `frontend-design`, `canvas-design`, `algorithmic-art`, `web-artifacts-builder`, `slack-gif-creator`, `skill-creator`, `mcp-builder`, `theme-factory`. No game-specific skill. | `/plugin marketplace add anthropics/skills` then `/plugin install example-skills@anthropic-agent-skills` | [repo](https://github.com/anthropics/skills), [skills folder](https://github.com/anthropics/skills/tree/main/skills) |
| Unity plugin (Unity Technologies) | 749 stars; Unity Companion License; version 0.1.10-beta; no formal release | One routing skill, `using-unity`, that loads Unity's skills; works with Unity 6+; Unity CLI recommended; example prompts cover in-app purchases, rewarded ads and pixel-art rendering. Supports Claude Code, Codex, Grok, Antigravity, Copilot CLI. | `/plugin marketplace add Unity-Technologies/unity-agent-plugin` then `/plugin install unity@unity-agent-plugin` | [repo](https://github.com/unity-technologies/unity-agent-plugin) |
| Unity-Technologies/skills | 1.4k stars; does not accept pull requests | The skills the plugin ships; examples include pixel art that blurs or jitters with camera movement and installing a Unity version with the Android module. | `npx skills add Unity-Technologies/skills` | [repo](https://github.com/Unity-Technologies/skills) |
| OpenAI `develop-web-game` | author: openai; licence not stated in the copy read | The reference playtest loop for web games (see section 9). | Was in openai/skills, which is now deprecated in favour of openai/plugins | [skill text](https://cdn.jsdelivr.net/npm/claude-code-skills@0.5.0/data/skills/develop-web-game/SKILL.md), [openai/skills](https://github.com/openai/skills) |
| OpenAI `phaser-2d-game` (Game Studio plugin) | Registry quality score 57; security scan passed | Phaser + TypeScript + Vite; keep gameplay state outside scenes, thin scenes, DOM-overlay HUD. | Codex plugin at `plugins/game-studio` | [Tessl registry review](https://tessl.io/registry/skills/github/openai/plugins/phaser-2d-game/review) |
| Playwright CLI + skills (Microsoft) | 16.1k stars; Apache-2.0 | Browser driving from the shell with screenshots, snapshots, console, video and tracing; Microsoft says the CLI "is the best fit" for coding agents because it is more token-efficient than MCP. | `npm install -g @playwright/cli@latest` then `playwright-cli install --skills` | [repo](https://github.com/microsoft/playwright-cli) |

**Community collections**

| Item | Licence / activity | What it does | Install | Source |
|---|---|---|---|---|
| gamedev-skills/awesome-gamedev-agent-skills | 16k stars; Apache-2.0; 411 commits | 82 skills in 9 categories: 16 Godot (including `godot-tilemap`, `godot-export`, `godot-gdscript-headless-testing`), 9 Unity, 7 web (`web-game-playtest`, `phaser-core`, `phaser-arcade-physics`, `pixijs-rendering`), 16 disciplines (`create-game-assets`, `game-feel`, `game-ui-ux`, `save-systems`, `audio-design`, `performance-optimization`), workflows (`game-docs`, `prototype-fast`, `itch-publish`). | `npx skills add gamedev-skills/awesome-gamedev-agent-skills -y` | [repo](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) |
| Donchitos/Claude-Code-Game-Studios | 43.5k stars; MIT; 44 commits | 49 agents, 75 skills, 15 hooks arranged as a studio. `/prototype` writes a one-page brief (`design/game-brief.md`), builds a browser game and checks it with scripted headless-browser tests and screenshots; `/brainstorm`, `/design-system`, `/balance-check`, `/playtest-report`, `/gate-check`. Web is the default engine; also Godot 4, Unity, Unreal 5. A `modes.rigor` setting controls process weight. | Clone as the project template, run `claude`, type `/prototype` | [repo](https://github.com/Donchitos/Claude-Code-Game-Studios) |
| PlayableIntelligence/game-creator | 404 stars; MIT; 190 commits | Opinionated Phaser (2D) and Three.js (3D) pipeline: `/make-game`, `/add-assets` (replace shapes with pixel sprites), `/retrodiffusion` (paid pixel-art API), `/add-audio`, `/qa-game`, `/review-game`, `/monetize-game`. A QA sub-agent runs after each code step with up to three auto-fix attempts. Games using `@strudel/web` audio must adopt an AGPL-3.0-compatible licence. | `npx skills add playableintelligence/game-creator -a claude-code` | [repo](https://github.com/OpusGameLabs/game-creator) |
| htdt/godogen | 7.7k stars; MIT; 45 commits | Two building-block skills: `engine-guide` (Godot, Bevy, Babylon.js, three.js, HTML; headless capture to screenshots and video) and `asset-gen` (sprites and animated sprites with GPT-Image-2.6; local 3D, sound and voice need an NVIDIA GPU). The author removed the older planning and screenshot-grading pipeline. | `npx skills add htdt/godogen` | [repo](https://github.com/htdt/godogen) |
| Other Phaser skills | Not verified on the repos | `chongdashu/phaserjs-oakwoods` (Phaser 3 + TypeScript + Vite platformer with a `phaser-gamedev` skill), `onmax/nuxt-skills` `phaser-best-practices` (tilemaps, performance, review). [snippet] | Per repo | [skills.sh listing](https://skills.sh/chongdashu/phaserjs-oakwoods/phaser-gamedev) |

**Anthropic plugin directory entries checked on 17 December 2026 [directory]**
- **Unity**: partner tier, by Unity Technologies, authored version 0.1.10-beta, last updated 3 December 2026; "curated skills for game development, monetization, and performance optimization". — [upstream repo](https://github.com/unity-technologies/unity-agent-plugin)
- **Godot Optimization**: community tier, author "dmytriyvihrov-stack", version 1.0.4, added 15 December 2026; one skill, `godot-optimization`: "Make a Godot 4 game faster without changing how it looks or plays: measure, split, cut, prove pixel-identical", covering Compatibility-renderer batching, draw calls, GDScript hot paths, loading and web export size. No upstream repository is listed. — directory lookup, no public URL
- **playwright**: by Microsoft, an MCP server for browser automation and end-to-end testing. — [upstream](https://github.com/anthropics/claude-plugins-official)
- **Android Emulator QA Plugin**: community tier, author Cea Barr, version 1.0.0, added 6 October 2026; two skills for "launching apps, inspecting UI, capturing screenshots, and collecting logs" on an Android emulator. No upstream repository is listed. — directory lookup, no public URL
- **SpriteCook**: community tier; nine skills (generate sprites, build UI kits, generate tilesets, dual-grid tilesets, animate assets, use assets in Godot, presets) plus an MCP server. — directory lookup; product site: [SpriteCook](https://www.spritecook.ai/)
- **Game Trend Skills**: community tier, version 0.1.0; eight skills for mobile-game trend scans, idea evaluation, KPI tracking, agent build briefs and zero-budget launch plans for solo developers. — directory lookup, no public URL
- **frontend-design**: by Anthropic, version 1.1.1. — [upstream](https://github.com/anthropics/claude-plugins-official)
- **Figma**: by Figma, 17 skills plus MCP server. — [upstream](https://github.com/figma/mcp-server-guide)
- Also listed: **image-generation** (community; a model-agnostic text-to-image prompting guide), **SoundWeaver** (community; 52 ready-to-play UI sounds as real WAV files for web projects), **unity-perf** (community; Unity/C# performance skills), **parallax-threejs** (community; Three.js visual debugging and regression testing), **CellCog** (community; includes a `game-asset-generation` skill), **Testing by Kobiton** (partner; real-device mobile testing). — directory lookup, no public URL
- Name trap: the directory plugin called **"phaser"** is a "phased iteration workflow" built on OpenSpec, not a Phaser.js game skill. — directory lookup, no public URL

### Inferences
Best picks for a 2D pixel web game heading to Android, in order of expected value (my ranking, based on the facts above; none was installed or tested in this research):
1. **A playtest loop**: OpenAI's `develop-web-game` pattern or `web-game-playtest` from awesome-gamedev-agent-skills, backed by Playwright CLI + skills. This is the single biggest quality lever (section 9).
2. **One Phaser skill, not three**: `phaser-core` and `phaser-arcade-physics` (Apache-2.0, 16k-star repo) or game-creator's `phaser` skill (MIT; strong mobile and restart-safety rules). Mixing several Phaser skills risks conflicting conventions.
3. **Claude-Code-Game-Studios** for the design side (brief, systems design, balance check, playtest report) with rigor left at `minimal`; a factory or tycoon game needs the economy and balance workflow more than an action game does.
4. **Discipline skills** from awesome-gamedev-agent-skills: `game-ui-ux`, `game-feel`, `save-systems`, `performance-optimization`, `game-docs`.
5. **A pixel-asset plugin with an MCP server**: Retro Diffusion's `pixel-art@retro-diffusion` plugin or SpriteCook's directory plugin, plus PixelLab's MCP (section 5).
6. **Anthropic `frontend-design` and `webapp-testing`** for menus, HUD and shop screens built as DOM overlays.
7. **Android Emulator QA Plugin** or mobile-mcp once there is an Android build.
8. **`skill-creator`** to write the project's own skills (art-style rules, economy-balance checks), which will matter more than any generic skill after the first month.
9. **If the engine is Godot instead**: the 16 Godot skills, `godot-export`, and the Godot Optimization plugin (which explicitly covers web export size).
10. **If the engine is Unity**: the official Unity plugin, which is the only route with engine-vendor skills for in-app purchases and ads.
- Popularity is not quality: the 43.5k-star studio pack has only 44 commits, and the registry scored OpenAI's own Phaser skill 57 out of 100. Read each SKILL.md before use.

### Gaps
- Last-commit dates were not visible on any repository page fetched, so "actively maintained" is unverified for every community item.
- No skill specifically for packaging a web game for Android (Capacitor, Trusted Web Activity) or for Tiled or Aseprite pipelines was found in the collections checked.
- Licences of individual skills inside anthropics/skills were not checked folder by folder.
- The contents of OpenAI's Game Studio plugin beyond `phaser-2d-game` could not be listed (the GitHub directory page did not render).
- Community skills were not security-reviewed; a registry listing warns that a skill is instructions the model will follow and should be read first. [snippet] — [TypingMind listing](https://www.typingmind.com/skills/playableintelligence-phaser)

## 5. Which MCP servers are useful for game development?

### Takeaway
The MCP servers that matter for a pixel web game are the hosted asset generators (PixelLab, Retro Diffusion, SpriteCook, ElevenLabs), a browser driver for self-testing (Playwright or Chrome DevTools) and, later, an Android device driver; engine bridges exist for Godot, Unity and Blender but need those programs running on a local computer.

### Cited Findings

| Server | Maturity signals | What it lets an agent do | Claude Code setup | Source |
|---|---|---|---|---|
| PixelLab MCP (hosted) | Official, documented; jobs are asynchronous and usually take 2 to 5 minutes | Create characters in 4 or 8 directions, animate them (template, skeleton or text-described), build Wang top-down tilesets, sidescroller tilesets and isometric tiles, map objects with inpainting into an existing map, single images, plus music loops and sound effects | HTTP endpoint `https://api.pixellab.ai/mcp` with a Bearer token | [PixelLab MCP docs](https://api.pixellab.ai/mcp/docs) |
| Retro Diffusion MCP (hosted) | Official; 41 tools; OAuth 2.1; repo has 10 stars and 15 commits | Generate images, animations and tilesets; repair and QA tools (`fix_pixel_art`, `inspect_pixel_art`, `clean_stray_pixels`, colour reducer, palette converter, background remover); free cost estimates | `claude mcp add --transport http retro-diffusion https://mcp.retrodiffusion.ai/mcp`, or `/plugin marketplace add Retro-Diffusion/retro-diffusion-mcp` then `/plugin install pixel-art@retro-diffusion` | [repo](https://github.com/Retro-Diffusion/retro-diffusion-mcp) |
| SpriteCook MCP (hosted) | Official; also in the Anthropic directory | Sprites, UI kits, tilesets including dual-grid, short sprite animations, saved style themes | `npx spritecook-mcp setup`; Claude endpoint `https://mcp.spritecook.ai/mcp/claude` | [SpriteCook](https://www.spritecook.ai/) |
| Ludo.ai | Official REST API, MCP server, CLI (`@ludoai/cli`) and Unity plugin on one credit pool | Animated sprite sheets and pixel-art conversion | See vendor docs | [Ludo Sprite Generator](https://ludo.ai/features/sprite-generator) |
| ElevenLabs MCP | The local server repo (1.6k stars, MIT) was archived on 20 August 2026 in favour of a hosted server at `https://api.elevenlabs.io/v1/mcp` using OAuth | Speech, music, sound effects, images and video from MCP clients | Hosted endpoint | [archived repo](https://github.com/elevenlabs/elevenlabs-mcp), [ElevenCreative docs index](https://elevenlabs.io/docs/eleven-creative/llms.txt) |
| Playwright MCP (Microsoft) | 41.2k stars; Apache-2.0; 650 commits | Navigate, click, press keys, evaluate JavaScript, read console messages, take screenshots; uses accessibility snapshots by default, with a `--caps vision` mode for coordinate clicks | `claude mcp add playwright npx @playwright/mcp@latest` | [repo](https://github.com/microsoft/playwright-mcp) |
| Chrome DevTools MCP (Google) | 63.9k stars; licence shown as BSD-3-Clause on the page fetched | Performance traces, screenshots, source-mapped console messages, network analysis in a live Chrome | `/plugin marketplace add ChromeDevTools/chrome-devtools-mcp` then `/plugin install chrome-devtools-mcp@chrome-devtools-plugins` | [repo](https://github.com/ChromeDevTools/chrome-devtools-mcp) |
| mobile-mcp (Mobile Next) | 11.4k stars; Apache-2.0 | Drive Android emulators and real devices: install an APK, launch, tap, swipe, list on-screen elements, screenshot, record. Needs Android Platform Tools (`adb`) | `claude mcp add mobile-mcp -- npx -y @mobilenext/mobile-mcp@latest` | [repo](https://github.com/mobile-next/mobile-mcp) |
| Godot MCP (Coding-Solo) | 7.1k stars; MIT; 60 commits; no releases | Launch the editor, run a project, capture debug output, create scenes, add nodes, load sprites | `claude mcp add godot -- npx @coding-solo/godot-mcp` | [repo](https://github.com/Coding-Solo/godot-mcp) |
| Unity MCP (CoplayDev) | 16.8k stars; MIT; v10.3.0 dated 4 October 2026; 2,063 commits; "not affiliated with Unity Technologies" | About 50 tool entry points: scenes, GameObjects, C# scripts, assets, tests, profiling, builds; Unity 2021.3 LTS to 6.x | Unity package plus "Configure All Detected Clients" | [repo](https://github.com/CoplayDev/unity-mcp) |
| Blender MCP (ahujasid) | 39.6k stars; GPL-3.0 from v2.4.0 (MIT up to 2.3.4); third-party, not from the Blender Foundation | Inspect scenes, run Python in a live Blender session, import Poly Haven and Sketchfab assets, call 3D generators | `claude mcp add blender uvx mcp-for-blender` | [repo](https://github.com/ahujasid/blender-mcp) |
| pixel-mcp for Aseprite (willibrandon) | 166 stars; MIT; 123 commits | Draw pixels and shapes, manage palettes, dither, shade, `downsample_image`, frames and tags, `export_spritesheet`; needs Aseprite 1.3.0+ and Go 1.23+ | Build from source; config shown for Claude Desktop only | [repo](https://github.com/willibrandon/pixel-mcp) |
| Figma MCP (Figma) | Official; remote server recommended | Read design context for code generation and write native content back to the canvas; Figma also publishes agent skills | Remote endpoint `https://mcp.figma.com/mcp` | [Figma developer docs](https://developers.figma.com/docs/figma-mcp-server/) |

- Several other Aseprite MCP servers exist (for example diivi/aseprite-mcp); none is clearly canonical. [snippet] — [mcpservers.org listing](https://mcpservers.org/servers/diivi/aseprite-mcp)
- Several other Godot MCP servers exist, including one advertising 386 tools. [snippet] — [yanhuifair/Godot-MCP README](https://raw.githubusercontent.com/yanhuifair/Godot-MCP/HEAD/README.md)
- Every connected MCP server adds its tool names and instructions to the context even when unused, so Anthropic recommends turning off the ones not needed. — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)

### Inferences
- On the "do I need a laptop" question: the asset servers (PixelLab, Retro Diffusion, SpriteCook, ElevenLabs) and browser testing run fine from a cloud coding session. A local computer is needed only for tools that drive a desktop program: Godot, Unity, Blender, Aseprite, and an Android emulator or phone. A pixel-art web game built with Phaser needs none of the first four.
- Blender, Unity and Unreal are the wrong tools for a 2D pixel game; they add weight without adding quality in this genre. Aseprite (or a free editor) for hand clean-up is the only desktop art tool the workflow really wants.
- Keep the connected set small: one pixel generator, one browser driver, one audio server. The Playwright CLI route avoids loading tool schemas at all.
- Two generators in one project risks style drift. Pick PixelLab (strongest for directional characters, animation and autotile sets) or Retro Diffusion (strongest for pay-per-image batches, repair tools and custom styles) as the main one, and use the other only for clean-up utilities.

### Gaps
- The fal MCP server (named as the tool behind the "Emberwick" pixel demo) and Recraft's MCP server were seen referenced but not verified. — [Awesome Fable 5.2 index](https://awesomeclaude.ai/awesome-fable-5-2)
- Unity's own first-party MCP offering, if any, was not found on the pages opened; the Unity plugin page mentions the Unity CLI, not MCP.
- None of these servers was connected or tested in this research.

## 6. Pixel-art asset generation: which tools, and what workflow keeps hundreds of assets consistent?

### Takeaway
For true, grid-aligned pixel art the two dedicated generators are PixelLab (directional characters, animation, autotile sets; subscription) and Retro Diffusion (pay-per-image, repair tools, custom styles); general image models (GPT Image, Nano Banana, Midjourney, FLUX) produce pixel-looking images that need grid recovery and palette clean-up. Every source that describes a production workflow says the same thing: write a style spec first, generate from one style anchor, clean up at native resolution, and keep a human review step.

### Cited Findings

**Dedicated pixel tools**

| Tool | Best at | True pixel art? | Price | API / MCP | Commercial terms | Source |
|---|---|---|---|---|---|---|
| PixelLab | Characters in 4 or 8 directions, skeleton and text animation, Wang top-down and sidescroller tilesets, isometric tiles, map objects, UI elements, inpainting; Aseprite extension | Yes, purpose-built | $12/month for 2,000 images, $24 for 5,000, $50 for 10,000 (checked by a third party on 21 Sep 2026; PixelLab's own page loads prices dynamically). Free trial, no card. | REST API and hosted MCP | "You own the copyrights to your creations"; commercial use allowed; outputs may not be used to train other models without permission (terms dated 30 Oct 2026) | [PixelLab](https://www.pixellab.ai/), [pricing via SlashSkill](https://www.slashskill.com/ai-pixel-art-generators-compared/), [terms](https://www.pixellab.ai/termsofservice) |
| Retro Diffusion | Batches of sprites, icons, tilesets, looping animation from one still, custom "My Styles", up to 9 reference images, 84 styles | Yes, purpose-built, with repair tools | RD Lite $0.05, RD Core $0.10, RD Pro from $0.18 per image; animations from $0.10; tilesets from $0.06; background removal $0.01; $0.50 free balance; top-ups from $5 never expire | REST API v2 and hosted MCP (41 tools) | "You own your outputs and can use them in personal and commercial projects alike." | [Retro Diffusion](https://www.retrodiffusion.ai/) |
| SpriteCook | Sprites, UI kits, 15-piece dual-grid tilesets, short loops; a saved theme locks palette and style | Offers pixel styles plus a free Pixel Grid Detector | Free plan 40 credits a month; API top-ups 1 cent per credit on a paid plan | REST API, MCP, agent skills | Generated assets are yours to use commercially | [SpriteCook](https://www.spritecook.ai/) |
| Ludo.ai Sprite Generator | Animated sprite sheets up to 5 seconds and 64 frames from text, keyframes, a reference video or 641 motion presets; TexturePacker JSON for Phaser | Pixel styles (8-Bit, 16-Bit, 32-Bit) and a "Convert to Pixel Art" tool that snaps to a chosen pixel size and colour count | Free start; Indie plan $20/month per a third-party guide | REST API, MCP, CLI, Unity plugin | You own the assets on every plan, no attribution | [Ludo.ai](https://ludo.ai/features/sprite-generator), [Cinevva guide](https://app.cinevva.com/guides/ai-pixel-art-generators) |

- PixelLab's MCP prices work in "generations": a standard character costs 1, a v3 text character 2 to 9 depending on size, a pro character 10 to 25; standard tilesets cost 1 and pro tilesets 15 or 25; an 8-direction object 10 to 25. Pro mode needs a Tier 1+ plan. — [PixelLab MCP docs](https://api.pixellab.ai/mcp/docs)
- Retro Diffusion's Aseprite extension is a one-time $65 (full) or $20 (Lite) purchase that runs locally, but its developer says it is being phased out for a standalone editor, it has no animation, and its local model differs from the website's. The developer states the built-in model was trained on licensed assets from pixel artists "with their consent". — [Retro Diffusion extension on itch.io](https://astropulse.itch.io/retrodiffusion)

**Style-training platforms**
- Scenario: Starter $15/month (1,500 credits), Pro $45 (5,000 credits, custom model training), Max $75; "All paid plans include a full commercial license"; free outputs are for personal and evaluation use only. — [Scenario pricing](https://www.scenario.com/pricing)
- Scenario output is "not guaranteed" to be true pixel art and may imitate pixels without a consistent grid. — [SlashSkill](https://www.slashskill.com/ai-pixel-art-generators-compared/)
- Layer: $60/month per 1,000 Creative Units, unlimited seats; custom style training from 80 units; aggregates about 152 image models from many providers; commercial licence for all users. The page does not mention pixel art. — [Layer pricing](https://www.layer.ai/pricing)
- Leonardo: free plan of 150 tokens a day; free output carries a commercial licence but Leonardo keeps rights to it. — [Cinevva guide](https://app.cinevva.com/guides/ai-pixel-art-generators)

**General image models (current names)**
- The text-to-image leaderboard on 17 December 2026 is led by GPT Image 2.6 Sunburst (OpenAI, November 2026), with Nano Banana 3 (Google, December 2026) fourth, FLUX 3.1 Image (Black Forest Labs, December 2026) eighth and Recraft V4.1 at 39th; Midjourney is not listed. — [Artificial Analysis image leaderboard](https://artificialanalysis.ai/image/leaderboard/text-to-image)
- GPT Image 2 has "no native pixel grid"; it is priced per token ($15 per million image output tokens). — [SlashSkill](https://www.slashskill.com/ai-pixel-art-generators-compared/)
- Community experience with GPT Image for sprite sheets is mixed: users report inconsistency across frames, better results generating frame by frame, and improvement in newer versions. [snippet] — [OpenAI community thread](https://community.openai.com/t/developing-sprite-sheets-with-gpt-image-2/1379831)
- Community experience with Nano Banana for sprites is also mixed; tips include asking for a whole strip from one anchor frame and keeping strips to 4 to 8 frames. [snippet] — [Rosebud guide](https://rosebud.ai/blog/how-to-create-a-sprite-sheet-with-ai-using-google-gemini-and-nano-banana-easy-guide)
- Midjourney: guides for V7 say pixel art "is not its native strength" and V7 defaults to smooth gradients; a 2026 review describes V8 as in a testing phase. [snippet] — [Fluxnote guide](https://fluxnote.io/guides/pixel-art-images-with-midjourney-v7)
- Recraft: API supports V2, V3, V4 and V4.1; on the free plan Recraft owns the images and they are not licensed for commercial use; on paid plans you own them with full commercial rights. — [Recraft pricing](https://www.recraft.ai/pricing)
- Open models: `nerijs/pixel-art-xl` is a Stable Diffusion XL LoRA (creativeml-openrail-m licence) whose own instructions are to "Downscale 8 times to get pixel perfect images" with nearest-neighbour resampling. — [Hugging Face](https://huggingface.co/nerijs/pixel-art-xl)
- `UmeAiRT/FLUX.1-dev-LoRA-Modern_Pixel_art` is a FLUX.1-dev LoRA with trigger word `umempart`; its page is tagged MIT but says nothing about the base model's licence. — [Hugging Face](https://huggingface.co/UmeAiRT/FLUX.1-dev-LoRA-Modern_Pixel_art)

**Clean-up tools**
- Sprite Fusion Pixel Snapper (MIT, 3.7k stars): detects pixel size, snaps to a grid and quantises to a strict palette (default 16 colours, or `--palette` with your own hex list); CLI `spritefusion-pixel-snapper input.png output.png 16`, batch on folders, WebAssembly build and a web version. Its README states "Current AI image models can't understand grid-based pixel art." — [repo](https://github.com/Hugo-Dz/spritefusion-pixel-snapper)
- Retro Diffusion offers free Color Reducer, Palette Converter and K-Centroid Downscale tools and a Pixel Art Fixer at $0.002 per image in bulk on the API. — [Retro Diffusion](https://www.retrodiffusion.ai/)
- Scalers such as xBR and xBRZ should run only after grid recovery, "because they enlarge any existing errors". — [SlashSkill](https://www.slashskill.com/ai-pixel-art-generators-compared/)
- Aseprite is an animated sprite editor with timeline, onion skinning, palette tools, .png plus .json sprite-sheet export and a command-line interface for asset pipelines. — [Aseprite](https://www.aseprite.org/)

**Recommended workflow in 2026**
- Write a spec first: canvas and character size, camera angle and directions, palette, outline and lighting rules, animation list with frame counts, export layout. Test each candidate tool against that spec with one idle, one walk and one turn rather than a single still. Clean up at target resolution with nearest-neighbour scaling. Check frames overlaid at one pivot and tiles in a small map. Keep a provenance record per asset (tool, model, date, plan, terms). — [Cinevva guide, updated 8 Nov 2026](https://app.cinevva.com/guides/ai-pixel-art-generators)
- Generate candidates, run grid recovery and palette clean-up, check silhouette and registration, and "keep human review before anything enters production"; for strict production rules a custom pipeline is "usually the strongest AI pixel art solution". — [SlashSkill, 21 Sep 2026](https://www.slashskill.com/ai-pixel-art-generators-compared/)
- Reuse one style anchor across all calls (`style_image`, `style_character_id` or `style_object_id`); PixelLab's `create_character` takes no seed, so the anchor is the only consistency control. — [PixelLab MCP docs](https://api.pixellab.ai/mcp/docs)
- Generate a hero asset first and use it as the reference for the rest of a set. — [SpriteCook](https://www.spritecook.ai/)

### Inferences
- For a factory game the asset list is dominated by machines, conveyor tiles, floor and wall tilesets, item icons and a few worker characters. That maps to: PixelLab for workers (directions and walk cycles) and autotile floor sets; Retro Diffusion for icon and machine batches with a trained "My Style"; Pixel Snapper with a fixed project palette as the last automatic step on everything; Aseprite for hand fixes.
- A locked palette file is the cheapest consistency device available: both PixelLab (pro mode) and Retro Diffusion accept palettes, and Pixel Snapper can force every asset onto the same hex list regardless of which generator made it.
- General models (GPT Image 2.6, Nano Banana 3) are best used upstream for concept art, mood boards and key art for the store page, not for in-game sprites.
- Cost is small at this scale: a few hundred assets at $0.05 to $0.18 each, or one $12 to $24 month of PixelLab, is tens of dollars. Human clean-up time is the real cost.

### Gaps
- No same-prompt, side-by-side quality benchmark of PixelLab against Retro Diffusion was found; both comparison articles are workflow guides, and one states that no paid generation jobs were run.
- First-hand accounts from named working pixel artists (Reddit, X, YouTube) were not gathered; the workflow advice comes from two written guides and vendor documentation.
- Midjourney's current default version, its pixel-art behaviour and its commercial terms could not be verified (documentation returned 403 and the updates page was empty).
- PixelLab's current plan prices were not readable on its own site; the figures are from a third-party article dated September 2026.
- Licence position for FLUX-based LoRA outputs in commercial games was not verified.
- Training-data provenance is stated for Retro Diffusion's local model only; PixelLab, SpriteCook and Ludo pages opened did not state it.

## 7. Audio: which tools for game music and sound effects, on what terms?

### Takeaway
For a commercial indie game the cleanest AI music options are ElevenLabs Music (explicit "Indie Game" licence up to $500,000 revenue), Google's Lyria via the Gemini API (cents per track, a dedicated loop model) and Stable Audio 3.0 (licensed training data, free under $1M revenue, instrumental only); Suno works but ties commercial use to capped monthly downloads, and Udio cannot export at all. For sound effects, ElevenLabs SFX and the free sfxr family cover everything a pixel game needs.

### Cited Findings

**Music**

| Tool | Current version | Loops, stems, length | Price | Commercial terms for a game | Source |
|---|---|---|---|---|---|
| Suno | v6 and v6.1 (paid), v6-mini (free) | Stem separation: 2 types on Pro, 3 on Premier; Suno Studio on Premier | Free: 50 credits/day, no downloads. Pro $10/month: 2,500 credits, 20 downloads/month. Premier $30/month: 10,000 credits, 60 downloads/month | Free plan: "No commercial rights". Paid: commercial rights included | [Suno pricing](https://suno.com/pricing) |
| ElevenLabs Music | `music_v2_5` (latest); `music_v1` is removed 31 Jan 2027 | 3 seconds to 5 minutes; section-by-section composition; inpainting of sections; Audio Reference; MP3 or WAV | Paid plans; API for paid subscribers | See below | [ElevenLabs Music docs](https://elevenlabs.io/docs/overview/capabilities/music) |
| Google Lyria | Lyria 4 (`lyria-4`), Lyria 3.5, Lyria 3 Clip | Lyria 4: about 45 seconds to 5 minutes, 48 kHz, WAV on request; Lyria 3 Clip: "30-second clips and loops" | Lyria 4 $0.10 per request; Lyria 3.5 $0.08 per song | Governed by Gemini API terms; every output carries a SynthID watermark and C2PA metadata, and Google says to tell users the content is AI-generated | [Gemini API music docs](https://aistudio.google.com/docs/music-generation) |
| Stable Audio 3.0 | 3.0 (Small, Small SFX, Medium as open weights) | Instrumental music and sound effects up to 6 minutes 20 seconds; no vocals | Free self-hosted; hosted app from $12/month | Community License: free commercial use under $1M annual revenue; user owns outputs; trained on licensed data [vendor] | [Stability AI explainer, 9 Sep 2026](https://stability.ai/explainers/stable-audio-vs-competitors-licensing-export-rights-and-self-hosting-compared) |
| Udio | n/a | n/a | Pro $30/month | Downloads disabled since October 2025: "Outputs cannot be exported" (per Stability's comparison table) [vendor] | [Stability AI explainer](https://stability.ai/explainers/stable-audio-vs-competitors-licensing-export-rights-and-self-hosting-compared) |
| PixelLab (via MCP) | n/a | `create_music` (10 to 360 seconds), `make_music_loop` | 10 generations per music request, 4 per loop; needs Tier 2+ | Covered by PixelLab's general terms | [PixelLab MCP docs](https://api.pixellab.ai/mcp/docs) |

- Suno's terms (effective 3 September 2026): free outputs are only for "lawful, personal and non-commercial purposes"; subscribers "may not commercially exploit Output that has not been downloaded by you through an approved channel"; rights from a permitted download "are perpetual"; "Suno makes no representation or warranty to you that any copyright will vest in any Output"; watermarks and fingerprints may not be removed. — [Suno terms](https://suno.com/terms)
- Suno's v6 models were trained with Warner Music Group, BMG and Believe as partners; Universal and Sony were still in litigation with Suno at last report; v6.1 began reaching subscribers on 14 December 2026. [snippet] — [Music Business Worldwide](https://musicbusinessworldwide.com/suno-v6-ai-music-models-launch-in-partnership-with-wmg-bmg-and-believe)
- ElevenLabs Music terms (updated 9 October 2026): self-serve plans permit "All online and offline commercial use permitted, except film, TV, radio, and Studio Games." An "Indie Game" is one that "has generated revenue of less than $500,000 since its first commercial release" from a developer or publisher whose "revenue from all games was less than $1,000,000" in its last financial year. If a game stops qualifying there are 60 days to move to a plan covering Studio Games. Downloads are not permitted on the Free plan. Prompts may not name artists, songs or labels. Compiling outputs into a music library for third parties is prohibited. — [Eleven Music model-specific terms](https://elevenlabs.io/eleven-music-model-specific-terms)
- ElevenLabs plan prices: Starter $6, Creator $22, Pro $99 a month. [snippet] — [ElevenLabs pricing](https://www.elevenlabs.io/pricing)

**Sound effects**
- ElevenLabs Sound Effects: models `eleven_text_to_sound_v2` (default, removed 1 March 2027) and `eleven_text_to_sound_v3`; 0.1 to 30 seconds; a looping option for seamless repeats; a prompt-influence control; MP3 for all effects and 48 kHz WAV for non-looping ones; 40 credits per second when a duration is set. — [ElevenLabs Sound Effects docs](https://elevenlabs.io/docs/overview/capabilities/sound-effects)
- PixelLab's MCP `create_sound_effect` makes 0.5 to 30 second effects at about 0.6 generations per second. — [PixelLab MCP docs](https://api.pixellab.ai/mcp/docs)
- Stable Audio 3.0 has a dedicated open-weights "Small SFX" model. — [Stability AI explainer](https://stability.ai/explainers/stable-audio-vs-competitors-licensing-export-rights-and-self-hosting-compared)

**Classic free tools**
- jsfxr (sfxr.me): browser generator of retro 8-bit effects with presets pickupCoin, laserShoot, explosion, powerUp, hitHurt, jump, blipSelect, click; Unlicense (public-domain style); also an npm library, so effects can be stored as short strings and synthesised at run time. — [jsfxr repo](https://github.com/chr15m/jsfxr)
- BeepBox: online tool for sketching instrumental music; source under MIT; "BeepBox does not claim ownership over songs created with it, so original songs belong to their authors"; the whole song lives in the URL. — [BeepBox](https://www.beepbox.co/)
- FamiStudio: NES-style music editor for Windows, macOS, Linux, iOS and Android; version 4.5.5 released 12 December 2026. — [FamiStudio](https://famistudio.org/)
- Bosca Ceoil Blue: beginner-friendly step-sequencer (a modern port of Terry Cavanagh's Bosca Ceoil), MIT, 300+ synthesised instruments, WAV and MIDI export, desktop and web beta. — [Bosca Ceoil Blue repo](https://github.com/YuriSizov/boscaceoil-blue)
- Bfxr is free and open source; ChipTone is free but proprietary. [snippet] — [AlternativeTo](https://alternativeto.net/software/chiptone)

### Inferences
- A factory game plays for hours, so it needs long, calm, seamlessly looping instrumentals in a handful of moods plus many tiny UI and machine sounds. Loopability and file size matter more than vocal quality, which removes Suno's main advantage.
- Lowest-risk stack: ElevenLabs Music or Lyria 4 for themes (instrumental, WAV), Lyria 3 Clip or PixelLab `make_music_loop` for short loops, ElevenLabs SFX v3 for machine and ambience sounds with the loop option, and jsfxr for coins, clicks and blips. Budget is a few dollars to one $22 month.
- If Suno is used, each track that ships must be downloaded while on a paid plan (20 or 60 a month), and the game must not rely on owning copyright in the tracks.
- Genuine chiptune (as opposed to "chiptune-style" audio) is still best made in a tracker such as FamiStudio or BeepBox; AI models imitate the timbre but give no note-level control. This is a judgement, not a tested result.
- AI music carries inaudible watermarks (SynthID, Suno fingerprints). That is harmless for a game but means AI use is detectable, which is another reason to disclose it openly.

### Gaps
- No head-to-head listening test of these models for chiptune or loop quality was found; "chiptune quality" is unverified for every model.
- Suno's own blog on its terms change could not be opened (about.suno.com did not resolve in this session); Suno prompting guidance was not gathered from a primary source.
- ElevenLabs' dedicated Music prompting guide and credit cost per minute of music were not found on the pages opened; a snippet's claim that free accounts get no music commercial rights conflicts with the terms page wording and is unresolved.
- Stable Audio's prompt-structure guide page loaded without content; whether Stable Audio 3.0 makes seamless loops is not stated in the page read.
- Udio's status after October 2025 is taken from a competitor's table and older press, not from Udio.

## 8. Video and marketing: which models are used for trailers, how do players react, and what are the store and legal rules?

### Takeaway
AI video models are plentiful and cheap, but OpenAI's Sora is gone and players punish AI-generated game marketing; for a game the safest trailer is real gameplay capture edited conventionally. Steam and itch.io require disclosure of AI-generated content that players see (including store and marketing assets), Google Play's AI policy does not address bundled AI assets, and purely AI-generated assets are not protected by US copyright.

### Cited Findings

**Video models (current names)**
- The text-to-video leaderboard on 17 December 2026 is led by Muse Video 2 (Meta, December 2026), PixVerse V7 and HappyWan (Alibaba); also listed are Dreamina Seedance 2.5 (ByteDance, July 2026), Gemini Omni Flash 1.2 (Google, November 2026), Kling 4.0 (October 2026), Veo 3.1 (Google, January 2026) and Grok Imagine Video 1.5. Prices range from about $2.40 to $34 per minute of video. — [Artificial Analysis video leaderboard](https://artificialanalysis.ai/video/leaderboard/text-to-video)
- Sora is discontinued: the web and app versions on 26 April 2026 and the API on 24 September 2026; OpenAI names no replacement. — [OpenAI help centre](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)
- GPT-6.3 Astra itself can assemble video: Simon Willison's test produced a 30-second clip by generating images and writing about 1,635 lines of C++ animation code, and OpenAI said Astra made its own launch video. — [Simon Willison, 13 Dec 2026](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/), [AI Weekly #548](https://aiweekly.co/issues/can-openais-astra-63-do-everything-people-are-trying)

**Player reaction to AI in games and marketing**
- Developer Steelkrill on the Astra game demos: "We're about to see more slop, copied ideas & cloned games than ever before IMO.." — [Vice, 10 Sep 2026](https://www.vice.com/en/article/gpt-6-astra-can-build-video-games-fast-but-they-look-awfully-familiar/)
- A new Postal game was cancelled one day after its reveal following allegations that its trailer used generative AI art. [snippet] — [Decrypt](https://decrypt.co/351204/new-postal-game-canceled-one-day-after-reveal-generative-ai-allegations)
- Ark's developers distanced themselves from an AI-generated trailer: "we did not know that they were doing it". [snippet] — [PC Gamer](https://www.pcgamer.com/au/games/survival-crafting/ark-devs-distance-themselves-from-ai-generated-trailer-we-did-not-know-that-they-were-doing-it/)
- The Indie Game Awards disqualified Clair Obscur: Expedition 33 over generative AI use. [snippet] — [Slashdot](https://developers.slashdot.org/story/450455)
- In the Game Developers Conference survey cited by VGC, 52% of developers said their companies use generative AI tools, while 27% said their companies had no interest, up 9 points on 2024. — [VGC, 17 Jan 2026](https://www.videogameschronicle.com/news/valve-has-significantly-rewritten-steams-rules-for-how-developers-much-disclose-ai-use)

**Store rules**
- Steam (rewritten 16 to 17 January 2026): disclosure covers AI used "to generate content for the game", whether in the game, on its store page or in marketing materials, and "AI content generated during gameplay"; AI-powered development tools such as code helpers do not need disclosure because efficiency gains are "not the focus". Nearly 8,000 Steam titles disclosed generative AI in the first half of 2025, against about 1,000 in all of 2024. — [VGC, 17 Jan 2026](https://www.videogameschronicle.com/news/valve-has-significantly-rewritten-steams-rules-for-how-developers-much-disclose-ai-use)
- The update focuses on content "consumed by players", not efficiency tools used behind the scenes. — [PC Gamer, 16 Jan 2026](https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/)
- Google Play's AI-Generated Content policy covers generative AI apps: chatbots where "the AI generated chatbot interaction is a central feature", image generators, and apps that create voice or video of real people. It lists productivity apps that merely use AI to improve a feature as out of scope, and says nothing about games or about static AI-generated assets made before publishing. — [Google Play Console Help](https://support.google.com/googleplay/android-developer/answer/14094294?hl=en)
- itch.io: "We ask that you accurately tag your project if it contains materials produced by generative AI"; disclosure is strictly enforced for game-asset, soundtrack, physical game, comic and book pages, where "Failure to tag these pages may result in delisting"; disclosed projects appear on an "AI Assisted" browse page. Traditional game AI and procedural generation need no disclosure. — [itch.io quality guidelines](https://itch.io/docs/creators/quality-guidelines)

**Legal and copyright cautions**
- US position as summarised by law-firm commentary: material generated entirely by AI without sufficient human creative control is not eligible for copyright; mixed works are judged case by case and protection covers only the human contribution; selection, arrangement and editing by a human count; developers should keep records of the generation process. [snippet] — [Perkins Coie](https://perkinscoie.com/insights/article/copyright-ai-generated-visual-content-video-games)
- The US Supreme Court declined to hear the case on copyright for purely AI-generated images. [snippet] — [PC Gamer](https://pcgamer.com/software/ai/ai-generated-images-still-cant-be-copyrighted-as-us-supreme-court-declines-to-hear-case)
- Tool terms add their own limits: PixelLab forbids training other models on its outputs; Suno gives no warranty that copyright vests; ElevenLabs forbids artist names in prompts and caps self-serve game use at the Indie Game threshold. — [PixelLab terms](https://www.pixellab.ai/termsofservice), [Suno terms](https://suno.com/terms), [Eleven Music terms](https://elevenlabs.io/eleven-music-model-specific-terms)
- Recreating existing games draws both press criticism for "brazen" use of others' IP and, reportedly, pushback from the coding tools themselves. — [Kotaku, 8 Sep 2026](https://kotaku.com/ai-openai-gpt-6-astra-games-knockoffs-sonic-smash-bros-2000731943), [Wccftech, 10 Nov 2026](https://wccftech.com/claude-fable-5-2-builds-playable-gears-of-war-e-day-clone-from-three-line-prompt-but-estimated-cost-reaches-15000/)

### Inferences
- The backlash cases share one trigger: AI visuals that players discovered rather than were told about, usually in a trailer. An AI-built game announced as such to an AI-curious audience on X is a different situation from an undisclosed AI trailer aimed at core gamers, but the same game will meet both audiences once it reaches app stores and itch.io.
- Practical marketing plan: gameplay capture for every trailer and store screenshot; AI video at most for a stylised opening sting or social variations, disclosed; the "built with AI" story told up front as the hook for X, and stated plainly on store pages.
- Because raw AI assets may not be copyrightable, the creator's protectable work is the human-made layer: game design, economy, level layouts, writing, edited and arranged art, and the code structure they direct. Keeping the asset provenance log recommended in section 6 doubles as evidence of human authorship.
- Pixel-art clean-up by hand is not only a quality step; it increases the human contribution to each asset.

### Gaps
- The exact wording of Steam's current disclosure form was not retrieved; the policy text is as quoted by the press.
- No Google Play rule requiring disclosure of AI-generated assets in games was found, but only one policy page was read; Play Console declarations were not checked.
- No survey data on how mobile players specifically react to AI-generated game art or marketing was found; the reaction evidence is PC and console press coverage, mostly from snippets.
- Which video models and editors game studios actually use for trailers in 2026 was not established; Runway's and Luma's current models did not appear on the leaderboard page read.
- This is not legal advice, and no non-US copyright position was researched.

## 9. Prompting best practices: concrete, tool-specific patterns

### Takeaway
For coding agents the pattern that separates working games from demos is spec first, small steps and a check the agent can run itself: a deterministic game-state hook plus screenshots after every change. For asset models the pattern is describe the subject, not the medium; pass a style anchor instead of re-describing style; and state structure (frames, BPM, key, seconds) explicitly.

### Cited Findings

**Coding agents: project instructions and specs**
- Keep `CLAUDE.md` short because every line is loaded into every session: include the exact build, test and typecheck commands, places where the code is misleading, decisions that are not in the repo, and "anything you've had to correct twice already". The memory guide recommends staying under 200 lines. — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- Spec-first by interview: "Interview me until you could write the spec, then write it to SPEC.md", then start a fresh session to build from the spec. — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- "Give Claude something it can run that comes back pass or fail"; ask for evidence (the command and its output, or the screenshot) rather than accepting "all tests pass". — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- Say "be ambitious" when the fuller version is wanted, because Claude "tends to read a request conservatively and build the smallest thing that satisfies it". — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- Rules that cannot have exceptions belong in hooks: a `Stop` hook that exits with code 2 sends Claude back to work until the check passes. — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- Review against the spec with a sub-agent, and keep the words "skip style": "A reviewer that's asked to find problems will always find *something*." — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- Procedures the team repeats go in skills, which cost less context than `CLAUDE.md`. — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)

**Coding agents: the game test harness**
- OpenAI's `develop-web-game` loop: "implement → act → pause → observe → adjust", one small feature at a time, running a Playwright client after each meaningful change. — [develop-web-game skill text](https://cdn.jsdelivr.net/npm/claude-code-skills@0.5.0/data/skills/develop-web-game/SKILL.md)
- It requires two hooks in the game: `window.render_game_to_text`, returning a concise JSON string of current state so the game can be checked without visuals, and `window.advanceTime(ms)`, a deterministic step function, because without it "automated tests can be flaky". — [develop-web-game skill text](https://cdn.jsdelivr.net/npm/claude-code-skills@0.5.0/data/skills/develop-web-game/SKILL.md)
- "Treat the screenshots as the source of truth; if something is missing, it is missing in the build." and "Fix the first new issue before continuing." — [develop-web-game skill text](https://cdn.jsdelivr.net/npm/claude-code-skills@0.5.0/data/skills/develop-web-game/SKILL.md)
- It keeps a `progress.md` that preserves the original prompt at the top and logs TODOs, gotchas and decisions for the next agent. — [develop-web-game skill text](https://cdn.jsdelivr.net/npm/claude-code-skills@0.5.0/data/skills/develop-web-game/SKILL.md)
- Visual feedback measurably helps agents on game tasks (41.1% to 52.0% for one model). — [arXiv 2602.11103](https://arxiv.org/abs/2602.11103)
- OpenAI's Afterlight lessons: ask for a plan first ("Don't implement it yet"); "Ask for a version you can play early"; describe what looks wrong and what you want to see; send screenshots with context such as "where you were walking and which way you were looking"; keep a regression test for each visual bug fixed; save a view and repeat the same movement after a fix. — [OpenAI developer blog](https://developers.openai.com/blog/building-afterlight-with-astra)
- Playco: start from a simple grey box of primitives, get gameplay right, then theme it; re-prompting a weak base was counterproductive. — [OpenAI: Playco story](https://openai.com/index/playco-game-prototyping-with-astra/)
- Scope: name the engine, core mechanic, setting and systems in the first prompt, and keep scope tight (ten levels requested, five delivered). — [MindStudio, 18 Nov 2026](https://www.mindstudio.ai/blog/claude-fable-5-2-ai-game-development/)
- The Vibe Jam winner ran 2 to 3 Claude Code sessions at once, "each working on a different part of the code to avoid conflicts". — [Wccftech, 13 Jul 2026](https://wccftech.com/ios-developer-made-capybara-game-using-vibe-coding-and-won-25000/)
- Jam-format advice: one hook a player understands in about five seconds; one mechanic change per prompt, tested after each; keep the build light; test the hosted link in a fresh browser. [vendor] — [Summer Engine guide](https://www.summerengine.com/blog/cursor-vibe-jam-2026-guide.md)

**Coding agents: Phaser architecture rules found in skills**
- Keep gameplay state outside Phaser scenes, keep scenes thin, separate systems from scenes and the DOM HUD from the canvas. — [Tessl review of OpenAI phaser-2d-game](https://tessl.io/registry/skills/github/openai/plugins/phaser-2d-game/review)
- Get a minimal core loop with win/lose and scoring before visuals or audio; TypeScript with the official `phaserjs/template-vite-ts` template; a `core/` folder with EventBus, GameState (with `reset()`) and Constants; build for mobile and desktop with visible touch controls; texture atlases, object pooling, delta-based movement; no hard-coded magic numbers; a mute toggle; finish with `npm run build` passing. — [TypingMind listing of the game-creator Phaser skill](https://www.typingmind.com/skills/playableintelligence-phaser)

**Pixel-art models**
- Retro Diffusion: do not write "pixel art" or "transparent background" in prompts; use "on a plain white background" with `remove_bg=true` for standalone sprites; add generous margins and "no ground, no floor, no shadow"; do not bypass prompt expansion; for animation pad cramped sprites first and write motion-only prompts; for seamless tile variants use inpainting with a generated mask. — [Retro Diffusion MCP repo](https://github.com/Retro-Diffusion/retro-diffusion-mcp)
- PixelLab: reuse one style anchor across calls; describe only the movement in animation prompts (for example "walking stealthily"), not the setting; use `proportions` presets such as chibi or heroic; use `create_character_pro_flash` for animals; chain tilesets by passing base tile ids; set `transition_size` to control terrain height; isometric tiles look better at 32px; parameters include `size`, `n_directions`, `view`, `outline`, `shading`, `detail` and `palette`. — [PixelLab MCP docs](https://api.pixellab.ai/mcp/docs)
- General image models for sprite sheets: state the frame layout explicitly (for example a 6-frame side-view walk cycle in a horizontal strip, consistent proportions), ask for a flat solid background colour such as magenta for easy removal, generate from one anchor frame, keep to 4 to 8 frames per generation, and check the result at native size for isolated pixels that flicker between frames. [snippet] — [OpenAI community thread](https://community.openai.com/t/developing-sprite-sheets-with-gpt-image-2/1379831), [Rosebud guide](https://rosebud.ai/blog/how-to-create-a-sprite-sheet-with-ai-using-google-gemini-and-nano-banana-easy-guide)
- SDXL pixel LoRA: 8 steps and guidance 1.5 with the LCM LoRA, negative prompt "3d render, realistic", no refiner, then downscale 8x with nearest neighbour. — [Hugging Face](https://huggingface.co/nerijs/pixel-art-xl)
- Pixel Snapper post-step: `spritefusion-pixel-snapper <INPUT> <OUTPUT> [COLOR_COUNT]` with `--palette <HEX,...>` to force a project palette. — [Pixel Snapper repo](https://github.com/Hugo-Dz/spritefusion-pixel-snapper)

**Music models**
- Lyria: name instruments, BPM, key, mood and structure; describe a style, not an artist; use section tags like `[Verse]` and `[Chorus]` or timestamps such as "[0:00 - 0:10] Intro: ..."; for instrumentals write "Instrumental only, no vocals." Google's own example: "A bright chiptune melody in C Major, retro 8-bit video game style. Instrumental only, no vocals." — [Gemini API music docs](https://aistudio.google.com/docs/music-generation)
- PixelLab music: give each instrument a role in the style description, and put unwanted sounds in `exclude` instead of writing "no ..." in the style. — [PixelLab MCP docs](https://api.pixellab.ai/mcp/docs)
- ElevenLabs Music "understands both natural language and musical terminology"; prompts must not contain artist names, song titles or label names. — [ElevenLabs Music docs](https://elevenlabs.io/docs/overview/capabilities/music), [Eleven Music terms](https://elevenlabs.io/eleven-music-model-specific-terms)

**Sound-effect models**
- ElevenLabs SFX: simple effects get short, concrete descriptions ("Glass shattering on concrete"); sequences describe the order of events ("Footsteps on gravel, then a metallic door opens"); for v3, "describe the action, setting, atmosphere and performance you want rather than a broad sound category"; v3 may not follow exact repetition counts; useful vocabulary: impact, whoosh, ambience, one-shot, loop, stem, braam, glitch, drone; musical one-shots can carry tempo and key ("90s hip-hop drum loop, 90 BPM"). High prompt influence gives a more literal result. — [ElevenLabs Sound Effects docs](https://elevenlabs.io/docs/overview/capabilities/sound-effects)

### Inferences
The following prompt skeletons are my own drafts assembled from the cited guidance. They are untested and should be treated as starting points.

- **CLAUDE.md for the game (short)**: commands (install, dev server, build, run the playtest script, run one test); the two test hooks every scene must keep working (`render_game_to_text`, `advanceTime`); art rules that are not discoverable from code (tile size, palette file path, integer scaling only, nearest-neighbour filtering, no sub-pixel movement); economy rules (all balance numbers live in one data file); "done" means build passes, playtest script passes, and a screenshot is attached.
- **First coding prompt**: "Interview me until you could write the spec for a pixel-art factory tycoon game for web first and Android later, then write it to SPEC.md. Cover core loop, the first ten minutes of play, production chain, economy, staff, save system, touch controls and what is out of scope for the first playable. Don't implement it yet."
- **Build prompt (fresh session)**: "Build milestone 1 from SPEC.md as a grey-box: coloured rectangles, no art, one production chain end to end. Expose `window.render_game_to_text` and `window.advanceTime(ms)`. After each change run the playtest script, look at the screenshots, fix the first new issue before continuing, and show me the command output and screenshot as evidence. Ask for nothing until there is a version I can play."
- **Feedback prompt**: one issue per message, with a screenshot, where on screen, what was expected and what happened, and the save state or steps to reproduce.
- **Pixel sprite prompt (dedicated tool)**: subject and pose only ("factory worker in blue overalls carrying a crate"), with size, view, direction count, outline, shading and palette set as parameters, and the project's style anchor passed as the reference. No style adjectives in the text.
- **Tileset prompt**: lower terrain and upper terrain described separately and concretely ("worn concrete factory floor" / "steel grating walkway"), tile size fixed, chained from the previous tileset's base tile id.
- **Music prompt**: "Calm, steady instrumental loop for a factory-building game. [genre], [BPM], [key]. [Instrument: role], [instrument: role]. Seamless loop, no intro or outro, no vocals. [length] seconds."
- **SFX prompt**: one sound per request, as action plus material plus space ("small metal marble dropping into a tin tray, close, dry room"), 0.3 to 2 seconds for UI and machine one-shots, loop option on for conveyor and furnace ambience.
- The strongest single practice across every source is the same: let the agent see the running game (state as text plus screenshots) after every change, and have a human play it regularly. Everything else is secondary.

### Gaps
- No primary prompting guide was read for Suno, Stable Audio, Midjourney, Nano Banana or GPT Image; guidance for the latter two comes from community snippets.
- AGENTS.md-specific guidance was not gathered; the instruction-file advice is from Anthropic's Claude Code documentation only.
- None of the prompt patterns above was run in this research, and no evidence was found of anyone publishing a tested prompt pack for a pixel factory or tycoon game.
- First-hand long-form post-mortems of 2D pixel games built with coding agents in 2026 were not found within the search budget.
