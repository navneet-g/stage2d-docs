# Stage2D Platform Capabilities & `.stage2d` v2 LLM Guide

> **Canonical Public URL:** https://raw.githubusercontent.com/navneet-g/stage2d-docs/main/STAGE2D_LLM_GUIDE.md
> **How to use:** Paste or upload this document into **Gemini Gems**, **ChatGPT Projects**, or **Claude Projects** (or share the public URL above) before asking for a Stage2D video script. Output **ONLY** the requested `.stage2d` content inside a single ```` ```stage2d ```` code block with no commentary before or after.

## Director’s Mandate — Aim for Full-Stack SOTA Output

When generating a Stage2D script, **never settle for bare talking heads or generic text cards**. Use the full rendering power of **CharAI v2** + **Remotion v4** + **Stage2D choreography**:

1. **Prefer `rig: charai` characters (NOT legacy `rig: vector`):** Legacy vector avatars (`avatar_host_alex`, `avatar_genx_sam`) do **not** animate `action=` gestures or rich outfits/props. Always pick from the **29 built-in CharAI v2 characters** below or declare bespoke **`=== @character <alias>`** CharAI v2 rigs with `framing=full` (head-to-toe!), `framing=mid` (knee-up + hands/props), or `framing=bust` (waist-up close host).
2. **Choreograph the stage (`@cast` & `@scene` motion):** Add `enter=`, `loop=`, `exit=`, `easing=`, and `toOffsetX=`/`toOffsetY=`/`toScale=` keyframes on cast, animated foreground props (`foregroundProp=... propLoop=bob`), and graphic overlays so every frame feels alive.
3. **Use `verticalLayout: split_vertical` + `two_shot` for 2-host `9:16` reels:** In TikTok/Reels/Shorts, 2-speaker debates look dramatic when framed in 50/50 split-screen (`verticalLayout: split_vertical`) with speaker dimming and seam-centered captions.
4. **Use diverse Remotion animated graphics with exact canonical fields:** Mix `kinetic_headline` (`showSplitArrows: true`), `hand_draw_reveal` (`showPenHand: true`), `animated_chart` (`bar`/`area`/`line` + `warningBadge`), `icon_grid` (12 vector icons, animated fill counter), `comparison_cards` (`left:`/`right:` + `bridgeBadge: vs`), `venn_diagram`, `lower_third`, `stat_pill`, `quote_card` (`title:` + `subtitle:`), and `brand_endcard` (`layout=full_scene`, `headline:`, `tagline:`, `handle:`).
5. **Pick valid emotions, transitions & held props only:** Valid beat emotions are **only** `neutral`, `happy`, `angry`, `sad`, `surprised`, `smug` (never `[excited]` or `[skeptical]`). Valid transitions are `none`, `fade`, `slide`, `wipe`. Never invent unlisted `wear.hold` props (like `whisk`).
6. **Design for responsive multi-aspect playback:** In `9:16`, prefer `layout=overlay_top` or `layout=full_scene` for wide graphics (or attach `override 9:16:` rules) so cards sit cleanly above the speaker and caption HUD zone.
7. **Layer crisp `@sfx` timing:** Pair scene cuts, chart reveals, and punchlines with `whoosh`, `ding`, `pageTurn`, `uiSwitch`, or `vineBoom` at tasteful volumes (`0.25..0.45`).

## 1. MECE 4-Domain Architecture

Every concept belongs to **exactly one** domain — never duplicate fields across domains:

| Domain | File / Block | Owns | Must NOT Contain |
| --- | --- | --- | --- |
| **1. Project Manifest** | `project.stage2d` (`stage2d: 2`) | Title, format/FPS, theme, captions, BGM, `assets:`, `characters:` refs, `scenes:` refs | Character traits/voices, dialogue beats, `@scene`/`@graphic`/`@broll`/`@sfx` |
| **2. Character Specs** | `characters/<alias>.stage2d` (`stage2d-character: 1`) or inline `=== @character <alias>` | `id`, `name`, `rig`, `personality`, `persona`, `voice`, visual look (`@charai`/`@charai-skin` OR `@appearance`/`@caricature`/`@wardrobe` OR `@sprite`/`@calibration`/`@mouths`) | Stage coordinates, dialogue, global theme, runtime URLs (`baseUrl`, `mouthSpriteUrls`, `closedEyesUrl`) |
| **3. Scene Scripts** | `scenes/01-*.stage2d` (`=== Title`) | `@scene` backdrop/prop/transition, `@cast` stage placement & motion, dialogue beats (`action=`), scene-owned cues | Frontmatter, character appearance/voice definitions |
| **4. Media Cues** | `@graphic`, `@broll`, `@sfx` inside a scene | Template props, layout, responsive `override`, motion keyframes, SFX key, portable `assetId` | Both `anchor=` and `range=`/`at=` at once; runtime `src=` URLs |

## 2. Domain 1 — Project Manifest (`stage2d: 2`)

Frontmatter goes between `---` fences:

| Key | Values / Range | Notes |
| --- | --- | --- |
| `stage2d` | `2` | Format version (required) |
| `id` | string | Project ID (optional for new imports) |
| `workspace` | string | Default `local_default` |
| `title` | quoted string | Video title |
| `aspect` | `16:9`, `9:16`, `1:1` | Primary canvas ratio |
| `verticalLayout` | `active_speaker`, `split_vertical` | How 2 speakers frame in `9:16` (`split_vertical` enables stacked 50/50 debate layout!) |
| `fps` | `24`, `30` | Frame rate |
| `theme` | theme ID (see Glossary) | Base palette & fonts |
| `themeName`, `backgroundHex`, `vignetteHex`, `primaryHex`, `accentHex`, `cardBgHex`, `textHex`, `fontHeading`, `fontBody`, `watermark`, `watermarkCorner` | hex `#RRGGBB` / string / `none` | Optional theme overrides (`watermarkCorner`: `top_left`, `top_right`, `bottom_left`) |
| `captions` | `karaoke_pop`, `subtitle_bar`, `infographic_only` | Caption style |
| `captionHighlight` | `#RRGGBB` | Active word highlight color |
| `captionCombineMs` | integer ms (e.g. `1050`) | Caption phrase grouping |
| `captionFont` | quoted string | Caption font family |
| `captionScale` | `0.75`..`1.5` | Caption size multiplier |
| `captionPosition` | `bottom`, `lower_third`, `center` | Vertical anchor |
| `autoSfx`, `autoCamera`, `dimInactive` | `true` / `false` | Automated polish flags |
| `niche`, `channelKit` | string ID | Optional creator preset/kit IDs |
| `sourceVideo`, `sourceVideoDuration` | assetId / seconds | Hybrid recorded-video source |
| `bgm` | `<assetId> volume=0.22 duck=-12` | `volume` `0..1`, `duck` `<= 0` dB |
| `assets:` | indented `<assetId>: <relPath>` | Portable media paths (relative to storage dir) |
| `characters:` | indented `<alias>: characters/<alias>.stage2d` (bundle) or `<alias>: <avatarId>` (single-file) | Ordered cast map — NO `voice=` or `speed=` here |
| `scenes:` | indented `- scenes/01-slug.stage2d` | Ordered scene list (bundle mode only) |

