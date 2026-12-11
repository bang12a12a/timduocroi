---
name: google-vids-keyframe
description: >-
  Generates visually consistent 9:16 keyframe images (using the image-generator
  Nano Banana subagent) paired with concise Google Vids (Veo 3 / 3.1) Image-to-Video
  motion and ASMR prompts for TikTok Affiliate videos. Activate this skill whenever
  the user asks to create images, keyframes, scenes, scripts, or prompts for
  Google Vids / Veo video production in this project.
---

# Google Vids "Image-First -> Video" Consistency Skill

This workflow eliminates scene mismatch across cuts in **Google Vids (Veo 3 / 3.1)** by locking visual details in a `9:16` starting image first, then feeding Google Vids a focused **Motion + Camera + ASMR** prompt.

## 1. Signature Room Anchors (Visual Consistency Rule)

Every scene generated for this channel MUST share one of the two signature spaces unless explicitly overridden:

* **Night Cozy Anchor (`night_chill` — Nến thơm, Tinh dầu, Xịt gối, Trà ngủ ngon):**
  Dark walnut wooden desk in foreground, warm amber bedside lamp glowing on the back-right corner, rain-streaked glass window at night in the soft-focus background, shallow depth of field, warm cozy 35mm film aesthetic, vertical `9:16` portrait framing.
* **Morning Office Anchor (`morning_desk` — Cafe muối, Trà gạo lứt, Xịt phòng sáng):**
  Natural oak wooden desk surface, sheer white window curtain on the back-left filtering golden morning sunlight and leaf shadows, blurred small green indoor plant in the far corner, bright clean minimalist aesthetic, vertical `9:16` portrait framing.

## 2. Step-by-Step Execution Procedure

When the user asks to prepare assets for a video (e.g., `V01`, `S01`, or a new product):

### Step 1: Generate or Reuse Anchor & Scene Keyframes (`9:16`)
1. Check `assets/room_anchors/` and `assets/keyframes/<video_id>/` first.
2. Invoke the **`image-generator`** subagent (Nano Banana) to generate each scene's starting `9:16` vertical image:
   * **Scene 1 (`scene_01.png`):** Include the full Night or Morning Anchor description + the specific subject/prop state at second `0`. Explicitly forbid any text, logos, watermarks, or visible open mouths.
   * **Scene 2 (`scene_02.png`):** Pass the saved absolute file path of `scene_01.png` (or the room anchor image in `assets/room_anchors/`) in the brief to `image-generator` so Nano Banana edits/re-angles **the exact same room, desk grain, and lamp**, ensuring 100% continuity across cuts!
   * **Optional Product Scene (`scene_03_product.png`):** If a real Shop Mall product cutout exists in `assets/products_png/`, composite it cleanly on CapCut over the background plate, OR ask `image-generator` to place the exact product image onto the empty anchor desk **without altering product shape, label text, or colors** (verify label text afterwards; if any small Vietnamese text shifts, instruct the user to overlay the original PNG in CapCut).
3. Save/copy the resulting images into `assets/keyframes/<video_id>/` with clear names (`scene_01.png`, `scene_02.png`).

### Step 2: Output Paired Google Vids Motion Prompts (Strict Rules)
Because Google Vids `Generate -> Upload image` already sees all objects from the uploaded keyframe, **DO NOT** write long object descriptions in the video prompt (which causes Veo to hallucinate or morph objects). Follow this 4-part formula (25–40 words max):

```text
[1. Subject Motion] + [2. Locked Elements] + [3. Camera Movement] + [4. ASMR Audio & Exclusions]
```

* **Good Google Vids Motion Prompt Example:**
  `Subtle slow push-in camera. Gentle warm steam rises from the teacup and the wooden candle wick flickers softly while raindrops slide down the background window. Desk and cup remain completely still. Authentic crackling wick and soft rain ASMR audio, no speech, no music, no text.`

### Step 3: Provide the Exact Google Vids UI Checklist
Remind the user cleanly:
1. In Google Vids: `File` -> `Video size` (Kích thước video) -> **`Vertical (9:16)`**.
2. Right sidebar: `Generate` (Veo) -> **`Upload image`** -> Select `scene_01.png` -> Paste Motion Prompt 1.
3. Repeat for `scene_02.png` -> Export or assemble with Voiceover + real product PNG in CapCut at `1080p 30fps`.

## 3. Validation Checklist
* Confirm generated keyframe files exist in `assets/keyframes/<video_id>/` and are vertical `9:16`.
* Confirm zero garbled text or distorted product packaging appears in keyframes.
* Confirm every Google Vids Motion Prompt ends with `no speech, no music, no text`.
