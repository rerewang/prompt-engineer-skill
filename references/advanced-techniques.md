# Advanced Prompt Engineering Techniques (2025-2026)

> Compiled from official documentation, academic research, and 3000+ curated examples

## Table of Contents
1. [Weighting & Emphasis](#weighting--emphasis)
2. [Negative Prompt Strategies](#negative-prompt-strategies)
3. [Platform Parameters](#platform-parameters)
4. [Chain Prompting](#chain-prompting)
5. [Reference Image Integration](#reference-image-integration)
6. [Quality Boosters](#quality-boosters)
7. [Common Mistakes](#common-mistakes)

---

## Weighting & Emphasis

### Stable Diffusion Syntax

**Numerical Weights (Parentheses)**:
```
(element:1.4)    # 40% stronger emphasis
(element:0.8)    # 20% weaker emphasis  
((element))      # Nested = exponential increase
```

**Real Example**:
```
(masterpiece:1.4), (highly detailed:1.3), (cinematic lighting:1.2),
beautiful woman, (flowing red dress:1.5), fantasy forest,
(magical particles:0.9), soft focus background
```

### Midjourney Weight Control

**Multi-Prompt Weights**:
```
hot air balloon::2 desert landscape::1 sunset::1.5
# Format: element::weight
```

**Image Weight Parameter**:
```
/imagine prompt: [image URL] futuristic cityscape --iw 2
# --iw range: 0 to 3 (default: 1)
# Higher = more influence from reference image
```

---

## Negative Prompt Strategies

### Essential Negative Prompts by Platform

**Stable Diffusion - Quality Control**:
```
Negative prompt: (worst quality:1.4), (low quality:1.4), (normal quality:1.4),
lowres, bad anatomy, bad hands, text, error, missing fingers,
extra digit, fewer digits, cropped, jpeg artifacts, signature,
watermark, username, blurry, artist name
```

**Stable Diffusion - Style Removal**:
```
Negative: monochrome, lowres, bad anatomy, worst quality, low quality,
ugly, duplicate, morbid, mutilated, extra fingers, mutated hands,
poorly drawn hands, poorly drawn face, mutation, deformed
```

**Midjourney (V7/V6)**:
```
# Use --no parameter instead of negative prompts
--no blur, watermark, text, distortion, artifacts
```

### Advanced Layering Strategy

Organize negatives in tiers:

```
Primary (Quality):     (bad composition:1.3), (poorly lit:1.2)
Secondary (Content):   deformed, ugly, abnormal, malformed
Technical (Artifacts): jpeg artifacts, compression, pixelated
```

---

## Platform Parameters

### Midjourney V7 (2025)

**Complete Parameter Reference**:

| Parameter | Values | Purpose |
|-----------|--------|---------|
| `--ar` | `16:9`, `1:1`, `9:16`, `3:2`, etc. | Aspect ratio |
| `--style` | `raw`, `expressive` | Processing intensity |
| `--stylize` | `0-1000` (default: 100) | Artistic interpretation level |
| `--chaos` | `0-100` | Variation range |
| `--quality` | `.25`, `.5`, `1`, `2` | Render quality/cost |
| `--weird` | `0-3000` | Experimental/unusual results |
| `--tile` | - | Seamless patterns |
| `--no` | `[elements]` | Negative prompting |
| `--iw` | `0-3` | Image weight (with image URL) |
| `--sref` | `[URL]` | Style reference |

**Proven Quality Formula**:
```
[detailed subject], [artistic style reference], [lighting spec],
[camera/composition details], shot on Fujifilm, depth of field
--ar 16:9 --style raw --stylize 150
```

### Stable Diffusion 3.5 / SDXL

**Quality Booster Templates**:

**Photorealistic Base**:
```
(masterpiece:1.4), (best quality:1.4), (photorealistic:1.4),
ultra high res, RAW photo, 8k uhd, dslr, high quality,
film grain, professional photography
```

**Artistic Enhancement**:
```
(masterpiece:1.4), (best quality:1.3), (illustration:1.2),
highly detailed, beautiful detailed eyes, beautiful detailed sky,
cinematic lighting, ultra detailed, depth of field
```

**Anime/Illustration**:
```
(masterpiece:1.4), (best quality:1.4), beautiful anime style,
detailed background, vibrant colors, sharp focus,
professional illustration, trending on pixiv
```

### DALL-E 3 / GPT-4o

**Natural Language Advantage**:

DALL-E 3 excels with descriptive, narrative prompts:

```
❌ BAD (keyword stacking):
"cat, blue eyes, forest, fantasy, magical, detailed"

✅ GOOD (narrative description):
"A majestic blue-eyed cat sitting in an enchanted forest clearing,
surrounded by floating magical orbs that cast a soft turquoise glow.
The scene is rendered in a painterly fantasy style with rich detail
and atmospheric depth."
```

**Style References**:
```
# Artistic Styles:
in the style of [Hayao Miyazaki/Studio Ghibli]
rendered as a [Renaissance oil painting]
[Art Nouveau poster] aesthetic
[1970s sci-fi book cover] style

# Technical Styles:
isometric 3D render
architectural blueprint style
vintage National Geographic photograph
hyperrealistic digital art
```

### FLUX (2025)

**Reasoning-Focused Prompting**:
- Excels at compositional reasoning and spatial understanding
- Strong attribute binding capabilities
- Best with detailed relationship descriptions

```
A red sphere resting on top of a blue cube, which sits on a green cylinder,
all arranged on a wooden table with dramatic side lighting creating distinct shadows
```

---

## Chain Prompting (Progressive Refinement)

Build complexity in layers:

**Step 1 - Basic Concept**:
```
medieval castle on a hill
```

**Step 2 - Add Composition**:
```
medieval castle on a hill, sunset, dramatic clouds,
winding path leading to entrance
```

**Step 3 - Style Layer**:
```
medieval castle on a hill, sunset, dramatic clouds,
winding path leading to entrance, fantasy art style,
detailed architecture, atmospheric perspective
```

**Step 4 - Technical Polish**:
```
medieval castle on a hill, sunset, dramatic clouds,
winding path leading to entrance, fantasy art style,
detailed architecture, atmospheric perspective,
painted by Andreas Rocha, trending on ArtStation,
highly detailed, cinematic lighting --ar 16:9 --stylize 200
```

---

## Reference Image Integration

### Midjourney Image Prompting

**Basic Image Reference**:
```
/imagine [IMAGE_URL] [text description] --iw 1.5
# Balance between reference fidelity and creative interpretation
```

**Style Reference (--sref)**:
```
/imagine modern office interior --sref [STYLE_IMAGE_URL]
# Applies aesthetic without copying content
```

**Best Practices**:
- Use `--iw 0.5-1.0` for subtle influence
- Use `--iw 1.5-2.5` for strong adherence
- Combine with style references for maximum control

### Stable Diffusion ControlNet

```
# In WebUI with ControlNet:
Positive: (masterpiece:1.4), fantasy warrior, detailed armor
ControlNet: [pose reference image] + OpenPose
            [depth map] for environment matching
```

---

## Quality Boosters

### Universal Quality Enhancers

**Visual Fidelity**:
```
masterpiece, best quality, high quality, ultra detailed,
8k resolution, highly detailed, intricate details,
professional, sharp focus, perfect composition
```

**Rendering Technology** (for 3D/CGI styles):
```
octane render, unreal engine 5, ray tracing,
physically based rendering, volumetric lighting,
photorealistic rendering, global illumination
```

**Artistic Authority Signals**:
```
trending on ArtStation, featured on Behance,
award-winning photography, professional concept art,
museum quality, gallery exhibition worthy
```

### Platform-Specific Magic Keywords

**Stable Diffusion Power Combos**:
```
# Photo Realism:
(photorealistic:1.4) + RAW photo + DSLR + film grain + bokeh

# Fantasy/Concept Art:
concept art + matte painting + environment design + atmospheric

# Portrait Enhancement:
beautiful detailed eyes + perfect face + symmetrical features +
professional makeup + studio lighting
```

**Midjourney Style Shortcuts**:
```
"professionally color graded"
"cinematic film still"
"shot on ARRI Alexa"
"by [photographer name]"
"trending on ArtStation"
```

### Lighting Keywords

**Essential Lighting Terms**:
```
# Natural:
golden hour, blue hour, sunrise, sunset, overcast, diffused light

# Studio:
softbox, rim light, key light, fill light, backlight, three-point lighting

# Cinematic:
volumetric lighting, god rays, chiaroscuro, dramatic shadows,
lens flare, atmospheric haze, subsurface scattering

# Technical:
global illumination, ambient occlusion, ray tracing,
caustics, indirect lighting
```

### Camera & Composition Keywords

**Camera Angles**:
```
bird's eye view, dutch angle, extreme close-up,
establishing shot, over the shoulder, POV shot,
low angle, high angle, worm's eye view
```

**Composition Techniques**:
```
rule of thirds, golden ratio, symmetrical, leading lines,
negative space, frame within a frame, depth layers,
foreground-midground-background
```

**Technical Specs**:
```
35mm lens, 85mm portrait, macro lens, wide angle,
fisheye, telephoto, tilt-shift, shallow depth of field,
bokeh, aperture f/1.4, long exposure
```

---

## Common Mistakes & Fixes

| **Mistake** | **Fix** |
|-------------|---------|
| Too many conflicting styles | Choose ONE primary style, add subtle modifiers |
| Vague subject description | Be specific: "golden retriever puppy" not "dog" |
| Missing lighting info | Always specify: "golden hour", "studio lighting", etc. |
| Ignoring aspect ratio | Match output to use case: 16:9 (web), 3:2 (print), 9:16 (mobile) |
| Over-weighting everything | Use weights sparingly on 2-3 key elements max |
| Generic quality boosters | Replace "high quality" with specific terms like "8k", "ultra detailed" |
| No negative prompts (SD) | Always include negative prompts for Stable Diffusion |
| Prompt too long (200+ tokens) | Most models truncate; front-load important details |
| Keyword stuffing | Use natural progression of ideas, not random word lists |
| Inconsistent art direction | Align style, mood, and technical specs coherently |

---

## Template-Based Systems

### Product Photography Template
```
[PRODUCT] on [SURFACE/BACKGROUND],
[LIGHTING TYPE], [ANGLE/COMPOSITION],
[BRAND AESTHETIC], commercial photography,
professional product shot, studio lighting
--ar 3:2 --style raw
```

### Character Design Template
```
(masterpiece:1.4), full body portrait of [CHARACTER],
[CLOTHING/OUTFIT DETAILS], [POSE/ACTION],
[ENVIRONMENT/BACKGROUND], [ART STYLE],
detailed character design, professional illustration,
trending on ArtStation
```

### Landscape Photography Template
```
[LANDSCAPE TYPE] at [TIME OF DAY], [WEATHER/ATMOSPHERE],
[KEY FEATURES], [FOREGROUND ELEMENTS],
[CAMERA/LENS], professional nature photography,
[LIGHTING QUALITY], [COLOR GRADING]
--ar 16:9 --style raw --stylize [100-200]
```

---

## Case Studies: Before/After Optimization

### Example 1: Product Photography

**Before (Weak)**:
```
a watch
```

**After (Optimized - Midjourney)**:
```
luxury chronograph watch with blue dial, floating on white marble surface,
dramatic side lighting creating sharp shadows, reflective glass crystal,
commercial product photography, studio setup, medium format camera,
shallow depth of field, ultra sharp focus on watch face
--ar 3:2 --style raw --stylize 50 --quality 2
```

**Result**: Professional e-commerce ready vs. generic snapshot

---

### Example 2: Character Illustration

**Before (Generic)**:
```
anime girl in forest
```

**After (Optimized - Stable Diffusion)**:
```
(masterpiece:1.4), (best quality:1.4), beautiful anime character,
(detailed face:1.3), (sparkling green eyes:1.2), long flowing silver hair,
wearing elegant white dress with gold embroidery,
standing in enchanted forest clearing, (magical particles:1.2),
soft dappled sunlight through trees, (bokeh background:1.1),
professional anime illustration, trending on pixiv, highly detailed

Negative: (worst quality:1.4), (low quality:1.4), bad anatomy,
bad hands, extra fingers, deformed, blurry, watermark
```

**Result**: Portfolio-quality character art vs. basic sketch

---

### Example 3: Landscape Photography

**Before**:
```
mountain landscape --ar 16:9
```

**After (Optimized - Midjourney)**:
```
breathtaking alpine mountain range at golden hour, dramatic snow-capped peaks
piercing through cloud layer, winding glacial river in valley below,
wildflower meadow in foreground, epic landscape photography,
shot on Canon EOS R5, 16-35mm ultra-wide lens, graduated ND filter,
professional nature photography, National Geographic quality,
volumetric atmospheric haze, rich color grading
--ar 16:9 --style raw --stylize 150 --chaos 10
```

**Result**: Award-worthy landscape vs. tourist snapshot

---

## Key Takeaways

✅ **Structure is Everything**: Subject + Context + Style + Technical  
✅ **Platform Matters**: Optimize syntax for your specific tool  
✅ **Specificity Wins**: "Golden retriever puppy" > "dog"  
✅ **Layer Progressively**: Start simple, add complexity  
✅ **Use Negative Prompts**: Essential for Stable Diffusion quality  
✅ **Reference the Greats**: Mention artists, photographers, or styles  
✅ **Technical Keywords Matter**: "8k", "octane render", "DSLR" add authority  
✅ **Iterate Systematically**: Change one variable at a time  
✅ **Save What Works**: Build a personal template library  
✅ **Stay Current**: Prompt engineering evolves with each model update  

---

**Sources**: DiffusionDB (2M prompts), FLUX-Reason-6M, PromptHero, Official Midjourney/Stability AI docs, Academic research papers (2025-2026)