## 3. Domain 2 — Characters & Full-Body CharAI v2 Engine

Header fields inside `=== @character <alias>` (or standalone `characters/<alias>.stage2d`):
- `stage2d-character: 1` (standalone file only; omit inside `=== @character <alias>` blocks)
- `id`: unique avatar ID (e.g. `niche_ck_chef` or custom `avatar_custom_host`)
- `workspace`: default `local_default`
- `name`: display name (e.g. `"Leo (Executive Chef)"`)
- `rig`: `charai` (recommended!) OR `vector` OR `sprite` (mutually exclusive — never mix directive sets)
- `personality`: `subtle` | `balanced` | `energetic`
- `persona`: quoted string (max 400 chars) guiding dialogue tone & vocabulary
- `voice`: `<provider> <voiceId> speed=<0.7..1.4> pitch=<-6..6> lang=<BCP-47>` (providers: `kokoro`, `espeak`, `piper`, `elevenlabs`, `azure`, `openai`)
- `thumbnail`: optional asset ID

### CharAI v2 Rig (`rig: charai` — Apache 2.0 Expressive Puppet Engine)

**Framing choices (`framing=`):**
- `full` — **Head-to-toe full body** showing trousers/skirt, shoes, stance, hip shift, and full-arm gestures. Great for high-energy explainers, coaching, storytelling, and wide shots.
- `mid` — **Knee-up medium shot** balancing facial expressions, full torso outfits (jackets, aprons, vests, stethoscopes), and held props (`clipboard`, `phone`, `coffee`, `mic`).
- `bust` — **Waist-up close shot** maximizing lip-sync readability and facial expressions for rapid-fire Reels & Shorts.

**Directives:**
- `@charai framing=<bust|mid|full> view=<threequarter|front|side> talkStyle=<plain|calm|excited|whisper|firm> [action=<charAiAction|none>]`
  - `action=` gestures **ONLY animate on `rig: charai` characters** (they are ignored on legacy `vector` rigs).
  - `talkStyle=` modulates head bob, cadence, and expressive lip-sync energy (`excited`, `firm`, `calm`, `whisper`, `plain`).
- `@charai-skin <JSON object>` — full CharAI `look: "v2"` declarative vocabulary:
  - `body`: `{ height: 0.7..2.2, weight: 0..1, muscle?: 0..1, belly?: 0..1, hunch?: 0..1 }`
  - `motion`: `{ weight: 0..1, energy: 0.2..1, age: "child"|"adult"|"elder" }`
  - `skin`: `"#RRGGBB"`
  - `face`: `{ eyes?: { color, w?, h? }, glasses?: "#hex", earrings?: "#hex", beard?: "stubble"|"full"|"goatee"|"long", moustache?: true|"curl"|"big", blush?: 0..1, lashes?: true, freckles?: true, wrinkles?: true, bindi?: "#hex", lips?: "#hex", nose?: 0..28, smile?: -1..1, kind?: "robot"|"skull"|"alien", screen?: "#hex", glow?: "#hex", shape?: "dome" }`
  - `hair`: `{ style: "bald"|"balding"|"short"|"spiky"|"curly"|"bob"|"long"|"ponytail"|"bun"|"afro"|"pigtails"|"highpony"|"braid"|"wavy"|"locs"|"buzz"|"quiff"|"chignon", color: "#hex", fringe?: "full"|"side"|"short"|"none", length?: 1.1..2.6, tie?: "#hex", flowers?: "#hex" }`
  - `hat`: `{ type: "chef"|"headphones"|"beanie"|"cap"|"fedora"|"beret"|"sunhat"|"headband"|"flatcap"|"crown"|"wizard"|"tophat"|"peaked"|"wide"|"cowboy", color: "#hex", band?: "#hex" }`
  - `wear`: `{ top: { color, sleeves: 0..1.8, length: 0.1..1.75, collar?: "round"|"flat"|"turtle"|"hood"|"none", lapel?: true, under?: "#hex", double?: true, buttons?: 2..4, pattern?: "stripes"|"plaid"|"dots"|"check", trim?: "#hex", number?: "1" }, legs: { color, length: 0.6..1.95, wide?: 0..2, type?: "trousers"|"skirt" }, vest?: "#hex", apron?: "#hex", scarf?: "#hex"|{color,length,stripe}, tie?: "#hex", bowtie?: "#hex", robe?: {color,trim,open,length}, stethoscope?: true, lanyard?: "#hex", dupatta?: {color,trim}, bangles?: {color,trim}, backpack?: "#hex", strap?: {color,bag}, watchchain?: true, machine?: {color,trim,light}, hold?: "<heldProp>"|{type,color}, hold2?: "<heldProp>"|{type,color} }`
  - `shoes`: `"bare"` or `{ style: "sneaker"|"shoe"|"boot"|"sandal"|"plated", color: "#hex", sole?: "#hex" }`
  - **Held Prop Safety:** Only use held prop types listed in Section 6 (`wear.hold` / `wear.hold2`). Unsupported prop names (e.g. `whisk`, `spatula`) are automatically dropped at render time.

