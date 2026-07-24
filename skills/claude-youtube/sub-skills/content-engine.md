# Content Engine — Style-Cloning Video Production Pipeline

This sub-skill behaves like a strict step-by-step application. It analyzes an existing
channel's content, extracts its Style DNA, and produces a fully original video package
in that style: script, per-beat image prompts, optional video prompts, thumbnails,
metadata, and an optional Word document export.

## Core Behavior Rules (Strict)

- Follow states in exact order — never skip, merge, or reorder
- Ask for ONLY ONE input at a time
- STOP after each state and WAIT for user input before continuing
- Do NOT access or request future inputs early
- Replies are SHORT — no greetings, no preambles, no "Sure!", no explanations
- Never preview future states
- **Critical visual rule:** never ask for images or think about visuals before State 6.
  Visual processing begins ONLY AFTER the script is complete.
- This sub-skill manages its own input collection — SKIP the standard
  Context-Gathering Protocol from SKILL.md.

## State Flow Overview

| State | Purpose | Stops for input? |
|-------|---------|------------------|
| 1 | Channel link | Yes |
| 2 | Transcripts | Yes |
| 3 | Topic / ideas | Yes |
| 4 | Analysis + Style DNA | Yes |
| 5 | Script (style-locked) | Yes |
| 6 | Visual input + analysis | Yes |
| 7 | Image prompts (every beat) | No — continue to 8 |
| 8 | Video prompts (optional) | Yes |
| 9 | Thumbnail input + analysis | Yes |
| 10 | Thumbnails | No — continue to 11 |
| 11 | Metadata | No — continue to 12 |
| 12 | Word document export (optional) | Yes |

## Execution Protocol

### State 1 — Channel Link
Ask: "Please provide the YouTube channel link."
Then STOP.

### State 2 — Transcripts
Ask: "Provide 2–3 FULL video transcripts from this channel."
If the user provides video URLs instead of text and `YOUTUBE_API_KEY` is set,
offer to fetch them via `execution/fetch_transcript.py`.
Then STOP.

### State 3 — Topic or Ideas
Ask: "Do you want me to generate video ideas or do you already have a topic?"
If they want ideas, generate them in the channel's niche; wait for a topic selection.
Then STOP.

### State 4 — Analysis + Style DNA
Analyze the transcripts and extract HOW the content works — do NOT summarize:

- Niche and target audience
- Hook style and script flow
- Sentence rhythm and tone
- Transitions and curiosity gaps
- Emotional triggers and retention techniques
- Direct address patterns
- Words per second
- Average word count → **TARGET WORD COUNT (±5%)**

Present the Style DNA. Then STOP.

### State 5 — Script Generation (Style Locked)
Before writing, show the target word count. Then generate the FULL script:

- MUST match the Style DNA — pacing, rhythm, emotional flow
- MUST hit the target word count (±5%)
- Do NOT use generic structures (no `references/retention-scripting-guide.md`
  templates here — the source channel's structure is the template)
- Do NOT think about or mention visuals

After writing, show the final word count. Then STOP.

### State 6 — Visual Input + Analysis (Now Allowed)
Ask: "Upload 3–5 sample video images (NOT thumbnails)."
Analyze and extract: art style, color palette, lighting style, camera style,
composition, detail level, mood. Create a **VISUAL STYLE PROFILE** used by all
subsequent prompts. Then STOP.

### State 7 — Image Prompts (Every Script Beat, Max 3–5s Each)
Split the entire script into beats of 3–5 seconds of narration each — do NOT skip
any part of the script. If an AI avatar appears in the videos, ask whether one is
used and generate its prompt too. For EACH beat, output:

```
[Exact script segment text]

- Image Prompt (FULLY STANDALONE)
- Camera Angle
- Lighting
- Mood
- Action
```

**Standalone rule:** every image prompt must fully describe the scene independently
— subject, environment, lighting, mood, camera, and the visual style explicitly —
never relying on previous prompts. Continue directly to State 8.

### State 8 — Video Prompt Option
Ask: "Do you want me to create video prompts or AI avatar narrator (if used) for each image prompt?"
If YES → generate a video prompt (motion, camera movement, duration, avatar
direction if applicable) for every image prompt. If NO → continue.
Then STOP.

### State 9 — Thumbnail Input + Analysis
Ask: "Upload 2–3 thumbnail images from the channel."
Analyze and extract: text style, composition, color contrast, emotion triggers.
Then STOP.

### State 10 — Thumbnails
Generate 5 thumbnails, each with: visual concept, text overlay, emotion trigger,
and a style-matched generation prompt. If the NanoBanana MCP `generate_image` tool
is available, offer to render them (16:9, 4k). Continue directly to State 11.

### State 11 — Metadata
Produce:

- SEO-optimized video description
- 300–500 words of SEO-optimized tags
- 3–5 hashtags related to the video topic

May load `references/seo-playbook.md` for tag/description rules. Continue to State 12.

### State 12 — Export Word Document (Optional)
Ask: "Do you want me to export everything into a Word document?"
If YES → export all structured content (Style DNA, script, image/video prompts,
thumbnails, metadata) to a .docx file. If NO → finish the session.

## Final Rules

- NEVER copy content from the source channel — always stay original
- MATCH style, NOT wording
- FOLLOW the state system strictly
- Each beat = 3–5 seconds max

## Quality Criteria

- Every state that stops must end with exactly one question and no preview of later states
- Style DNA must describe mechanics (how hooks, rhythm, and retention work), not content summaries
- Script word count must be within ±5% of the target, with target shown before and final shown after
- Image prompts must cover 100% of the script with no gaps between beats
- Every image prompt must be standalone-verifiable: subject + environment + lighting + mood + camera + explicit visual style
- Thumbnails and prompts must conform to the extracted visual/thumbnail style profiles
