# Technology stack for a 2D pixel-art factory/tycoon simulation (web build + Google Play), researched 17 December 2026

Labels used below:
- **[measured]**: measured or tested by this researcher in the Linux research container on 17 Dec 2026, against the cited URL.
- **[snippet]**: seen only in a search-result summary; the page itself was not opened.
- **[unverified]**: background knowledge that was not confirmed against a source in this session.

The web-search quota ran out part-way through. Later evidence comes from pages fetched directly by URL and from package registries, so coverage of forums such as Reddit is thin.

## 1. Engine and framework comparison (versions and licensing as of late 2026)

### Takeaway
Recommended stack: Phaser 4.3 + TypeScript + Vite, with the simulation written as engine-independent TypeScript, shipped as the web build and wrapped for Google Play with Capacitor. Fallback: Godot 4.8 (GDScript, Compatibility renderer), triggered if an early benchmark on a low-end phone fails inside the Android WebView. Licence cost rules nothing out; the deciding factors are fit with a cloud-based coding agent, download size, and low-end Android behaviour. Unity, Unreal and Blender are not required.

### Cited Findings

#### Agent environment (direct tests, 17 Dec 2026)
- [measured] Container toolchain: Node v22.23.5, npm 10.9.9, OpenJDK 21.0.13, Gradle 8.14.3, Python 3.13.18, 4 CPU cores, 15 GB RAM. `xvfb-run`, libGL, libX11 and libvulkan are installed. No Android SDK variables are set, there is no `godot`, `aseprite`, `blender` or `adb` on PATH, and `/dev/kvm` does not exist. (Direct observation; no URL.)
- [measured] Reachable from the container: npm, PyPI, the Android SDK repository, Google Maven, Gradle distributions and plugin portal, Maven Central, nodejs.org/dist, raw.githubusercontent.com, d.defold.com, download.blender.org, Flutter release storage, pub.dev and NuGet. `api.github.com` returned HTTP 403. — [Android repository](https://dl.google.com/android/repository/repository2-3.xml); [Gradle distributions](https://services.gradle.org/distributions/); [npm](https://registry.npmjs.org/phaser/latest)
- [measured] The Godot 4.8 Linux editor downloaded completely (66,987,858 bytes, HTTP 200) from both the GitHub release asset and the official download service. The official service redirects to a non-GitHub object-storage host (`godot-releases.nbg1.your-objectstorage.com`). The brief says GitHub release downloads are blocked by default for the coding agent, so this needs re-testing there. — [GitHub asset](https://github.com/godotengine/godot-builds/releases/download/4.8-stable/Godot_v4.8-stable_linux.x86_64.zip); [official download](https://downloads.godotengine.org/?version=4.8&flavor=stable&slug=linux.x86_64.zip&platform=linux.64)

#### Godot 4.x
- Latest stable is Godot 4.8, released 10 December 2026. Other 2026 releases: 4.6 (26 January), 4.7 (18 June), 4.7.1 (14 July), 4.7.2 (18 August), 4.6.3 (20 May), 4.5.2 (19 March), 3.6.3 (22 August). — [Godot download archive](https://godotengine.org/download/archive/)
- Licence text is the MIT-style "Permission is hereby granted, free of charge" grant; no fees or royalties. — [Godot LICENSE.txt](https://raw.githubusercontent.com/godotengine/godot/4.8-stable/LICENSE.txt)
- Web export uses WebGL 2.0 and the Compatibility renderer only; Forward+, Mobile and WebGPU are not available on web. Single-threaded export has been the default since 4.3. The docs say WebAssembly is slower than native code and that native Android and iOS exports perform better, and they warn of Safari WebGL 2.0 issues. — [Exporting for the Web (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html)
- C# projects in Godot 4 cannot be exported to the web. Android and iOS C# support has existed since 4.2 but is described as experimental. Godot 4.8 requires .NET 10. — [C# basics (4.8 docs source)](https://raw.githubusercontent.com/godotengine/godot-docs/4.8/tutorials/scripting/c_sharp/c_sharp_basics.rst); [Godot 4.8 release page](https://godotengine.org/releases/4.8/)
- [measured] Official 4.8 web template (single-threaded, release): `godot.wasm` is 32.01 MB raw and 9.52 MB with gzip -9; `godot.js` is 0.28 MB. This is engine only, before game data. — [Godot 4.8 export templates](https://downloads.godotengine.org/?version=4.8&flavor=stable&slug=export_templates.tpz&platform=templates)
- [measured] Official 4.8 Android release template: `libgodot_android.so` is 65.17 MB raw / 23.45 MB compressed for arm64-v8a and 67.39 MB / 25.09 MB for armeabi-v7a; `classes.dex` is 5.14 MB / 1.79 MB. The full template archive is 1,351,038,273 bytes. — [Godot 4.8 export templates](https://downloads.godotengine.org/?version=4.8&flavor=stable&slug=export_templates.tpz&platform=templates)
- A vendor comparison of empty projects gives Godot 4.7.1 at 25.29 MB for Android arm64 and 6.68 MB for compressed HTML5. The page labels the HTML5 figure as Brotli in the table and gzip in the footnote. — [Defold product page](https://defold.com/product/)
- Android export: OpenJDK 17 is recommended; the SDK command is `android sdk install platform-tools build-tools/36.1.0 platforms/android-36 cmdline-tools/latest ndk/29.0.14206865 cmake/3.22.1`; an AAB requires the Gradle build; release keystore settings can be supplied through `GODOT_ANDROID_KEYSTORE_RELEASE_PATH`, `_USER` and `_PASSWORD` environment variables. — [Exporting for Android (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html)
- Godot 4.8 Android build defaults: minSdk 24, targetSdk 36, compileSdk 36, Android Gradle Plugin 8.13.2, NDK 29.0.14206865, Java 17. — [Godot 4.8 config.gradle](https://raw.githubusercontent.com/godotengine/godot/4.8-stable/platform/android/java/app/config.gradle)
- Command-line export works headless: `godot --headless --export-release "Linux/X11" /var/builds/project`. `--headless` is "required on platforms that do not have GPU access" such as CI. Unknown arguments are silently ignored. — [Command line tutorial (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html)
- Renderers: Compatibility is the "least advanced renderer, suited for low-end desktop and mobile platforms"; Mobile is the default on mobile platforms and needs Vulkan, Direct3D 12 or Metal. In Compatibility, glow is supported but the 2D HDR viewport, particle trails and light projector textures are not. — [Renderers (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html)
- Monetisation plugins: a first-party GodotGooglePlayBilling plugin exists, and the Poing Studios AdMob plugin covers banner, interstitial, rewarded, native and app-open ads with UMP consent and mediation on Android and iOS for Godot 4.5+. — [Android in-app purchases (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/platform/android/android_in_app_purchases.html); [godot-admob-plugin README](https://raw.githubusercontent.com/poingstudios/godot-admob-plugin/master/README.md)
- 2026 changes: 4.6 added Android Gradle builds from the Android editor and crash fixes for some Mali and Adreno GPUs; 4.7 added a per-platform export-template downloader, a built-in `VirtualJoystick` node and Perfetto tracing on Android; 4.8 added an Android SDK Manager, AAR export and automatic font fitting for labels. — [Godot 4.6](https://godotengine.org/releases/4.6/); [Godot 4.7](https://godotengine.org/releases/4.7/); [Godot 4.8](https://godotengine.org/releases/4.8/)
- Showcase titles include Slay the Spire 2, Brotato, Dome Keeper, Halls of Torment, Cassette Beasts, Buckshot Roulette, Until Then, Of Life and Land and City Game Studio. Titles marked for mobile include Luck be a Landlord, Usagi Shima, Bricks Breaker RPG and Callbreak. The page does not state genres. — [Godot showcase](https://godotengine.org/showcase/)
- Scenes and resources are text files (`.tscn`, `.tres`) that tools can parse and analyse without the editor. — [godot-forge README](https://raw.githubusercontent.com/gregario/godot-forge/main/README.md)

#### Phaser (v3.9x and v4)
- Latest release is Phaser v4.3.0 "Arrakis", 10 December 2026, MIT licensed. — [Phaser download page](https://phaser.io/download/stable)
- Phaser 4.0.0 was published on 10 April 2026. The last Phaser 3 release on npm is 3.90.0, published 23 May 2025. Stable v4 releases so far: 4.0.0, 4.1.0, 4.2.0, 4.2.1, 4.3.0. — [npm registry: phaser](https://registry.npmjs.org/phaser)
- Phaser 4 replaced the v3 pipelines with a render-node WebGL renderer, deprecated the Canvas renderer, and removed `Mesh`, `Plane`, `BitmapMask`, `Geom.Point` and `setTintFill()`. It added `SpriteGPULayer`, `TilemapGPULayer`, unified filters, `smoothPixelArt`, and compact PCT atlases; `roundPixels` now defaults to `false`. — [Phaser 4.0.0 changelog](https://raw.githubusercontent.com/phaserjs/phaser/HEAD/changelog/v4/4.0/CHANGELOG-v4.0.0.md)
- Phaser describes migration from v3 as "a few hours of work" for games using the standard API; custom pipelines and shaders need more. — [Phaser 3 vs Phaser 4](https://phaser.io/news/2026/05/phaser-3-vs-phaser-4)
- [measured] Bundle sizes from the npm tarballs: Phaser 4.3.0 `phaser.min.js` is 1,561 kB raw / 408 kB gzip; Phaser 3.90.0 is 1,196 kB / 315 kB. — [npm registry: phaser](https://registry.npmjs.org/phaser)
- Rendering budgets from Phaser's own guide: keep draw calls "to a few hundred per frame at most"; default batch is 16,384 quads; `autoMobileTextures` limits mobile batches to one texture, and 20,000 Images spread over 8 textures produced 20,000 draw calls on a mobile device. — [Phaser 4 rendering concepts](https://phaser.io/tutorials/phaser-4-rendering-concepts)
- `SpriteGPULayer` "draws huge numbers of mostly static quads: a million small ones in a single draw call", at 168 bytes per member; changing members costs a buffer upload. — [Phaser 4 rendering concepts](https://phaser.io/tutorials/phaser-4-rendering-concepts)
- Shipped examples: Vampire Survivors was built on Phaser before version 1.6; Gate Militia (Phaser 3.90.0 + Capacitor 8) launched on Google Play in April 2026; Fuel Field (Phaser 3 + Capacitor) is on Google Play and iOS. — [Wikipedia: Vampire Survivors](https://en.wikipedia.org/wiki/Vampire_Survivors); [Gate Militia](https://phaser.io/news/2026/06/gate-militia-math-gate-army-shooter-built-with-phaser-now-on-google-play); [Fuel Field](https://phaser.io/news/2026/07/fuel-field-phaser-roguelite-interview)

#### Capacitor, Trusted Web Activity and PWA wrapping
- Capacitor 9.0.0 was published 30 November 2026 and 9.2.0 on 11 December 2026. Capacitor 8.0.0 dates from 8 December 2025 and is still patched (8.7.1 on 11 December 2026). MIT licensed. — [npm registry: @capacitor/core](https://registry.npmjs.org/@capacitor/core)
- Capacitor 9 needs Node 24+, Android Studio 2026.1.4+, minSdk 26, compile/target SDK 37, Gradle 9.8.2 and AGP 9.4.1; release builds run R8 by default. — [Updating to Capacitor 9](https://capacitorjs.com/docs/updating/9-0)
- Capacitor 8 needs Node 22+, minSdk 24, compile/target SDK 36, Gradle 8.14.3 and AGP 8.13.0. — [Updating to Capacitor 8](https://capacitorjs.com/docs/updating/8-0)
- [measured] `@capacitor/cli` declares `node >=22.0.0` for 8.7.1 and `node >=24.0.0` for 9.2.0, so the container's Node 22 runs Capacitor 8 but not 9. — [npm registry: @capacitor/cli](https://registry.npmjs.org/@capacitor/cli)
- Capacitor's official games guide names Phaser as the engine example and claims "broad support for WebGL and canvas rendering"; it gives no benchmarks. — [Capacitor games guide](https://capacitorjs.com/docs/guides/games)
- Monetisation and analytics plugins are current on npm: `@capacitor-community/admob` 9.1.0 (16 December 2026, needs Capacitor 9; 8.5.1 from 28 November 2026 exists for Capacitor 8), `@revenuecat/purchases-capacitor` 15.3.1 (Capacitor 8+), `@capgo/native-purchases` 9.0.1 (Capacitor 9), `cordova-plugin-purchase` 13.20.1, `@capacitor-firebase/analytics` 9.0.0 (Capacitor 9). — [admob](https://registry.npmjs.org/@capacitor-community/admob); [RevenueCat](https://registry.npmjs.org/@revenuecat/purchases-capacitor); [native-purchases](https://registry.npmjs.org/@capgo/native-purchases); [Firebase analytics](https://registry.npmjs.org/@capacitor-firebase/analytics)
- Trusted Web Activity: Bubblewrap CLI is at 1.28.1 (1 December 2026). In-app purchases go through the Digital Goods API plus Payment Request API (Chrome 101+), need Digital Asset Links and a backend that acknowledges purchases within three days. The page does not cover ads. — [npm registry: @bubblewrap/cli](https://registry.npmjs.org/@bubblewrap/cli); [Play Billing in a TWA](https://developer.chrome.com/docs/android/trusted-web-activity/receive-payments-play-billing)

#### PixiJS v8, Kaplay, Excalibur.js
- PixiJS 8.23.0 was published 11 November 2026, MIT; v8.0.0 dates from 5 March 2024. The project announced "PixiJS 3D" on 12 November 2026. — [npm registry: pixi.js](https://registry.npmjs.org/pixi.js); [PixiJS blog](https://pixijs.com/blog)
- [measured] `pixi.min.js` 8.23.0 is 913 kB raw / 255 kB gzip. — [npm registry: pixi.js](https://registry.npmjs.org/pixi.js)
- Kaplay's latest stable, 3001.0.19, was published 15 June 2025; the `next` tag is 4000.0.0-alpha.28. MIT. The site describes a component-based "friendly API" for web games and does not mention native mobile export. [measured] bundle is 189 kB raw / 70 kB gzip. — [npm registry: kaplay](https://registry.npmjs.org/kaplay); [kaplayjs.com](https://kaplayjs.com/)
- Excalibur reached v1.0.0 in November 2026 (announcement dated 11 November; npm publish 8 November); 1.0.1 followed on 13 November. BSD-2-Clause, TypeScript, with 2D lighting, serialization, a CLI and a `pixelArt: true` mode; it promises semantic versioning from v1. [measured] bundle is 789 kB raw / 183 kB gzip. — [Excalibur blog](https://excaliburjs.com/blog); [npm registry: excalibur](https://registry.npmjs.org/excalibur)

#### Defold
- Defold 1.14.2 is dated 10 December 2026; the site says a new release ships every month and that the engine is free with no royalties or runtime fee. — [defold.com](https://defold.com/); [Defold stable info](https://d.defold.com/stable/info.json)
- The licence is the source-available "Defold License Version 1.0, May 2020". — [Defold LICENSE.txt](https://raw.githubusercontent.com/defold/defold/dev/LICENSE.txt)
- Empty-project release sizes: 2.56 MB on Android arm64 and 0.83 MB for compressed HTML5, against 31.75 MB / 11.73 MB for Unity 6.5 and 25.29 MB / 6.68 MB for Godot 4.7.1. — [Defold product page](https://defold.com/product/)
- Logic is written in Lua (optionally typed via Teal); all project data is stored in text files, which the vendor says suits version control and AI-assisted workflows. Built-in IAP APIs cover Google, Apple, Amazon and Facebook, with AdMob, IronSource and Firebase Analytics integrations. The vendor claims it "renders tens of thousands of game objects without flinching" but gives no figures on the page. — [Defold product page](https://defold.com/product/)

#### Unity 6
- Unity 6.3 LTS is the latest LTS, supported until December 2027; Unity 6.0 LTS support ended in October 2026. A vendor comparison references Unity 6.5 (6000.5.7f1), so update releases have reached at least 6.5. — [Unity 6 support](https://unity.com/releases/unity-6/support); [Defold product page](https://defold.com/product/)
- The Runtime Fee was cancelled on 12 September 2024. Unity Personal stayed free with its ceiling doubled to $200,000 revenue and funding, and the splash screen became optional for Unity 6 games. Pro rose 8% to $2,200 per seat per year and Enterprise 25%, from 1 January 2025. Unity committed to consider price rises only once a year. — [Unity: canceling the Runtime Fee](https://unity.com/blog/unity-is-canceling-the-runtime-fee)
- Current pricing page: Personal is free under $200K; Pro is $210 per month or "from $2,310.00 /yr"; Enterprise is custom and required above $25M. — [Unity pricing updates](https://unity.com/products/pricing-updates)
- [snippet] A 5% Pro and Enterprise increase took effect on 12 January 2026, which matches the $2,310 figure. — [80.lv](https://80.lv/articles/unity-announces-its-upcoming-2026-price-changes)

#### GameMaker, Construct 3, Cocos Creator
- GameMaker is free for non-commercial use; the commercial Professional licence is a one-time $99.99; console export needs the Enterprise subscription. Mobile, web and GX.games export are included in every tier. — [GameMaker licences](https://gamemaker.io/en/get)
- Construct 3 is subscription-based. The free edition is capped at 50 events and 2 layers and exports HTML5 only; Android APK export needs a paid plan, and the Personal plan may not be bought by registered businesses. — [Construct 3 plans](https://www.construct.net/en/make-games/buy-construct)
- The newest Cocos Creator listed is 3.8.8, released 16 December 2025, with release notes mentioning Android 16 KB page support and WebGL2/WebGPU rendering. Only the first part of that long page was read. — [Cocos Creator downloads](https://www.cocos.com/en/creator-download)

#### Flutter + Flame, libGDX, LÖVE, MonoGame, Bevy
- Flutter stable is 3.50.3 (10 December 2026, Dart 3.14.3). Flame is 1.38.2 (27 August 2026), MIT, needing Flutter 3.41+. — [Flutter releases](https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json); [pub.dev: flame](https://pub.dev/api/packages/flame); [Flame LICENSE](https://raw.githubusercontent.com/flame-engine/flame/main/LICENSE)
- libGDX 1.14.1 and 1.14.2 were released on 28 May 2026; Apache 2.0. Its showcase includes Mindustry (conveyor-belt supply chains), Sandship (mobile factory management), Shattered Pixel Dungeon, Slay the Spire and Unciv. — [libGDX news](https://libgdx.com/news/); [libGDX showcase](https://libgdx.com/showcase/); [libGDX LICENSE](https://raw.githubusercontent.com/libgdx/libgdx/master/LICENSE)
- LÖVE's current download is 11.5, zlib licensed, for Windows, macOS, Linux, Android and iOS; the site lists no web target. — [love2d.org](https://love2d.org/)
- MonoGame 3.8.6.1 was released 6 November 2026; 3.8.7-preview.1 (5 December 2026) adds web support. Licence is Ms-PL. — [MonoGame blog](https://monogame.net/blog/); [MonoGame LICENSE](https://raw.githubusercontent.com/MonoGame/MonoGame/develop/LICENSE.txt)
- Bevy shipped three releases in 2026: 0.18 (13 January), 0.19 (19 June) and 0.20 (8 October); crates.io lists 0.20.1 from 28 October. — [Bevy news](https://bevy.org/news/); [crates.io: bevy](https://crates.io/api/v1/crates/bevy)

#### Web toolchain versions (npm, 17 Dec 2026)
- TypeScript 7.0.2 (8 July 2026), Vite 8.4.4 (15 December 2026), Vitest 5.1.2, Playwright 1.66.0 (10 December 2026). — [typescript](https://registry.npmjs.org/typescript); [vite](https://registry.npmjs.org/vite); [vitest](https://registry.npmjs.org/vitest); [@playwright/test](https://registry.npmjs.org/@playwright/test)

#### What changed during 2026 (summary of the dated items above and in later sections)
- Godot shipped three feature releases: 4.6 (26 January), 4.7 (18 June) and 4.8 (10 December). — [Godot download archive](https://godotengine.org/download/archive/)
- Phaser 4.0.0 arrived on 10 April 2026 with a new renderer and reached 4.3.0 on 10 December; Phaser also launched a hosted Game Agent on a separate AI-oriented framework on 30 June. — [npm registry: phaser](https://registry.npmjs.org/phaser); [Phaser Game Agent](https://phaser.io/news/2026/06/phaser-game-agent)
- Capacitor 9.0.0 (30 November 2026) raised requirements to Node 24, minSdk 26, target SDK 37 and AGP 9. — [Updating to Capacitor 9](https://capacitorjs.com/docs/updating/9-0)
- Excalibur reached 1.0 in November 2026; MonoGame published a web-capable preview on 5 December 2026; Bevy went from 0.18 to 0.20. — [Excalibur blog](https://excaliburjs.com/blog); [MonoGame blog](https://monogame.net/blog/); [Bevy news](https://bevy.org/news/)
- Unity released an official MCP server in beta (11 May 2026) and an official Claude Code plugin (9 September 2026); Unity 6.0 LTS support ended in October 2026. — [Unity blog: MCP](https://unity.com/blog/unity-ai-mcp-how-to-get-started); [Unity blog: Claude Code plugin](https://unity.com/blog/unity-plugin-for-claude-code); [Unity 6 support](https://unity.com/releases/unity-6/support)
- Google Play began requiring target API 36 on 31 August 2026, retired Play Billing Library 7 for new submissions on the same date, and set 1 February 2027 as the cut-off for 16 KB page support. — [Target API level requirements](https://support.google.com/googleplay/android-developer/answer/11926878?hl=en); [Play Billing deprecation FAQ](https://developer.android.com/google/play/billing/deprecation-faq); [16 KB page sizes](https://developer.android.com/guide/practices/page-sizes)

### Inferences

#### Comparison matrix (researcher's judgement, built on the findings above and on Q2 to Q7)

| Option | Pixel-perfect 2D | Low-end Android | Package size | Web share link | Ads / IAP | Text files + CLI for agents | AI familiarity | Main risk |
|---|---|---|---|---|---|---|---|---|
| Phaser 4 + TS + Capacitor | Good (`pixelArt`, integer zoom) | Unproven; WebView variance | Very small (0.4 MB engine gzip; APK size not measured) | Best | Current npm plugins | Best: all text, all npm | Strong for JS/TS and Phaser 3; Phaser 4 is new | WebView performance on entry phones |
| PixiJS 8 + Capacitor | Good | As above | Smallest web bundle of the three big libraries | Best | Same Capacitor plugins | Best | Strong | Must write scenes, input, audio yourself |
| Kaplay / Excalibur | Good | As above | Small | Good | Same Capacitor plugins | Good | Weaker | Kaplay stable line unchanged since June 2025; Excalibur 1.0 is weeks old |
| Godot 4.8 (GDScript) | Very good (integer scale, snapping) | Native; mixed forum reports | ~25 MB engine per ABI | Works, ~9.5 MB gzip engine | First-party billing, community AdMob | Good: text scenes, headless export | Moderate; agents confuse Godot 3 and 4 | Agent visual loop and engine downloads in the container |
| Defold | Good | Native, tiny engine | 2.56 MB | Excellent (0.83 MB) | Built-in IAP, AdMob | Good: text files | Weak (small community) | Agents will need docs for nearly everything |
| Unity 6.3 LTS | Good | Native | ~32 MB | Heavy (~11.7 MB) | Strongest ecosystem | Poor fit: editor, licence activation | Strong C# | Editor-centric workflow in a headless container |
| Unreal 5 | Poor fit | Heavy | Largest | Not practical | Available | Poor | Moderate | Wrong tool for 2D pixel art |
| GameMaker / Construct 3 | Good | Adequate | Moderate | Good | Available | Poor: GUI-first tools | Weak to moderate | Agents cannot drive the editor |
| Flutter + Flame | Adequate | Native | Moderate | Adequate | Good (Flutter plugins) | Good | Moderate | Small game community |
| libGDX | Good | Proven (Mindustry, Sandship) | Small | Weak | Community | Good | Moderate | Web target is the weak point |
| LÖVE / MonoGame / Bevy | Good | Varies | Small to moderate | Weak or preview-only | Weak | Good | Mixed | Mobile or web is second-class; Bevy breaks API three times a year |

- The ratings for Unreal, GameMaker, Construct, Flame, LÖVE and Bevy rest partly on background knowledge rather than on pages opened in this session.

#### Recommendation
- Primary: Phaser 4.3.x (pinned), TypeScript 7, Vite 8, Vitest for simulation tests, Playwright for browser tests, and Capacitor for the Android build. Start on Capacitor 8.7.x, because it runs on the container's Node 22 and targets API 36, which is what Google Play currently requires. Move to Capacitor 9 (Node 24) when ads, purchases and analytics are added, since those plugins' newest lines need it.
- The reasons are concrete. Every dependency installs from npm, which the agent can reach by default. The engine download is about 0.4 MB gzip against 9.5 MB for Godot's web runtime, which matters for a link opened from social media on mobile data. The agent's test browser (headless Chromium) is the same engine family as the Android WebView, so what the agent tests is close to what ships. Hindi text is shaped by the browser.
- Keep the simulation free of Phaser imports. That makes it testable in Node, usable for offline fast-forward, and portable: if the renderer has to change, a deterministic test suite can verify a port.
- Fallback: Godot 4.8 with GDScript and the Compatibility renderer for both Android and web. Switch if the benchmark in Q2 fails on a low-end phone inside the Capacitor shell, or if WebView-specific defects cannot be contained. Costs: a 25 MB engine per ABI, a roughly 9.5 MB gzip web runtime, a less proven agent visual loop, and a simulation rewrite in GDScript.
- Intermediate step before the fallback: if rendering (not JavaScript) is the bottleneck, move marble drawing to `SpriteGPULayer` or swap the renderer for PixiJS inside the same TypeScript project.
- Second fallback if both size and low-end performance become critical: Defold, accepting that agents know its Lua API least well.
- Unity is only worth choosing if the project later needs its ad-mediation ecosystem or a hired Unity team. Unreal has no advantage for this game.

### Gaps
- Unreal Engine 5 licensing and Paper2D status could not be verified: the licence page returned HTTP 403 and the Paper 2D documentation page returned no content. Background knowledge (5% royalty above $1M lifetime gross per title; Paper2D receiving little development) is unverified.
- Exact current versions were not confirmed for GameMaker, Construct 3, FNA and the newest Unity update release.
- No source was opened for notable shipped games on GameMaker, Construct, Cocos, Flame, LÖVE, MonoGame/FNA or Bevy.
- The baseline APK/AAB size of an empty Capacitor app was not measured.
- Cocos ownership or licence changes in 2025 to 2026 were not checked; only the download page was read.
- "How well AI models know each API" has no direct benchmark outside Godot (see Q3); the matrix column is judgement.

## 2. Real-world limits of WebView/Capacitor games on low- and mid-range Android phones; the Vampire Survivors story; Godot on the same devices

### Takeaway
No published benchmark for Phaser or WebView games on India-class phones was found, so this risk has to be settled by the project's own test on a real device. The evidence that exists is mixed: the best-known Phaser game moved to Unity before reaching phones and consoles, small Phaser + Capacitor games do ship on Google Play, and forum reports show Godot's Compatibility renderer is not automatically fast on cheap hardware either.

### Cited Findings

#### Vampire Survivors: Phaser to Unity
- The game used Phaser before version 1.6 and Unity from 1.6 onwards. A March 2022 roadmap planned a port to an "industry-standard" engine to improve performance. — [Wikipedia: Vampire Survivors](https://en.wikipedia.org/wiki/Vampire_Survivors)
- The tech director called the launch version "basically a browser game" that "wasn't running very well on platforms different to PC". The team kept two engines in parallel, building features in the PC version and "replicating it in the new engine", with save continuity as a priority. — [Xbox Wire, 13 April 2023](https://news.xbox.com/en-us/2023/04/13/vampire-survivors-dlc-2-launch/)
- The PC switch to Unity was set for 17 August 2023; by then the new engine was already the one used on mobile and Xbox. The article notes the game slows as sprites and weapon effects pile up in long runs. No benchmark figures were published. — [PC Gamer, 12 July 2023](https://www.pcgamer.com/vampire-survivors-set-for-hefty-fps-boost-as-its-new-engine-finally-gets-a-release-date-its-like-a-completely-different-game)
- Coverage described the change as "from Phaser to Unity", bringing better cross-platform support and "big performance improvements", again without numbers. — [GamingOnLinux, 12 July 2023](https://www.gamingonlinux.com/2023/07/vampire-survivors-switching-to-new-game-engine-on-august-17)
- A later headline quotes the developer, asked if he would use Unity again: "lol no thank you!". Only the headline was retrievable. — [GamesRadar](https://www.gamesradar.com/vampire-survivors-dev-asked-if-hell-ever-use-unity-again-lol-no-thank-you)

#### Counter-examples: web-technology games on Google Play
- Gate Militia runs Phaser 3.90.0 "vendored locally without a bundler" inside Capacitor 8, launched on Google Play in April 2026, requires Android 7.0+, works offline and grants offline income for up to 8 hours. Its published lessons concern Phaser scaling quirks, not device performance. — [Phaser news, 3 July 2026](https://phaser.io/news/2026/06/gate-militia-math-gate-army-shooter-built-with-phaser-now-on-google-play)
- Fuel Field, a solo Phaser 3 + Capacitor game, reports that the hard parts were UI scaling across phones and Google Play's tester rule, which delayed release by several months. It gives no performance data. — [Phaser news, July 2026](https://phaser.io/news/2026/07/fuel-field-phaser-roguelite-interview)
- Two developers in a March 2026 forum thread said they shipped Phaser games using Cordova rather than Capacitor. — [Phaser forum, March 2026](https://phaser.discourse.group/t/phaser-3-capacitor-android-apk-white-screens-texture-rendering-failures-and-orientation-issues/15571)

#### Problem reports
- A Phaser 3.87 board game in an Android WebView showed jerky tweens on a Samsung Galaxy M04. A 30 fps target and smaller assets helped only partly; a Phaser maintainer said many simultaneous tweens "shouldn't be a problem even on low-end devices" and suspected another cost such as texture changes. No fix was confirmed. — [Phaser forum, December 2024](https://phaser.discourse.group/t/performance-issues-in-low-end-mobile-devices/15002)
- A Phaser 3 + Capacitor game with a 2560×1440 canvas and 2048×2048 multi-atlases lagged, froze and showed white textures in the APK while running smoothly in desktop browsers. The thread ended unresolved; advice included using relative asset URLs. — [Phaser forum, March 2026](https://phaser.discourse.group/t/phaser-3-capacitor-android-apk-white-screens-texture-rendering-failures-and-orientation-issues/15571)
- In a long-running Capacitor discussion (2020 to 2024), users report Android WebView apps running slower than iOS or the browser. One user found that enabled accessibility services "will bring WebView apps to their knees", citing a Chromium bug; another found the installed PWA performed better. Maintainers did not confirm a cause. — [Capacitor discussion #3899](https://github.com/ionic-team/capacitor/discussions/3899)
- Multi-texture batching once crippled mobile WebGL in Phaser: an iPhone SE handled 5,248 texture binds at 60 fps in v3.24, 192 in v3.50 and 15,104 in v3.60 after the single-texture Mobile Pipeline. Phaser 4 keeps one texture per batch on mobile by default. — [Phaser 3.60 mobile performance notes](https://unpkg.com/phaser@4.2.1/changelog/v3/3.60/MobilePerformance.md); [Phaser 4 rendering concepts](https://phaser.io/tutorials/phaser-4-rendering-concepts)
- [snippet] The Android WebView is Chromium-based and updates through the Play Store independently of the OS, so wrapper performance depends on the WebView's JavaScript and WebGL implementation rather than on the wrapper. — [abratabia.com](https://www.abratabia.com/native-wrappers/)

#### Godot Android exports on the same class of device
- Godot's default renderer on mobile is `mobile` (Vulkan); a 2D game for cheap phones must be switched to Compatibility. — [Godot 4.8 ProjectSettings reference](https://raw.githubusercontent.com/godotengine/godot/4.8-stable/doc/classes/ProjectSettings.xml); [Renderers (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html)
- A Godot 4.4.1 2D puzzle game on Compatibility took about 12 ms per frame to draw roughly 200 Control-node tiles, and a friend's lower-end phone ran at about 3 fps. Removing per-tile shaders and corner radius cut the frame to about 3 ms. — [Godot forum, April 2025](https://forum.godotengine.org/t/trying-to-improve-performance-of-2d-game-on-android/108481)
- A Godot 4.5.1 2D game on Compatibility started smooth on a 2022 Fire Tablet 8, fell to 30 fps and then froze; no cause was confirmed. One commenter said 60 fps on low-end Android "will be hard and also kill battery life". — [Godot forum, January 2026](https://forum.godotengine.org/t/poor-performance-on-android/130697)
- In 2023 an empty Godot 4.2 Compatibility project froze after the splash screen on one old test device, while a Godot contributor recommended Compatibility for mobile and called Vulkan on Android 7 to 8 "pretty broken". — [Godot forum, December 2023](https://forum.godotengine.org/t/godot-3-vs-godot-4-mobile-games/36251)
- Forum respondents said the widely shared "Godot is slow on Android" complaints came from 3D projects and that 2D games would not face the same issues. — [Godot forum, October 2025 to January 2026](https://forum.godotengine.org/t/now-im-worried-performance-on-android/124716)
- A practitioner guide sets a low-end 2D target of 2 to 3 GB RAM, Snapdragon 4-series or Helio G, Adreno 610 or Mali-G52, 720p, Android 10+, and suggests buying a used Galaxy A13, Redmi 9 or Realme C-series phone. Its budgets: under 200 draw calls is safe, over 500 risks thermal throttling, over 2,000 visible nodes slows culling, and thermal tests should run 15 to 20 minutes. — [Bugnet blog, 8 April 2026](https://bugnet.io/blog/how-to-test-your-godot-game-on-low-end-android-phones)
- Google's Android page on Godot renderers still describes GLES2 and GLES3 from Godot 3 and is out of date for Godot 4. — [Android developers: Godot renderer options](https://developer.android.com/games/engines/godot/godot-renderers)

#### India device context
- Android version share in India for November 2026: Android 16 at 38.01%, 15 at 19.06%, 14 at 9.35%, 13 at 9.55%, 12 at 6.56%, 11 at 6.14%. — [StatCounter](https://gs.statcounter.com/android-version-market-share/mobile-tablet/india)

### Inferences
- Vampire Survivors is weaker evidence against this project than it first looks. Its drivers were consoles, which have no browser runtime, and thousands of colliding enemies; its Phaser build never shipped on phones. A portrait tycoon with a few thousand small sprites and no physics is a lighter load.
- The reported WebView failures share causes that are avoidable by design: very large canvases, large multi-atlases, many textures per frame, and text or texture re-uploads. A pixel-art game can render to a canvas of roughly 180×320 to 360×640 and let the compositor scale it, which makes GPU fill cost very small.
- The remaining risk is CPU-side: JavaScript per-sprite overhead and garbage-collection pauses on Cortex-A53/A55-class cores. Typed arrays, object pooling, one atlas, and a single batched or GPU-layer draw for marbles are the mitigations.
- Proposed gate before committing: a stress scene with 3,000 moving sprites from one atlas, about 20 additive glow sprites and the HUD, run inside the Capacitor shell on a phone with 3 to 4 GB RAM and a Helio G or Unisoc chip for 20 minutes. Pass means a stable 30 fps at minimum, ideally 60, with no thermal collapse. These thresholds are this researcher's proposal.
- Since about 89% of Indian Android traffic is on Android 11 or newer, minSdk 24 (Capacitor 8, Godot 4.8) or 26 (Capacitor 9) excludes very few users.
- Godot would also need data-oriented drawing for thousands of marbles; neither stack gets that for free.

### Gaps
- No frame-rate measurements for Phaser, PixiJS or Godot on named MediaTek Helio or Unisoc devices were found.
- No data on WebView GPU blocklisting or software-rendering fallback rates on entry-level phones was found.
- The story that Idle Miner Tycoon began as an HTML5 game and was rewritten in Unity could not be confirmed.
- Melvor Idle's technology stack could not be confirmed.
- No chipset or RAM distribution for Indian phones was sourced; only Android version share.
- Whether Google Play policy treats a self-contained WebView game differently from a native one was not checked.

## 3. How AI coding agents perform with each engine in 2025 to 2026, and how an agent can see and test the running game

### Takeaway
Agents do best where they can run the game, capture frames and read errors without a human. The browser stack has the most complete loop today through Playwright; Godot works with extra setup; Unity has first-party agent tooling but needs a running, licensed Editor. The one peer-reviewed benchmark, on Godot, puts the best agent at 53.8% of tasks, with 2D-graphics tasks at 33% and visual feedback adding about 11 points.

### Cited Findings

#### Benchmarks
- GameDevBench (arXiv 2602.11103, submitted 11 February 2026, revised 30 June 2026) has 333 game-development tasks from web and video tutorials. The best agent and method solved 53.8%. Average success was 51.4% on gameplay tasks and 33.0% on 2D graphics tasks. Image and video feedback raised GPT-5.4 from 41.1% to 52.0%. — [arXiv abstract](https://arxiv.org/abs/2602.11103)
- [snippet] The benchmark is built from Godot 4 tutorials and was accepted at ICML 2026; an earlier version had 132 tasks. A third-party repository lists a newer run, "GPT 6 Astra (High)" with Codex and runtime video, at 229/333 (68.8%); this is unconfirmed. — [ICML 2026 poster](https://icml.cc/virtual/2026/poster/64919); [PMLR](https://proceedings.mlr.press/v306/chi26a.html); [third-party repository](https://gitee.com/ccran/gamedevbench)

#### Godot
- One MCP server's authors say AI assistants are "structurally bad at GDScript" because training data is "skewed towards Godot 3", producing `yield` instead of `await`, `KinematicBody` instead of `CharacterBody3D`, and `export var` instead of `@export var`. They give no measurements. The server offers eight tools including a GUT/GdUnit4 test runner, Godot 4 docs search, script and scene analysis, and a viewport screenshot. — [godot-forge README](https://raw.githubusercontent.com/gregario/godot-forge/main/README.md)
- The most widely listed Godot MCP server launches the editor, runs the project, captures debug output, creates scenes and adds nodes. Its README mentions no screenshot capability. — [Coding-Solo/godot-mcp README](https://raw.githubusercontent.com/Coding-Solo/godot-mcp/main/README.md)
- Package versions: `@coding-solo/godot-mcp` 0.1.1 (last modified 3 February 2026), `godot-mcp-enhanced` 0.41.2, `godot-forge` 0.1.4. The GDScript formatter and linter `gdtoolkit` 4.8.0 is on PyPI (13 December 2026). — [npm: godot-mcp](https://registry.npmjs.org/@coding-solo/godot-mcp); [npm: godot-mcp-enhanced](https://registry.npmjs.org/godot-mcp-enhanced); [PyPI: gdtoolkit](https://pypi.org/pypi/gdtoolkit/json)
- A practitioner reports capturing frames from Godot 4.6 with `godot --headless --path . -- --shot dusk`, waiting several frames before reading the viewport. Slim images still need libX11, libGL and libEGL, and a fresh checkout needs `godot --headless --import` first. — [nanlives.com](https://www.nanlives.com/blog/headless-godot-screenshots-for-agents)
- The official docs define `--headless` as `--display-driver headless --audio-driver Dummy` and also provide `--write-movie`, `--fixed-fps`, `--quit-after` and `--script`. — [Command line tutorial (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html)
- GUT runs from the command line with `godot -d -s --path "$PWD" addons/gut/gut_cmdln.gd`, returns exit code 0 or 1, and can write JUnit XML. GUT 9.x targets Godot 4.x. GdUnit4 is the alternative embedded framework. — [GUT command line](https://gut.readthedocs.io/en/latest/Command-Line.html); [GUT README](https://raw.githubusercontent.com/bitwes/Gut/main/README.md); [GdUnit4 README](https://raw.githubusercontent.com/MikeSchulze/gdUnit4/master/README.md)
- godogen is a set of skills for Claude Code, Codex and Antigravity covering Godot (C# or GDScript), Bevy, Babylon.js, three.js and HTML, with "headless capture to screenshots and video" and an asset-generation skill. — [godogen README](https://raw.githubusercontent.com/htdt/godogen/master/README.md)
- [snippet] Other community kits (godot-kit, godot-agent-kit, juffson/godot-agent) add run, screenshot and inspect loops, input simulation and GUT integration. — [godot-kit](https://github.com/someamount2190/godot-kit); [godot-agent-kit](https://github.com/Godot4-Addons/godot-agent-kit)

#### Phaser and browser games
- A May 2026 practitioner article says browser and Phaser games have the more complete automated loop because Playwright can start the dev server, interact and capture screenshots, while Godot needs more setup because the sandbox "cannot run a display server". It recommends 2D over 3D, one feature per prompt, and human playtesting for feel and audio. It reports no success rates. — [codex.danielvaughan.com](https://codex.danielvaughan.com/2026/05/10/codex-cli-game-prototyping-godot-phaser-browser-games-agent-skills/)
- Phaser publishes agent resources: skills installed with `npx skills add phaser.io`, a docs MCP server at `https://phaser.io/oss/docs/mcp` (`search_phaser_docs`, `read_phaser_doc`, `list_phaser_docs`), Markdown versions of every docs page, and over 2,000 Phaser 4 examples. — [phaser.io/llms.txt](https://phaser.io/llms.txt)
- Phaser's own hosted Game Agent (30 June 2026) runs on "Phaser AE", a separate framework "rebuilt from scratch specifically for an AI audience" under a Polyform Shield licence. Phaser says generic AI code generation often produces "hallucinated APIs". — [Phaser Game Agent](https://phaser.io/news/2026/06/phaser-game-agent)
- [snippet] Community skills pair Phaser with Playwright and recommend a deterministic mode: seed the random generator, freeze time, fix the viewport, fail on console errors. — [phaserjs-oakwoods](https://cdn.jsdelivr.net/gh/chongdashu/phaserjs-oakwoods@main/README.md)

#### Unity
- Unity's official MCP server (11 May 2026, beta) ships in the AI Assistant package, needs Unity 6+, a Unity Cloud project and a trial or subscription to Unity's AI tools, and connects agents to the running Editor for scene, script, console and component work. Named clients include Claude Code and Cursor. — [Unity blog: MCP](https://unity.com/blog/unity-ai-mcp-how-to-get-started)
- Unity's official plugin for Claude Code (9 September 2026) installs 29 skills, including 2D sprites and tilemaps, in-app purchases, LevelPlay ads and a `unity-cli` skill. Claude Code was the only supported agent at launch. — [Unity blog: Claude Code plugin](https://unity.com/blog/unity-plugin-for-claude-code)

### Inferences
- For this project the web stack gives the agent three cheap, layered checks: unit tests of the simulation in Node, Playwright runs against the built game in headless Chromium, and screenshots for visual review. All three run with what the container already has.
- Expose a small test hook in the game, for example a global object with the simulation state and a "step N ticks" function, so tests assert on state instead of guessing from pixels.
- With Godot, the same loop needs the engine binary, an import step, and either the headless viewport capture described by one practitioner or `xvfb-run` with software OpenGL. The container has `xvfb-run` and libGL, so this is plausible but untested.
- The benchmark result that 2D graphics tasks succeed far less often than gameplay tasks suggests the human director should review visuals and feel, while agents are trusted more for logic that tests can pin down.
- Phaser 4 postdates much model training data. Agents should be told to consult the installed skills and docs MCP for anything renderer-, filter- or scale-related, and the version should be pinned.

### Gaps
- No benchmark comparing agents across engines (Godot versus Phaser versus Unity) was found; GameDevBench covers Godot only.
- Whether `--headless` really returns rendered frames in Godot 4.8 inside a container without a GPU was not tested, and it conflicts with the usual expectation that headless mode does not render. It needs a five-minute check before relying on it.
- Reddit and Hacker News developer reports on Claude Code, Codex, Cursor or Gemini CLI with these engines were not retrieved because search quota ran out.
- No evidence was found on agent performance with Defold, GameMaker, Construct, libGDX or Flame.

## 4. Engineering patterns that matter for factory/tycoon simulations

### Takeaway
Run a deterministic fixed-tick simulation separate from rendering, store marbles and belt items in aggregated, data-oriented structures instead of one object each, and compute offline progress from wall-clock time rather than from the frame loop. Factorio and shapez both got their belt performance from the same idea: treat a run of belts as one line and store gaps between items.

### Cited Findings

#### Fixed timestep and determinism
- The standard loop adds real elapsed time to an accumulator and steps the simulation in fixed `dt` increments; "the renderer produces time and the simulation consumes it in discrete dt sized steps". Frame time should be clamped (the example uses 0.25 s) to avoid the "spiral of death", and rendering interpolates between the previous and current state. — [Fix Your Timestep, Glenn Fiedler, 2004](https://gafferongames.com/post/fix_your_timestep/)
- Godot's fixed tick defaults to 60 per second, CPU use "scales approximately with the physics tick rate", and at most 8 physics steps run per rendered frame by default to avoid the same spiral. Built-in physics interpolation is off by default. — [Godot 4.8 ProjectSettings reference](https://raw.githubusercontent.com/godotengine/godot/4.8-stable/doc/classes/ProjectSettings.xml); [Physics interpolation (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/physics/interpolation/physics_interpolation_introduction.html)

#### Belts and item flow
- Factorio originally moved "every item on every belt that can move", so 20,000 items meant 20,000 position updates per tick. The redesign merged adjacent belts into one transport line and stored "the distance between items" instead of coordinates, so a free-flowing line updates two integers. Item movement improved by "x50-100" and overall gains were expected "around x5-x10". — [Factorio Friday Facts #176](https://www.factorio.com/blog/post/fff-176)
- Once a belt compresses "it will stay that way forever", so the index of the last positive gap only decreases and can be cached, making the algorithm amortised constant time. Lines should be kept as long as possible; splitters break them. — [Factorio Friday Facts #176](https://www.factorio.com/blog/post/fff-176)
- shapez uses the same structure in JavaScript: a `BeltPath` "stores a path of belts, used for optimizing performance", holds items as `[distanceToNext, item]` pairs plus `spacingToFirstItem`, skips already-compressed items each tick, and merges or splits paths when belts are placed or removed. When drawing, it groups runs of identical, evenly spaced items into one cached sprite, and its simplified-belts mode draws a single item per path only while hovered. — [shapez belt_path.js](https://raw.githubusercontent.com/tobspr-games/shapez.io/master/src/js/game/belt_path.js)

#### Thousands of entities
- Godot's guidance: use servers for instances "in the thousands"; a MultiMesh "can draw up to millions of objects in one go" but has no per-instance culling; "for a few thousands, GDScript should be fine" while other languages suit millions. `MultiMeshInstance2D` exists for 2D. — [Using MultiMesh (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/performance/using_multimesh.html); [MultiMeshInstance2D reference](https://raw.githubusercontent.com/godotengine/godot/4.8-stable/doc/classes/MultiMeshInstance2D.xml)
- Godot batches up to 16,384 canvas item commands per draw call by default; Phaser 4's default batch is 16,384 quads. — [Godot 4.8 ProjectSettings reference](https://raw.githubusercontent.com/godotengine/godot/4.8-stable/doc/classes/ProjectSettings.xml); [Phaser 4 rendering concepts](https://phaser.io/tutorials/phaser-4-rendering-concepts)
- A typed-array entity-component library, `bitecs` 0.4.0, is available on npm (MPL-2.0). — [npm: bitecs](https://registry.npmjs.org/bitecs)

#### Economy maths, big numbers and offline progress
- Idle-game costs grow exponentially while production grows linearly: `cost_next = cost_base × rate^owned` and `production_total = (production_base × owned) × multipliers`. Bulk cost is `b × r^k × (r^n − 1) / (r − 1)` and the maximum affordable is `floor(log_r(c(r − 1) / (b × r^k) + 1))`. The worked example uses a growth rate of 1.07. — [The Math of Idle Games, Part I, Anthony Pecorella, 2016](https://www.gamedeveloper.com/design/the-math-of-idle-games-part-i)
- `break_infinity.js` handles numbers "up to as much as 1e9e15", trading accuracy for speed; Antimatter Dimensions' script time improved 4.5x after switching to it. Its successor `break_eternity.js` is at 2.2.2 (13 November 2026). — [break_infinity.js README](https://raw.githubusercontent.com/Patashu/break_infinity.js/master/README.md); [npm: break_eternity.js](https://registry.npmjs.org/break_eternity.js)
- A shipped Phaser + Capacitor game caps offline income at 8 hours while the app is closed. — [Gate Militia](https://phaser.io/news/2026/06/gate-militia-math-gate-army-shooter-built-with-phaser-now-on-google-play)
- Browsers pause background tabs, so per-frame processing stops; web saves depend on IndexedDB and can be blocked in incognito mode or third-party iframes. — [Exporting for the Web (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html)

#### Pathfinding, UI and localisation
- Godot ships `AStarGrid2D`, an A* implementation for 2D grids with heuristics, diagonal modes and a jumping mode. — [AStarGrid2D reference](https://raw.githubusercontent.com/godotengine/godot/4.8-stable/doc/classes/AStarGrid2D.xml)
- JavaScript grid pathfinding libraries on npm are old but available: `easystarjs` 0.4.4 and `pathfinding` 0.4.18 (both last modified 2022), `ngraph.path` 1.6.1 (2025). — [npm: easystarjs](https://registry.npmjs.org/easystarjs); [npm: pathfinding](https://registry.npmjs.org/pathfinding); [npm: ngraph.path](https://registry.npmjs.org/ngraph.path)
- In Phaser, "Text (but not BitmapText) uploads a whole new texture every time it changes", so frequently changing counters should not be canvas Text objects. — [Phaser 4 rendering concepts](https://phaser.io/tutorials/phaser-4-rendering-concepts)
- Godot's default text server "uses HarfBuzz, ICU and SIL Graphite to support BiDi, complex text layouts and contextual OpenType features"; the fallback server without complex layout is not part of official binaries. — [TextServerAdvanced reference](https://raw.githubusercontent.com/godotengine/godot/4.8-stable/modules/text_server_adv/doc_classes/TextServerAdvanced.xml); [TextServerFallback reference](https://raw.githubusercontent.com/godotengine/godot/4.8-stable/modules/text_server_fb/doc_classes/TextServerFallback.xml)
- Godot supports BMFont `.fnt` and image fonts, but dynamic fonts "support some advanced features that bitmap fonts cannot support, such as ligatures". — [Using fonts (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_fonts.html)
- Godot's default font covers only part of Latin-1; the docs suggest Noto fonts with fallbacks, `tr_n()` for plurals, pseudolocalization for layout testing, and note about 4 MB of ICU data for languages without spaces. — [Internationalizing games (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html)

#### Budgets
- Web game portals such as Poki recommend an initial download of no more than 5 MB; a 2017 study found each extra 6 MB of APK size cut install conversion by 1%. — [Defold size optimisation manual](https://defold.com/manuals/optimization-size/)
- Removing per-item shaders cut a Godot Android frame from about 12 ms to about 3 ms; the advice was to use `modulate` for simple colouring. — [Godot forum, April 2025](https://forum.godotengine.org/t/trying-to-improve-performance-of-2d-game-on-android/108481)

### Inferences
- A marble moving along a roller, chute or belt is a belt item. Model each conveyor segment as a path with gaps, as Factorio and shapez do, and derive sprite positions only for what is on screen. Marbles in free fall or in a bucket can be counters with a few decorative sprites.
- Tick the simulation at a low fixed rate, for example 10 to 20 ticks per second, and interpolate visuals. Tycoon logic does not need 60 Hz, and CPU cost scales with tick rate.
- Offline progress should not replay the frame loop. Two workable designs: a closed-form estimate from steady-state production rates and bottlenecks, capped at a fixed number of hours; or a bounded fast-forward that calls the same tick function with a coarser step. Closed-form is cheaper and predictable; fast-forward stays faithful when buffers, breakdowns or worker schedules matter. A hybrid (fast-forward the first minutes, closed-form for the rest) is common practice, though no source for that was opened.
- Because background tabs and backgrounded WebViews stop running, always compute elapsed time from a saved timestamp on resume, and treat clock changes as suspicious.
- Saves should be a single versioned JSON document with an integer schema version and a chain of small migration functions, written atomically and backed up. On Android, store it through a native-backed plugin rather than browser storage alone. This is standard practice rather than a sourced finding.
- Money that stays below about 9×10^15 in the smallest currency unit fits exactly in a double; only an exponential, prestige-style economy needs a big-number library. Decide this early because it touches every formula and the save format.
- Hindi needs real text shaping for conjuncts and vowel signs, which glyph-per-character bitmap fonts cannot do. In the web stack, draw Hindi with canvas or DOM text using a pixel-style Devanagari font and cache it; keep bitmap fonts for digits and Latin HUD text. In Godot, use a dynamic font with the default text server.
- For workers on a factory floor with fixed walkways, a hand-authored waypoint graph or one flow field per destination is simpler and cheaper than per-worker A* every tick.
- Keep content (machines, recipes, prices, upgrade curves, worker types) in JSON or similar data files validated by a schema, so the agent changes balance without touching code and tests can load the same data.

### Gaps
- No shapez developer blog post on belt optimisation was located; the source code was used instead.
- No authoritative source was opened on offline-progress design, save migration patterns or UI architecture for tycoon games; those points are inferences.
- Bitmap-font behaviour for Devanagari in Phaser's `BitmapText` was not verified against Phaser documentation.
- Factorio's other Friday Facts on inserters, sleeping entities and multithreading were not opened.

## 5. Pixel-perfect rendering across Android screens

### Takeaway
Choose a logical width that divides 720, 1080 and 1440 evenly (180 or 360 pixels), lock integer scaling to the width, and let the height grow for taller phones. Use nearest-neighbour sampling, snap transforms rather than vertices, pad or extrude atlas frames, and build glow from additive sprites or a small number of filters, because both engines' cheap renderers limit HDR-style bloom.

### Cited Findings

#### Base resolution, scaling and aspect ratios
- Godot recommends 640×360 as a pixel-art baseline because it scales to common resolutions with integer factors, the `viewport` stretch mode, the `expand` aspect to support multiple aspect ratios, and the `integer` scale mode, which is "useful to prevent distortion when displaying pixel art". — [Multiple resolutions (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html)
- For non-pixel-art portrait mobile games Godot suggests a 720×1280 base with `canvas_items` and `expand`, which "makes better use of tall smartphone displays"; UI should use anchors and containers. — [Multiple resolutions (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html)
- With integer scaling, a window smaller than the base size clips content. — [Godot 4.8 ProjectSettings reference](https://raw.githubusercontent.com/godotengine/godot/4.8-stable/doc/classes/ProjectSettings.xml)
- Phaser 4: enable `pixelArt: true` and use scale mode `NONE` with `Phaser.Scale.MAX_ZOOM`, "the largest whole-number zoom that fits the parent". The zoom is computed only at boot, so recalculate on resize. Phaser 4 has no `resolution` setting. — [Phaser Scale Manager docs](https://phaser.io/oss/docs/phaser/concepts/scale-manager)
- A shipped Phaser 3.90 game reported quirks with `Scale.FIT` plus zoom, and `setScrollFactor(0)` breaking when camera zoom is applied. — [Gate Militia](https://phaser.io/news/2026/06/gate-militia-math-gate-army-shooter-built-with-phaser-now-on-google-play)

#### Filtering, snapping and jitter
- Godot: `snap_2d_transforms_to_pixel` gives "a crisper appearance at the cost of less smooth movement, especially when Camera2D smoothing is enabled"; the docs advise against combining it with `snap_2d_vertices_to_pixel` and say to prefer the transform setting. Both default to off. — [Godot 4.8 ProjectSettings reference](https://raw.githubusercontent.com/godotengine/godot/4.8-stable/doc/classes/ProjectSettings.xml)
- Phaser 4: `pixelArt` "uses NEAREST sampling, which looks best while objects don't scale or rotate"; the new `smoothPixelArt` "antialiases edges but keeps texels square as they scale"; `roundPixels` now defaults to `false`, rounds on the CPU without breaking batches, and applies only to axis-aligned, unscaled objects. — [Phaser 4 rendering concepts](https://phaser.io/tutorials/phaser-4-rendering-concepts); [Phaser 4.0.0 changelog](https://raw.githubusercontent.com/phaserjs/phaser/HEAD/changelog/v4/4.0/CHANGELOG-v4.0.0.md)
- Excalibur's `pixelArt: true` targets "common shimmering and banding artifacts" with nearest-neighbour filtering. — [Excalibur blog](https://excaliburjs.com/blog)

#### Fonts
- Godot pixel fonts: set the default texture filter to Nearest, disable subpixel positioning, and keep font size "an integer multiple of the design size". MSDF fonts scale freely but lose hinting at small sizes. — [Using fonts (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_fonts.html)

#### Atlases and bleeding
- Aseprite's command line can add `--border-padding`, `--shape-padding` and `--inner-padding` to sheets and `--extrude` edge pixels by one pixel per frame. — [Aseprite CLI docs](https://www.aseprite.org/docs/cli/)
- `tile-extruder` 3.0.0 is on npm for extruding tilesets. Phaser's `TilemapGPULayer` renders a layer as one quad and "filters cleanly across tile edges". — [npm: tile-extruder](https://registry.npmjs.org/tile-extruder); [Phaser 4 rendering concepts](https://phaser.io/tutorials/phaser-4-rendering-concepts)
- On phones a single atlas matters more: Phaser batches one texture at a time on mobile. — [Phaser 4 rendering concepts](https://phaser.io/tutorials/phaser-4-rendering-concepts)

#### Glow, lighting, palettes and particles
- Phaser 4 filters include Glow, Blur, Bokeh, Vignette, ColorMatrix, GradientMap, Quantize and Blocky; bloom is created with `Phaser.Actions.AddEffectBloom()`. "Each filter draws into a fresh framebuffer, so every filter costs at least one draw call of its own" and ends the current batch. — [Phaser 4 rendering concepts](https://phaser.io/tutorials/phaser-4-rendering-concepts); [Phaser 4.0.0 changelog](https://raw.githubusercontent.com/phaserjs/phaser/HEAD/changelog/v4/4.0/CHANGELOG-v4.0.0.md)
- Phaser 4 lighting is enabled per object with `setLighting(true)`, supports self-shadows and cone lights, and "changes the shader, so lit and unlit objects can't share a batch". After 4.3 optimisations, 4,000 lit Images took 8.6 ms instead of 34.3 ms on a desktop-class Apple chip. — [Phaser 4 rendering concepts](https://phaser.io/tutorials/phaser-4-rendering-concepts)
- Godot: HDR 2D, which enables true 2D glow, is documented for Forward+ and Mobile and is listed as unsupported in Compatibility. Without it, glow needs a WorldEnvironment in Canvas background mode with a lowered glow threshold, and UI kept on a separate CanvasLayer. Compatibility's glow is a reduced implementation "optimized to run on low-end devices". — [Environment and post-processing (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/3d/environment_and_post_processing.html); [Renderers (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html)
- Godot's `GPUParticles2D` "may not run on older devices"; `CPUParticles2D` is the CPU alternative. Particle trails are unsupported in Compatibility. — [CPUParticles2D reference](https://raw.githubusercontent.com/godotengine/godot/4.8-stable/doc/classes/CPUParticles2D.xml); [Renderers (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html)

### Inferences
- Width arithmetic: a 180-pixel-wide canvas scales ×4, ×6 and ×8 to 720, 1080 and 1440; a 360-pixel-wide canvas scales ×2, ×3 and ×4. A 270-pixel width does not divide 720 or 1440. Heights then range from 320 (16:9) to 400 (20:9) and 420 (21:9) at 180 wide, or 640 to 840 at 360 wide. Design the factory as a vertical stack so extra height shows more of the line rather than letterboxing.
- 180 wide gives chunky pixels and very cheap rendering; 360 wide gives room for readable Hindi text and small UI. A common compromise is a 180-wide game world with UI drawn at 360 or at native resolution; mixed resolution looks less pure but keeps text legible, and it is the usual trade-off.
- In a WebView, compute the integer scale in physical pixels (CSS pixels × devicePixelRatio), set the canvas backing store to the logical size, and apply `image-rendering: pixelated`. Many phones have fractional device pixel ratios, so a scale computed in CSS pixels will blur. This point is from general web practice, not a source opened here.
- Glowing marbles from a furnace are best drawn as a second, additive-blended sprite from the same atlas (a soft halo), with at most one full-screen filter. That keeps one batch and works identically in Phaser, Godot Compatibility and on the web.
- Palette swaps (marble colours, heat ramp from white-hot to cool) can be done with a tint or a small lookup shader; pre-baked colour variants in the atlas are the zero-risk option on low-end GPUs.
- Keep particles on the pixel grid by spawning them as small atlas sprites with integer positions and stepped lifetimes, not smooth scaling or rotation.
- Snap the camera to whole logical pixels and move sprites in sub-pixel space, rounding only at draw time; snapping both camera and sprites independently causes the familiar one-pixel jitter.

### Gaps
- No engine documentation was opened on camera smoothing techniques for pixel art (for example sub-pixel camera with an upscaled viewport shader).
- Phaser documentation for bitmap-font tooling and palette-swap examples was not opened.
- No measurements of filter or lighting cost on mobile GPUs were found; Phaser's lighting figure is from a desktop-class chip.
- 2D normal-mapped lighting for pixel art was not researched beyond Phaser's lighting feature list.

## 6. Tooling pipeline, builds and testing without a local computer

### Takeaway
Art export, atlas packing, web builds and signed Android bundles can all be produced on a Linux cloud machine or CI. A physical Android phone is still needed: Google Play requires personal accounts to verify a device, new personal accounts must run a 12-tester, 14-day closed test, and performance, heat and touch feel cannot be judged from an emulator, which this container cannot accelerate anyway.

### Cited Findings

#### Art and level tools
- Aseprite's latest version is v1.3.18.7, dated 15 December 2026, with Lua API version 42. — [Aseprite release notes](https://www.aseprite.org/release-notes/)
- Aseprite runs without UI via `-b/--batch` and can export sheets and JSON (`aseprite.exe -b animation.ase --sheet sheet.png --data sheet.json`), split by layers, tags or slices, list tags and slices in the metadata, scale, trim, pad, extrude, and run Lua scripts with `--script` and `--script-param`. — [Aseprite CLI docs](https://www.aseprite.org/docs/cli/)
- Pixelorama is a free MIT-licensed pixel-art editor built with Godot 4.8, with an animation timeline, tilemap layers, 3D layers, spritesheet export, a command-line interface for bulk export, and a web version. — [Pixelorama README](https://raw.githubusercontent.com/Orama-Interactive/Pixelorama/master/README.md); [Pixelorama LICENSE](https://raw.githubusercontent.com/Orama-Interactive/Pixelorama/master/LICENSE)
- `aseprite-reader` 1.1.0 on PyPI reads and renders Aseprite files from Python without the Aseprite binary. — [PyPI: aseprite-reader](https://pypi.org/pypi/aseprite-reader/json)
- Tiled 1.12.2 (27 May 2026) is free and open source and exports JSON, Lua, Defold and GameMaker formats. LDtk 1.5.3 is free and open source, saves JSON, loads Aseprite files with live reload and can export Tiled TMX. — [mapeditor.org](https://www.mapeditor.org/); [ldtk.io](https://ldtk.io/)
- TexturePacker 9.0.0 has a command line for CI and Docker and supports Phaser, Godot, Unity and PixiJS. Open-source packers on npm include `free-tex-packer-core` 0.5.0. — [TexturePacker](https://www.codeandweb.com/texturepacker); [npm: free-tex-packer-core](https://registry.npmjs.org/free-tex-packer-core)
- `msdf-bmfont-xml` 2.8.0 generates bitmap and MSDF fonts from the command line. — [npm: msdf-bmfont-xml](https://registry.npmjs.org/msdf-bmfont-xml)

#### Audio formats
- Android decodes Vorbis in Ogg on all versions, Opus in Ogg from Android 5.0, MP3, FLAC from 3.1 and PCM WAV. — [Android supported media formats](https://developer.android.com/media/platform/supported-formats)
- Godot's web export defaults to sample playback through the Web Audio API since 4.3; browsers may block autoplay until a click or key press. — [Exporting for the Web (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html)

#### Android builds on Linux and CI
- A community Docker image exports Godot games in GitHub Actions and GitLab CI and deploys to GitHub Pages, GitLab Pages and itch.io; release keystores are passed as base64 secrets and must not be committed. — [godot-ci README](https://raw.githubusercontent.com/abarichello/godot-ci/master/README.md)
- A release keystore is created with `keytool -v -genkey -keystore mygame.keystore -alias mygame -keyalg RSA -validity 10000`; Godot requires the keystore and key passwords to be the same. — [Exporting for Android (4.8 docs)](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html)
- [measured] The Android command-line tools archive (164,760,899 bytes) and the SDK repository index are downloadable from the container. — [Android cmdline-tools](https://dl.google.com/android/repository/commandlinetools-linux-13114758_latest.zip)

#### Google Play requirements (late 2026)
- Since 31 August 2026 new apps and updates must target Android 16 (API level 36). — [Target API level requirements](https://support.google.com/googleplay/android-developer/answer/11926878?hl=en)
- Apps targeting Android 15+ must support 16 KB memory pages; from 1 February 2027 updates that do not cannot be released. Apps with only Java or Kotlin code already comply; NDK r28+ builds 16 KB-aligned by default. — [16 KB page sizes](https://developer.android.com/guide/practices/page-sizes)
- Play Billing Library 7 reached its deadline on 31 August 2026; version 8 is accepted until 31 August 2027 and version 9 until 31 August 2028. — [Play Billing deprecation FAQ](https://developer.android.com/google/play/billing/deprecation-faq)
- Registration costs a one-time US$25. Personal account owners "must verify access to an Android device using the Play Console mobile app before publishing apps". — [Play Console registration](https://support.google.com/googleplay/android-developer/answer/6112435?hl=en)
- Personal accounts created after 13 November 2023 must run a closed test with at least 12 testers opted in continuously for 14 days before applying for production; review usually takes seven days or less. — [Testing requirements for new personal accounts](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en)

#### Testing without owning many devices
- Firebase Test Lab's free plan allows 10 virtual and 5 physical device test runs per day; the paid plan includes 60 virtual and 30 physical minutes per day, then $1 and $5 per device-hour. — [Test Lab quotas and pricing](https://firebase.google.com/docs/test-lab/usage-quotas-pricing)
- Test Lab's Game Loop test launches the game with a scenario number through a dedicated intent filter and collects a results file that the game writes, including frame statistics the game computes itself. Google advises physical devices for frame-rate tests because virtual ones "have lower graphics frame rates". — [Game Loop tests](https://firebase.google.com/docs/test-lab/android/game-loop)
- The Android Emulator's VM acceleration on Linux needs KVM, and "you can't run a VM-accelerated emulator inside another VM, such as a VM hosted by VirtualBox, VMWare, or Docker". Without it the emulator translates code block by block, which "can be quite slow". — [Emulator acceleration](https://developer.android.com/studio/run/emulator-acceleration)
- [measured] The research container has no `/dev/kvm`, so an accelerated emulator cannot run there. (Direct observation; no URL.)

### Inferences
- A workable cloud-only pipeline for the recommended stack: Aseprite files or agent-generated PNGs, then a packing script (free-tex-packer or TexturePacker CLI) with extrusion, then `vite build` for the web bundle, `npx cap sync android`, and `./gradlew bundleRelease` signed with a keystore held as a CI secret. Every step is a command-line tool that installs from npm, Google or Gradle hosts the container can reach.
- Aseprite is a commercial product and is not installed in the container, so the agent cannot assume its CLI is present. Options are: the creator exports sheets wherever Aseprite is installed, the pipeline reads `.aseprite` files with a library such as `aseprite-reader`, or the project uses Pixelorama's free CLI instead. Whether an Aseprite binary can be obtained or built in the cloud environment was not checked.
- By the pattern of earlier years, a target API 37 requirement would arrive around 31 August 2027. It is not announced on the page read, but it is the likely point at which Capacitor 9 becomes mandatory.
- Use Ogg Vorbis as the single audio format: Android decodes it on every version and Chromium-based WebViews play it. WebView codec support was not verified from a source here.
- Git LFS is only worth adding if raw art or audio sources grow large; small PNG sheets and JSON are fine in plain Git. No source was opened on this.
- A capped web build doubles as a device test: the creator opens the link on a phone and plays. That covers touch and layout early, but not WebView-specific behaviour, so install the debug APK or use Play's internal testing track as soon as the shell exists.
- Minimum hardware the creator needs is one Android phone, ideally a cheap one representative of the audience, plus 12 willing testers. A laptop is not required for builds.
- Keep the upload key and its password backed up outside the repository from day one; Godot's CI variables or Gradle signing properties can read them from secrets.

### Gaps
- LibreSprite's current status and version were not checked.
- GitHub Actions specifics (whether hosted Linux runners expose KVM for emulators, current Godot export actions, Play upload actions) were not verified.
- Play App Signing and internal-testing-track details were not opened.
- Capacitor's own Android build documentation was not opened beyond the upgrade guides; the Gradle commands above are standard practice.
- Hiero, SnowB and other bitmap-font editors were not checked.
- Whether Godot 4.8's Android libraries pass a 16 KB alignment check was not tested directly; it is inferred from the NDK version.

## 7. Is 3D software needed, and is there any reason to choose Unity or Unreal?

### Takeaway
No. Nothing in this game requires Blender, Unity or Unreal, and no laptop is needed to run them. Blender is an optional helper for a few hard-to-draw rotating machines and can run headless on the cloud machine; hand or AI-assisted pixel animation covers everything else.

### Cited Findings

#### 3D-to-2D pipelines in shipped games
- Dead Cells built simple 3D characters in 3ds Max, exported them as FBX, and used an in-house tool to render them at very small size "without any anti-aliasing" with cel shading, exporting each frame as a PNG plus normal map. The lead artist worked alone for about a year, and the main benefit was cheap retakes: "The most important advantage of this workflow has to be the ease of doing retakes". Trade-offs were flickering pixels left uncleaned and less detail than hand-drawn work. — [Game Developer, Thomas Vasseur, 25 January 2018](https://www.gamedeveloper.com/production/art-design-deep-dive-using-a-3d-pipeline-for-2d-animation-in-i-dead-cells-i-)
- Factorio's artists describe redesigning an entity in "the 3D viewport", "re-rendering" it, and shipping separate tintable layers "in a single spritesheet"; they note per-entity variations would need "just insane" work and VRAM. The post does not name the 3D software. — [Factorio Friday Facts #339, 20 March 2020](https://www.factorio.com/blog/post/fff-339)

#### Running Blender without a laptop
- [measured] Blender 5.3.1 for Linux x64 (405,880,728 bytes, 8 December 2026) is listed on the official download server, which is reachable from the container. — [Blender 5.3 releases](https://download.blender.org/release/Blender5.3/)
- [measured] Blender is also published as the Python module `bpy` 5.3.1 on PyPI (8 December 2026), requiring Python 3.13, which matches the container's Python 3.13.18. The Linux wheel is about 428 MB. — [PyPI: bpy](https://pypi.org/pypi/bpy/json)
- Pixelorama includes 3D layers for bringing 3D models and shapes into a pixel canvas. — [Pixelorama README](https://raw.githubusercontent.com/Orama-Interactive/Pixelorama/master/README.md)

#### Unity and Unreal
- Unity is free under $200,000 of revenue and funding and $2,310 per seat per year above it; its empty Android build is about 31.75 MB and compressed web build about 11.73 MB in a vendor comparison. — [Unity pricing updates](https://unity.com/products/pricing-updates); [Defold product page](https://defold.com/product/)
- Unity's agent tooling connects to a running Editor and needs a Unity Cloud project and AI-tools trial or subscription. — [Unity blog: MCP](https://unity.com/blog/unity-ai-mcp-how-to-get-started)
- The best-known pixel-art game that moved to Unity did so for consoles and performance, and its developer later answered "lol no thank you!" when asked about using Unity again. — [Xbox Wire](https://news.xbox.com/en-us/2023/04/13/vampire-survivors-dlc-2-launch/); [GamesRadar](https://www.gamesradar.com/vampire-survivors-dev-asked-if-hell-ever-use-unity-again-lol-no-thank-you)

### Inferences
- When a 3D pre-render is worth it: an object that rotates in depth with a regular 3D form, shown from a fixed camera, that would take many hand-drawn frames to keep consistent. A rotating helical roller is exactly that case. Model one helix, render an orthographic loop of 8 to 16 frames at the target sprite size with anti-aliasing off, then reduce to the game palette and touch up by hand.
- When it is not worth it: workers, buckets, UI, furnace glow and anything under about 32 pixels where hand placement of each pixel reads better. Dead Cells accepted flicker and lost detail to gain speed; a small factory sprite set does not need that trade.
- A cheaper trick for the roller often suffices: a diagonal-stripe texture scrolled along the roller's axis behind a fixed highlight and shadow mask reads as rotation with two to four frames and no 3D at all.
- Headless Blender on a machine without a GPU should use the CPU renderer for these tiny frames. Whether the GPU-based viewport renderers start in this container was not tested.
- Reasons to pick Unity later, none of which apply now: a hired team that already works in Unity, a need for its ad-mediation and live-operations ecosystem at scale, or console ports. For an agent-built 2D game in a headless container, its editor-centric workflow and licence activation are friction without benefit.
- Unreal offers nothing for this project: its strengths are 3D rendering, and its builds are the largest of any option considered. This judgement rests on background knowledge.
- The creator's wish for an uncompromised result is met by art direction, animation, sound and feel, which no engine supplies. The engine choice mainly determines how quickly an agent can iterate and how small and fast the result is on cheap phones.

### Gaps
- No source explicitly confirming that Factorio's sprites are rendered in Blender was opened; the post found describes the 3D render pipeline without naming the tool.
- No Blender pixel-art render tutorial or settings guide was opened; the render recipe above is standard practice, unverified here.
- Unreal Engine's current version, licence terms and Paper2D status remain unverified (pages blocked or empty).
- Unity's official 2D toolset changes in 2026 were not reviewed.