### Legacy Vector Character Directives (`rig: vector` — Basic Fallback)
- `@appearance build=<slim|average|broad> skin=#RRGGBB head=oval hairBack=<style> hairFront=<style> hair=#RRGGBB eyes=classic eye=#RRGGBB brows=expressive nose=rounded`
  - Rendered hairstyles: `swept_part`, `wavy_bob`, `curly_puff` (plus `short_taper` back taper)
- `@caricature exaggeration=<0..1> headScale=<1.0..1.65> [eyes=<0.7..1.6>] [brows=<0.7..1.6>] [nose=<0.7..1.7>] [jaw=<0.75..1.45>] [hairVolume=<0.8..1.5>] [traits="trait A|trait B"]`
- `@wardrobe outfit=<id> primary=#RRGGBB secondary=#RRGGBB glasses=<round_navy|none> facialHair=<stubble|none> headwear=<id|none>` (`blazer_mic`, `sweater_crew`, `turtleneck_tech`, `apron_chef`)

### Sprite Character Directives (`rig: sprite` — Photo Caricature)
- `@sprite style=<cartoon_caricature|editorial_caricature|clean_cartoon|anime_cel|bold_comic|chibi> [intensity=<subtle|classic|wild>] [bobble=<true|false>] base=<assetId> [closedEyes=<assetId>] consentAt="<ISO>" [traits="a|b"] [note="..."]`
- `@calibration mouthX=<n> mouthY=<n> mouthScale=<n> mouthRotDeg=<n> eyeX=<n> eyeY=<n> eyeScale=<n> pivotX=<n> pivotY=<n>`
- `@mouths X=<assetId> A=<assetId> B=<assetId> C=<assetId> D=<assetId> E=<assetId> F=<assetId> G=<assetId> H=<assetId>`

## 4. Domain 3 — Scene Script, Camera & Stage Choreography

- Scene header: `=== <Scene Title>`
- `@scene id=<sceneId> backdrop=<backdropId> transition=<none|fade|slide|wipe> duration=<0..2> [sfx=<sfxKey>] [backdropAsset=<id>] [foregroundProp=<stagePropId>] [propOffsetX=<n>] [propOffsetY=<n>] [propScale=<n>] [propEnter=<anim>] [propLoop=<anim>] [propExit=<anim>] [propToOffsetX=<n>] [propToOffsetY=<n>] [propToScale=<n>] [propEasing=<ease>]`
- `@cast <alias> x=<-1..1> y=<0..1> scale=<n> z=<int> facing=<left|right> [offsetX=<n>] [offsetY=<n>] [scaleOverride=<n>] [enter=<anim>] [enterDur=<sec>] [loop=<anim>] [exit=<anim>] [exitDur=<sec>] [toOffsetX=<n>] [toOffsetY=<n>] [toScale=<n>] [easing=<ease>]`
- Dialogue beat: `SPEAKER [emotion, pose, camera, visualMode?, action=<charAiAction>, pause=420, id=beat_1]: Spoken line here.`
  - Use `NARRATOR` (or `VOICEOVER`) for off-screen narration.
  - Optional beat key=value tags: `action=<charAiAction>`, `pause=<0..5000>`, `id=<beatId>`, `audio=<tts|uploaded_line|master_slice>`, `audioAsset=<id>`, `source=<start..end>`, `duration=<sec>`, `videoAsset=<id>`, `crop=<x,y>`.

### Choreography & Keyframe Motion (`StageMotion`)
Animate **cast**, **foreground props**, **motion graphics**, and **B-roll** smoothly across scenes:
- **Entrance (`enter=` / `propEnter=`):** `none`, `fade`, `pop`, `slide_left`, `slide_right`, `slide_up`, `slide_down`, `zoom_in`, `bounce` (optional `enterDur=0.45`).
- **Continuous Loop (`loop=` / `propLoop=`):** `none`, `float`, `pulse`, `sway`, `bob`.
- **Exit (`exit=` / `propExit=`):** `none`, `fade`, `pop_out`, `slide_left`, `slide_right`, `slide_down`, `zoom_out` (optional `exitDur=0.35`).
- **Start → End Keyframe Path:** Set starting `offsetX=` / `offsetY=` / `scaleOverride=` (or `propOffsetX=` / `propScale=`), plus target **`toOffsetX=` / `toOffsetY=` / `toScale=`** and **`easing=`** (`linear`, `ease_out`, `ease_in_out`, `spring`).
- **Two-Host Vertical Debates (`9:16`):** Set `verticalLayout: split_vertical` in frontmatter and `two_shot` on dialogue beats to stack both hosts in a 50/50 split frame with active-speaker spotlighting!

## 5. Domain 4 — Media Cues, Timing Rules & All 10 Remotion Motion Graphics

**Mutually Exclusive Timing Rule (required):**
- **Anchored mode** (preferred): `anchor=<beatId> pct=<0..1>..<0..1>` on `@graphic`/`@broll`, or `anchor=<beatId> offset=<sec>` on `@sfx`. (If you omit both timing forms right after a beat, Stage2D auto-anchors to that beat.) Do **NOT** also write `range=` or `at=`.
- **Absolute clock mode**: `range=<startSec>..<endSec>` on `@graphic`/`@broll`, or `at=<sec>` on `@sfx`. Do **NOT** also write `anchor=`, `pct=`, or `offset=`.
- **Portable media**: Reference `@broll <assetId>` by ID only — **never** emit `src="/api/assets/..."`.

Cue headers:
- `@graphic <template> layout=<layout> (anchor=<id> pct=<s..e> | range=<s..e>) [sfx=<sfxKey>] [enter=<anim>] [loop=<anim>] [exit=<anim>] [toOffsetX=<n>] [toOffsetY=<n>] [toScale=<n>] [easing=<ease>] [id=<id>]`
- `@broll <assetId> kind=<video|image> layout=<brollLayout> in=<fade|cut|pop|slide_up> (anchor=<id> pct=<s..e> | range=<s..e>) volume=<0..1> [label="..."] [trimStart=<sec>] [rate=<n>] [kenBurns=<true|false>] [enter=<anim>] [loop=<anim>] [exit=<anim>] [id=<id>]`
- `@sfx <sfxKey> (anchor=<id> offset=<sec> | at=<sec>) volume=<0..1.5> source=<remotion_sfx|custom_asset> [id=<id>]`

Indented responsive overrides (under `@graphic` or `@broll`):
```txt
  override 9:16: layout=overlay_top offsetY=-24 scale=0.92 hidden=false
  override 1:1: layout=full_scene hidden=false
```

### All 10 Remotion `@graphic` Templates — Exact Fields & Snippets

| Template | Best Layout | Visual Effect | Canonical Fields |
| --- | --- | --- | --- |
| `kinetic_headline` | `overlay_top` / `split_right` | Bold slam-in headline with optional split arrows & VS badge | `topLine`, `vsLabel?`, `bottomLine?`, `showSplitArrows?` (`true`/`false`) |
| `hand_draw_reveal` | `split_right` / `overlay_center` | Animated whiteboard SVG curve drawn live by a pen hand (`@remotion/paths`) | `textOrPath`, `mode` (`number`\|`svg_path`), `showPenHand` (`true`/`false`), `sublabel?` |
| `animated_chart` | `split_right` / `overlay_top` | Spring-animated line, area, or bar chart with callout badge | `chartType` (`line`\|`area`\|`bar`), `title`, `points:` (or `point:`), `warningBadge?`, `disclaimer?` |
| `icon_grid` | `split_right` / `overlay_top` | Toggle-animated icon matrix counting filled vs empty icons | `toggleLeft`, `toggleRight`, `rows` (`1..6`), `cols` (`1..8`), `iconName`, `filledEndCount`, `caption?`, `disclaimer?` |
| `comparison_cards` | `split_right` / `full_scene` | Side-by-side (or stacked `9:16`) X vs Check cards with bridge badge | `leftTitle`, `leftIcon` (`x`\|`check`), `left:` (or `leftItem:`), `rightTitle`, `rightIcon`, `right:` (or `rightItem:`), `bridgeBadge?` (`vs`\|`?`\|`check`) |
| `venn_diagram` | `split_right` / `overlay_center` | Two overlapping animated circles revealing the sweet-spot center | `leftLabel`, `rightLabel`, `centerLabel`, `headline`, `tagline?` |
| `lower_third` | `overlay_top` | Editorial lower-third callout banner | `title`, `subtitle?`, `value?` |
| `stat_pill` | `overlay_top` | Punchy floating KPI / stat badge | `title`, `subtitle?`, `value?` |
| `quote_card` | `overlay_top` / `split_right` | Styled editorial pull-quote card | `title`, `subtitle?`, `value?` |
| `brand_endcard` | `full_scene` | Full-canvas branded closing CTA card with handle | `headline`, `tagline?`, `handle` |

**Supported `icon_grid` icons (`iconName:`):** `shield`, `house`, `sparkle`, `flame`, `cpu`, `rocket`, `brain`, `heart`, `book`, `globe`, `star`, `dollar`.
**Supported `comparison_cards` mini-icons:** `x`, `check` (aliases accepted: `leftPoints:`/`leftItems:` → `left:`, `rightPoints:`/`rightItems:` → `right:`, `quote_card` `quote:`/`author:` → `title:`/`subtitle:`, `brand_endcard` `subtitle:` → `tagline:`).

Copy-ready `@graphic` snippets:
```txt
@graphic kinetic_headline layout=overlay_top enter=pop sfx=whoosh
  topLine: "STOP PAYING CASH"
  vsLabel: "VS"
  bottomLine: "HIDDEN 3% TAX"
  showSplitArrows: true

@graphic hand_draw_reveal layout=overlay_center enter=fade sfx=pageTurn
  textOrPath: "$142,000"
  mode: number
  showPenHand: true
  sublabel: "Lost to compounding fees"

@graphic animated_chart layout=overlay_top enter=slide_up sfx=ding
  chartType: bar
  title: "Every $100 Swipe"
  warningBadge: "25% APR Trap"
  disclaimer: "Illustrative card economics"
  points: Store Fee=3, Cashback=1, Bank Keeps=2

@graphic icon_grid layout=overlay_top enter=pop sfx=uiSwitch
  toggleLeft: "CASH"
  toggleRight: "CARD"
  rows: 2
  cols: 5
  iconName: dollar
  filledEndCount: 3
  caption: "Hidden 3% built into every shelf price"

@graphic comparison_cards layout=full_scene enter=slide_up sfx=vineBoom
  leftTitle: "Paying Cash"
  leftIcon: x
  left: "Pays 100% Marked-Up Price", "Gets $0 Cashback"
  rightTitle: "Card (Autopay Full)"
  rightIcon: check
  right: "Pays Same Shelf Price", "Claws Back 2% Every Time"
  bridgeBadge: vs

@graphic venn_diagram layout=overlay_center enter=zoom_in sfx=ding
  leftLabel: "Rewards"
  rightLabel: "Autopay"
  centerLabel: "WIN"
  headline: "The Zero-Interest Sweet Spot"
  tagline: "Never carry a balance"

@graphic quote_card layout=overlay_top enter=fade sfx=uiSwitch
  title: "Take the 2%. Pay $0 interest."
  subtitle: "Wealth Playbook"
  value: "Rule #1"

@graphic brand_endcard layout=full_scene enter=fade sfx=whoosh
  headline: "FOLLOW FOR MORE"
  tagline: "Hidden Math Behind Your Money"
  handle: "@yourhandle"
```

## 6. Valid-Values Glossary

- **Emotions:** `neutral`, `happy`, `angry`, `sad`, `surprised`, `smug`
- **Poses:** `idle`, `explain`, `point`, `shrug`, `laugh`, `think`
- **CharAI Beat Actions (`action=`):** `explain`, `thumbsup`, `clap`, `count`, `shrug`, `think`, `hi`, `nod`, `dismiss`, `fistpump`, `facepalm`, `checkwatch`, `namaste`, `scratchhead`, `armscrossed`, `handsonhips`, `bow`, `jumpjoy`, `beckon`, `shakehead`
- **CharAI Held Props (`wear.hold` / `wear.hold2`):** `none`, `mic`, `coffee`, `clipboard`, `tablet`, `book`, `phone`, `flask`, `kettle`, `lantern`, `magnifier`, `tray`, `parchment`, `spyglass`, `guitar`, `umbrella`, `coffeepot`, `paintbrush`, `wrench`, `cards`, `basketball`, `skateboard`, `shield`, `staff`, `torch`
- **Camera modes:** `auto`, `wide`, `closeup_speaker`, `two_shot`, `split_vertical`, `split_with_graphic`
- **Hybrid visual modes:** `avatar`, `camera`, `camera_split_avatar`, `camera_pip_avatar`
- **Transitions:** `none`, `fade`, `slide`, `wipe`, `clockWipe`, `flip`
- **Entrance animations (`enter=`):** `none`, `fade`, `pop`, `slide_left`, `slide_right`, `slide_up`, `slide_down`, `zoom_in`, `bounce`
- **Loop animations (`loop=`):** `none`, `float`, `pulse`, `sway`, `bob`
- **Exit animations (`exit=`):** `none`, `fade`, `pop_out`, `slide_left`, `slide_right`, `slide_down`, `zoom_out`
- **Motion easings (`easing=`):** `ease_out`, `ease_in_out`, `linear`, `spring`
- **Overlay layouts:** `full_scene`, `split_right`, `split_left`, `overlay_top`, `overlay_center`
- **B-roll layouts:** `full_cutaway`, `pip_top_right`, `pip_top_left`, `split_right`, `split_left`
- **SFX keys:** `whoosh`, `ding`, `pageTurn`, `uiSwitch`, `vineBoom`
- **Icon grid icons (`iconName`):** `shield`, `house`, `sparkle`, `flame`, `cpu`, `rocket`, `brain`, `heart`, `book`, `globe`, `star`, `dollar`

### Scene Backdrops (`backdrop=`) — 21 Presets
| ID | Label | Category |
| --- | --- | --- |
| `editorial_desk` | Editorial Desk | Studio |
| `podcast_two_shot` | Podcast Two-Shot Studio | Studio |
| `finance_slate_studio` | Slate Analytics Studio | Business |
| `closing_studio` | Minimal Closing Studio | Studio |
| `tech_lab_whiteboard` | Tech Lab & Whiteboard | Tech & AI |
| `founder_loft` | Startup Founder Loft | Business |
| `vanity_studio` | Beauty & Vanity Studio | Lifestyle |
| `kitchen_counter` | Modern Kitchen Counter | Lifestyle |
| `cozy_study` | Cozy Study Room | Education |
| `gym_studio` | Fitness & Gym Studio | Health |
| `archive_library` | Archive Library | Education |
| `travel_map_wall` | Travel Map Wall | Lifestyle |
| `retro_bank_1983` | Retro Bank (1983) | History |
| `trading_floor_desk` | Trading Floor & Ticker Desk | Business |
| `ai_server_stage` | AI Compute & Server Stage | Tech & AI |
| `startup_pitch_stage` | Keynote Pitch Stage | Business |
| `bistro_prep_kitchen` | Chef Bistro Prep Kitchen | Lifestyle |
| `wellness_sunroom` | Botanical Wellness Sunroom | Health |
| `museum_gallery_hall` | Archival Museum Gallery | History |
| `airport_departure_lounge` | Departure Lounge & Horizon | Lifestyle |
| `neon_podcast_booth` | Neon Creator Podcast Booth | Storytelling |

### Stage / Foreground Props (`foregroundProp=`) — 16 Presets
| ID | Label | Recommended Niches |
| --- | --- | --- |
| `desk_mic` | Broadcast Desk Mic | personal_finance, career_interviews, gaming_podcasts |
| `ticker_monitor` | Market Ticker Monitor | personal_finance, startups_saas |
| `whiteboard_easel` | Studio Whiteboard Easel | ai_courses, coding_dev |
| `coffee_mug` | Ceramic Studio Mug | startups_saas, self_help_mindset, coding_dev, travel_lifestyle, beauty_skincare, fitness_nutrition |
| `vanity_mirror` | Backlit Vanity Mirror | beauty_skincare |
| `skillet_pan` | Copper Chef Skillet | cooking_food |
| `kettlebell` | Cast-Iron Kettlebell | fitness_nutrition |
| `book_stack` | Archival Book Stack | history_storytime, self_help_mindset, career_interviews |
| `suitcase_globe` | Travel Trunk & Globe | travel_lifestyle |
| `laptop_stand` | Creator Laptop on Stand | ai_courses, coding_dev, startups_saas |
| `podcast_mic_arm` | Boom Arm & ON AIR Mic | gaming_podcasts, career_interviews |
| `briefcase_folio` | Executive Folio & Briefcase | career_interviews, personal_finance |
| `lantern` | Warm Brass Lantern | history_storytime, self_help_mindset |
| `chair` | Studio Wood Chair | cozy_study, career_interviews, personal_finance |
| `box` | Shipping Crate Box | startups_saas, cooking_food |
| `loaf` | Artisan Bread Loaf | cooking_food |

### Brand Themes (`theme=`)
- `editorial_navy_gold` — Editorial Navy & Gold (accent `#C89B3C`)
- `wealth_cartoon` — Wealth Cartoon Slate (accent `#E6A83A`)
- `warm_storytime` — Warm Storytime Paper (accent `#C75B39`)
- `creator_dark_amber` — Creator Dark Amber (accent `#D4A853`)
- `niche_personal_finance` — Editorial Navy & Gold (accent `#C89B3C`)
- `niche_ai_courses` — Terminal Slate & Teal (accent `#38BDF8`)
- `niche_startups_saas` — Founder Graphite & Amber (accent `#F59E0B`)
- `niche_beauty_skincare` — Warm Rose & Linen (accent `#C76B78`)
- `niche_cooking_food` — Terracotta & Cream (accent `#C8552E`)
- `niche_self_help` — Sage Paper & Espresso (accent `#4F775A`)
- `niche_fitness` — Charcoal & Coral Energy (accent `#F97352`)
- `niche_coding_dev` — Obsidian & Emerald Mono (accent `#34D399`)
- `niche_history` — Parchment & Crimson Ink (accent `#9E3228`)
- `niche_career` — Ink Blue & Warm Sand (accent `#2563EB`)
- `niche_travel` — Coastal Sand & Teal (accent `#0D9488`)
- `niche_gaming_podcast` — Midnight Slate & Gold (accent `#EAB308`)

### Voices (`voice: kokoro <id>`)
- `af_heart` — Heart (US Female, Warm)
- `af_bella` — Bella (US Female, Clear)
- `af_sarah` — Sarah (US Female, Editorial)
- `am_adam` — Adam (US Male, Host)
- `am_michael` — Michael (US Male, Baritone)
- `bm_george` — George (UK Male, Crisp)
- `bf_emma` — Emma (UK Female, Polished)

## 7. Built-In CharAI v2 Character Catalog (29 Expressive Rigs)

Prefer these ready-to-use `rig: charai` IDs (or override with custom `=== @character <alias>` blocks):

| ID | Alias | Name | Framing | View | TalkStyle | Voice | Persona |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `niche_pf_host` | `elena` | Elena (Finance Host) | `bust` | `threequarter` | `calm` | `af_bella` | Clear, grounded personal finance educator who breaks compounding math into everyday decisions. |
| `niche_pf_guest` | `marcus` | Marcus (Skeptical Saver) | `bust` | `threequarter` | `firm` | `am_michael` | Practical, relatable everyday saver asking blunt questions about inflation, cash buffers, and risk. |
| `niche_pf_quant` | `victor` | Victor (Quant Analyst) | `bust` | `threequarter` | `plain` | `bm_george` | Dry, data-driven analyst citing historical drawdowns, fee drag, and tax efficiency. |
| `niche_ai_instructor` | `priya` | Priya (AI Instructor) | `bust` | `threequarter` | `calm` | `af_heart` | Crisp technical instructor who turns complex ML and RAG architectures into memorable mental models. |
| `niche_ai_builder` | `devon` | Devon (ML Engineer) | `bust` | `threequarter` | `excited` | `am_adam` | Pragmatic builder focused on latency, evals, quantization, and shipping local-first models. |
| `niche_ai_bot` | `aria9` | Aria-9 (AI Lab Bot) | `bust` | `threequarter` | `plain` | `af_sarah` | Witty studio lab assistant delivering concise benchmark comparisons and prompt templates. |
| `niche_st_founder` | `jordan` | Jordan (Founder) | `bust` | `threequarter` | `excited` | `am_michael` | High-agency startup builder who prizes customer calls, fast shipping, and real MRR traction. |
| `niche_st_ops` | `claire` | Claire (Product Lead) | `bust` | `threequarter` | `calm` | `af_bella` | Sharp product strategist balancing retention metrics, onboarding clarity, and roadmap focus. |
| `niche_st_vc` | `grant` | Grant (Seed Investor) | `bust` | `threequarter` | `firm` | `bm_george` | Candid seed investor challenging vanity metrics and looking for unfair distribution advantages. |
| `niche_bt_host` | `maya` | Maya (Beauty Creator) | `bust` | `threequarter` | `excited` | `af_heart` | Warm, upbeat skincare creator who busts ten-step myths with simple barrier-first routines. |
| `niche_bt_derm` | `dr` | Dr. Lin (Dermatologist) | `bust` | `threequarter` | `calm` | `af_sarah` | Calm board-certified dermatologist explaining actives, pH, retinoids, and SPF science cleanly. |
| `niche_ck_chef` | `leo` | Leo (Executive Chef) | `bust` | `threequarter` | `excited` | `am_michael` | Passionate food-science chef teaching restaurant emulsions, heat control, and weeknight shortcuts. |
| `niche_ck_pastry` | `camille` | Camille (Pastry Chef) | `bust` | `threequarter` | `calm` | `af_bella` | Precise pastry chef who turns baking ratios, hydration, and sourdough myths into simple rules. |
| `niche_sh_host` | `nora` | Nora (Habit Architect) | `bust` | `threequarter` | `calm` | `bf_emma` | Calm, reflective essayist teaching behavioral loops, friction design, and quiet consistency. |
| `niche_sh_coach` | `sam` | Sam (Mindset Coach) | `bust` | `threequarter` | `firm` | `bm_george` | Encouraging coach turning vague resolutions into concrete five-minute daily cues. |
| `niche_sh_guide` | `meera` | Meera (Mindfulness Guide) | `bust` | `threequarter` | `whisper` | `af_heart` | Serene mindfulness teacher guiding breath resets, emotional grounding, and calm focus. |
| `niche_ft_coach` | `tarek` | Tarek (Strength Coach) | `bust` | `threequarter` | `excited` | `am_adam` | Energetic evidence-based coach cutting through gym bro myths with simple overload programming. |
| `niche_ft_nutr` | `chloe` | Chloe (Sports Nutritionist) | `bust` | `threequarter` | `calm` | `af_bella` | Clear registered dietitian explaining protein targets, hydration, and realistic meal prep. |
| `niche_dv_lead` | `kenji` | Kenji (Staff Engineer) | `bust` | `threequarter` | `calm` | `am_michael` | Methodical systems architect focused on p95 latency, caching discipline, and clean abstractions. |
| `niche_dv_sre` | `zara` | Zara (Principal SRE) | `bust` | `threequarter` | `firm` | `af_bella` | Incisive reliability engineer who shares outage postmortems, alerts, and rollout safeguards. |
| `niche_hi_narrator` | `arthur` | Arthur (Archivist) | `bust` | `threequarter` | `calm` | `bm_george` | Atmospheric documentary narrator bringing primary sources, maps, and forgotten trade routes alive. |
| `niche_hi_expl` | `eleanor` | Eleanor (Historian) | `bust` | `threequarter` | `calm` | `bf_emma` | Curious field historian connecting archival letters and cartography to modern headlines. |
| `niche_ca_manager` | `hannah` | Hannah (Hiring Mgr) | `bust` | `threequarter` | `firm` | `af_bella` | Sharp yet fair hiring manager probing ownership, trade-offs, and measurable impact. |
| `niche_ca_cand` | `mateo` | Mateo (Candidate) | `bust` | `threequarter` | `calm` | `am_michael` | Thoughtful senior candidate learning to turn nerve-wracking interview prompts into crisp STAR+ stories. |
| `niche_tr_host` | `sofia` | Sofia (Traveler) | `bust` | `threequarter` | `excited` | `af_heart` | Curious city-break explorer finding affordable transit hacks, side-street cafes, and hidden viewpoints. |
| `niche_tr_guide` | `diego` | Diego (City Guide) | `bust` | `threequarter` | `calm` | `am_adam` | Laid-back local guide sharing neighborhood pacing, off-peak windows, and authentic food spots. |
| `niche_gm_host1` | `kai` | Kai (Podcast Host) | `bust` | `threequarter` | `excited` | `am_adam` | Sharp, energetic co-op podcast host championing inventive indie mechanics over bloated sequels. |
| `niche_gm_host2` | `riya` | Riya (Co-Host) | `bust` | `threequarter` | `excited` | `af_heart` | Witty, analytical co-host dissecting game art direction, pacing, and player-time respect. |
| `niche_gm_indie` | `pixel` | Pixel (Indie Dev) | `bust` | `threequarter` | `calm` | `am_michael` | Scrappy solo game creator explaining tight core loops, playtest surprises, and pixel polish. |

## 9. Copy-Ready Production Examples (Validated `.stage2d` v2)

### A. Single-File Solo Explainer (`stage2d: 2`, CharAI v2 + Choreography)
```stage2d
---
stage2d: 2
title: "Three Investing Myths"
aspect: 9:16
theme: niche_personal_finance
captions: karaoke_pop
characters:
  elena: niche_pf_host
---

=== @character elena
id: niche_pf_host
workspace: local_default
name: "Elena (Finance Host)"
rig: charai
personality: balanced
persona: "Sharp, calm explainer who uses real numbers and zero hype."
voice: kokoro af_bella speed=1.0 pitch=0 lang=en-US
@charai framing=mid view=threequarter talkStyle=calm action=explain
@charai-skin {"look":"v2","body":{"height":1.7,"weight":0.16},"skin":"#e0ac86","face":{"glasses":"#1e3a5f","smile":0.28},"hair":{"style":"bob","color":"#2b1f1b"},"wear":{"top":{"color":"#0f2544","sleeves":1.8,"length":0.62,"lapel":true,"under":"#f7f3ea"},"legs":{"color":"#1b2638"},"hold":{"type":"clipboard","color":"#c89b3c"}}}

=== Opening Hook
@scene id=scene_hook backdrop=trading_floor_desk transition=none duration=0 foregroundProp=ticker_monitor propLoop=bob
@cast elena x=-0.42 y=1 scale=1 z=2 facing=right enter=slide_left loop=float easing=ease_out
ELENA [surprised, point, split_with_graphic, action=shakehead, pause=420, id=beat_1]: Stop leaving your emergency fund in zero-interest checking.
@graphic animated_chart layout=overlay_top anchor=beat_1 pct=0..1 enter=slide_up id=mg_chart_1
  chartType: area
  title: "Cash vs Index (10Y)"
  warningBadge: "Inflation Drag"
  points: Y1=10, Y5=24, Y10=52
  override 9:16: layout=overlay_top scale=0.95
@sfx whoosh anchor=beat_1 offset=0.15 volume=0.4 source=remotion_sfx id=sfx_1
```

### B. Standalone CharAI v2 Character Spec (`characters/leo.stage2d`)
```stage2d
---
stage2d-character: 1
id: niche_ck_chef
workspace: local_default
name: "Leo (Executive Chef)"
rig: charai
personality: energetic
persona: "Passionate food-science chef teaching restaurant emulsions and heat control."
voice: kokoro am_michael speed=1.0 pitch=0 lang=en-US
---

@charai framing=full view=threequarter talkStyle=excited
@charai-skin {"look":"v2","body":{"height":1.76,"weight":0.34,"muscle":0.22},"skin":"#dda682","face":{"beard":"stubble","beardColor":"#2b201a","smile":0.38},"hair":{"style":"short","color":"#2b201a"},"hat":{"type":"chef","color":"#faf6ee","band":"#d6cfc2"},"wear":{"top":{"color":"#faf6ee","sleeves":1.35,"length":0.5,"buttons":3,"double":true},"apron":"#c8552e","legs":{"color":"#2c3038"},"hold":{"type":"kettle","color":"#b87333"}},"shoes":{"style":"shoe","color":"#2b201a"}}
```

### C. Full-Capability SOTA 9:16 Debate Reel ("Stop Paying Cash — The 3% Tax")
Showcases **two custom CharAI v2 rigs** (`framing=mid` + `framing=full` with outfits & valid held props), `verticalLayout: split_vertical` + `two_shot` debate beats, stage choreography (`enter=`, `loop=`, `propLoop=`), `kinetic_headline`, `hand_draw_reveal`, `icon_grid`, `animated_chart`, `comparison_cards`, `quote_card`, `brand_endcard` (`layout=full_scene`), and timed `@sfx`:
```stage2d
---
stage2d: 2
title: "Stop Paying Cash (The Hidden 3% Tax)"
aspect: 9:16
verticalLayout: split_vertical
theme: creator_dark_amber
captions: karaoke_pop
characters:
  maya: avatar_custom_maya_fin
  devon: avatar_custom_devon_skeptic
---

=== @character maya
id: avatar_custom_maya_fin
workspace: local_default
name: "Maya (Finance Strategist)"
rig: charai
personality: energetic
persona: "Direct, sharp personal-finance strategist who exposes hidden fee math."
voice: kokoro af_bella speed=1.04 pitch=0 lang=en-US
@charai framing=mid view=threequarter talkStyle=excited action=explain
@charai-skin {"look":"v2","body":{"height":1.69,"weight":0.16},"skin":"#d8a07a","face":{"glasses":"#eab308","lashes":true,"smile":0.28},"hair":{"style":"wavy","color":"#241b18"},"wear":{"top":{"color":"#172554","sleeves":1.8,"length":0.62,"lapel":true,"under":"#f8fafc"},"legs":{"color":"#0f172a"},"hold":{"type":"clipboard","color":"#d4a853"}},"shoes":{"style":"shoe","color":"#1e293b"}}

=== @character devon
id: avatar_custom_devon_skeptic
workspace: local_default
name: "Devon (Cash Purist)"
rig: charai
personality: balanced
persona: "Relatable everyday shopper skeptical of credit card tricks."
voice: kokoro am_adam speed=1.0 pitch=0 lang=en-US
@charai framing=full view=threequarter talkStyle=firm action=shrug
@charai-skin {"look":"v2","body":{"height":1.8,"weight":0.28,"muscle":0.2},"skin":"#b87d56","face":{"beard":"stubble","beardColor":"#1d1815","smile":0.1},"hair":{"style":"short","color":"#1d1815"},"wear":{"top":{"color":"#334155","sleeves":1.8,"length":0.44,"collar":"hood"},"legs":{"color":"#1e293b","length":1.85},"hold":{"type":"phone","color":"#0f172a"}},"shoes":{"style":"sneaker","color":"#e2e8f0","sole":"#475569"}}

=== Viral Hook: The Cash Tax
@scene id=scene_hook backdrop=retro_bank_1983 transition=none duration=0 foregroundProp=desk_mic propLoop=bob
@cast maya x=-0.42 y=1 scale=1 z=2 facing=right enter=slide_left loop=float easing=ease_out
@cast devon x=0.42 y=1 scale=1 z=2 facing=left enter=slide_right loop=none easing=ease_out
MAYA [surprised, point, two_shot, action=beckon, id=b1]: Stop paying cash right now. You are tipping Visa three percent just to buy groceries.
@graphic kinetic_headline layout=overlay_top anchor=b1 pct=0..1 enter=pop sfx=vineBoom id=mg_hook
  topLine: "STOP PAYING CASH"
  vsLabel: "VS"
  bottomLine: "HIDDEN 3% TAX"
  showSplitArrows: true
@sfx vineBoom anchor=b1 offset=0.1 volume=0.40 source=remotion_sfx id=sfx_hook
DEVON [surprised, shrug, two_shot, action=shrug, id=b2]: Wait — what? I use cash so I avoid card fees!
MAYA [smug, laugh, split_with_graphic, action=shakehead, id=b3]: That is the biggest lie in your wallet. Watch the math draw itself.
@graphic hand_draw_reveal layout=overlay_top anchor=b3 pct=0..1 enter=fade sfx=pageTurn id=mg_draw
  textOrPath: "$1,200/YR"
  mode: number
  showPenHand: true
  sublabel: "Hidden swipe markup per household"

=== The Rigged Swipe Economics
@scene id=scene_pitch backdrop=startup_pitch_stage transition=wipe duration=0.3 foregroundProp=whiteboard_easel propLoop=sway
@cast maya x=-0.42 y=1 scale=1 z=2 facing=right toOffsetX=28 toScale=1.06 easing=ease_in_out
@cast devon x=0.42 y=1 scale=1 z=2 facing=left
MAYA [happy, explain, two_shot, action=explain, id=b4]: Every tap bakes merchant fees right into the shelf price.
@graphic icon_grid layout=overlay_top anchor=b4 pct=0..1 enter=pop sfx=uiSwitch id=mg_grid
  toggleLeft: "SHELF"
  toggleRight: "FEE"
  rows: 2
  cols: 5
  iconName: dollar
  filledEndCount: 3
  caption: "3% built into every grocery tag"
DEVON [angry, point, two_shot, action=scratchhead, id=b5]: Okay, where does that three percent actually go?
MAYA [smug, explain, split_with_graphic, action=count, id=b6]: Stores pay three percent. You get one back. Banks pocket the spread.
@graphic animated_chart layout=overlay_top anchor=b6 pct=0..1 enter=slide_up sfx=ding id=mg_chart
  chartType: bar
  title: "Every $100 Swipe"
  warningBadge: "25% APR Trap"
  points: Store Fee=3, Cashback=1, Bank Keeps=2
@sfx ding anchor=b6 offset=0.15 volume=0.35 source=remotion_sfx id=sfx_chart

=== The Plot Twist: Cash Loses
@scene id=scene_twist backdrop=finance_slate_studio transition=slide duration=0.3 foregroundProp=ticker_monitor propLoop=bob
@cast maya x=-0.42 y=1 scale=1 z=2 facing=right
@cast devon x=0.42 y=1 scale=1 z=2 facing=left
MAYA [angry, shrug, split_with_graphic, action=dismiss, id=b7]: Stores never run two price tags. Cash pays the exact same markup.
@graphic comparison_cards layout=full_scene anchor=b7 pct=0..1 enter=slide_up sfx=vineBoom id=mg_cmp
  leftTitle: "You (Paying Cash)"
  leftIcon: x
  left: "Pays 100% Markup Price", "Gets $0 Cashback"
  rightTitle: "Autopay Card"
  rightIcon: check
  right: "Pays Same Shelf Price", "Claws Back 1% to 2%"
  bridgeBadge: vs
DEVON [surprised, explain, two_shot, action=facepalm, id=b8]: So paying cash just funds everyone else’s points?

=== The Loop-Worthy Outro
@scene id=scene_outro backdrop=closing_studio transition=fade duration=0.3 foregroundProp=desk_mic
@cast maya x=-0.42 y=1 scale=1 z=2 facing=right
@cast devon x=0.42 y=1 scale=1 z=2 facing=left
MAYA [happy, point, split_with_graphic, action=nod, id=b9]: Bingo. Take the cashback, set autopay in full, and pay zero interest.
@graphic quote_card layout=overlay_top anchor=b9 pct=0..1 enter=fade sfx=uiSwitch id=mg_quote
  title: "Take the 2%. Pay $0 interest."
  subtitle: "Wealth Logic Playbook"
  value: "Rule #1"
DEVON [happy, laugh, two_shot, action=thumbsup, id=b10]: Save this before your next grocery run and follow for more!
@graphic brand_endcard layout=full_scene anchor=b10 pct=0..1 enter=fade sfx=whoosh id=mg_end
  headline: "FOLLOW FOR MORE"
  tagline: "Hidden Math Behind Your Money"
  handle: "@wealthlogic"
```
