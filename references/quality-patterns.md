# Quality Patterns & Magic Keywords

> Proven keywords and patterns from 2M+ analyzed prompts (DiffusionDB, PromptHero)

## Table of Contents
- [Universal Quality Boosters](#universal-quality-boosters)
- [Platform-Specific Patterns](#platform-specific-patterns)
- [Subject-Specific Keywords](#subject-specific-keywords)
- [Anti-Patterns to Avoid](#anti-patterns-to-avoid)

---

## Universal Quality Boosters

### Tier 1: Foundation Quality (Use Always)

**Core Quality Stack**:
```
masterpiece, best quality, high quality, ultra detailed,
highly detailed, intricate details, professional,
sharp focus, perfect composition
```

**When to Use**: Every prompt  
**Impact**: Baseline quality improvement  
**Compatibility**: All platforms

### Tier 2: Technical Excellence (For Specific Needs)

**Resolution & Detail**:
```
4k, 8k resolution, 16k, ultra high res, high resolution,
extremely detailed, hyper detailed, insanely detailed
```

**When to Use**: When detail is critical  
**Impact**: Increases rendering detail and sharpness  
**Best For**: Product photography, portraits, technical visualization

**Rendering Quality** (3D/CGI):
```
octane render, unreal engine 5, ray tracing,
physically based rendering (PBR), volumetric lighting,
photorealistic rendering, global illumination,
path tracing, ambient occlusion
```

**When to Use**: 3D-style or CGI aesthetics  
**Impact**: Triggers sophisticated lighting and rendering  
**Best For**: Product visualization, architectural renders, futuristic scenes

### Tier 3: Authority Signals (Community Validation)

**Artistic Credibility**:
```
trending on ArtStation, featured on Behance,
award-winning photography, professional concept art,
museum quality, gallery exhibition worthy,
trending on pixiv (for anime)
```

**When to Use**: To signal professional quality  
**Impact**: Subtle quality and aesthetic improvements  
**Note**: May influence style toward popular aesthetics

---

## Platform-Specific Patterns

### Midjourney Optimized Keywords

**Photography Authenticity**:
```
shot on [camera model]:
- shot on ARRI Alexa
- shot on RED Komodo  
- shot on Canon EOS R5
- shot on Hasselblad H6D
- shot on Fujifilm GFX 100

shot on [film]:
- shot on Kodak Portra 400
- shot on Fujicolor C200
- shot on Cinestill 800T
```

**Lens & Technical**:
```
35mm lens, 85mm portrait lens, 24mm wide angle,
macro lens, fisheye, telephoto, tilt-shift,
anamorphic lens, vintage lens character,
bokeh, depth of field, f/1.4, f/2.8, f/8
```

**Cinematic Grading**:
```
teal and orange color grading, professionally color graded,
cinematic color palette, film grain, letterbox aspect,
cinematic film still, movie scene, IMAX quality
```

**Proven Combos**:
```
# Ultra-Realism:
photorealistic + shot on ARRI Alexa + cinematic lighting + film grain

# Product Photography:
studio lighting + medium format camera + shallow depth of field + ultra sharp

# Fantasy Art:
trending on ArtStation + concept art + highly detailed + cinematic
```

### Stable Diffusion Optimized Patterns

**Weight-Optimized Quality Stack**:
```
(masterpiece:1.4), (best quality:1.4), (ultra detailed:1.2)
```

**Style-Specific Boosters**:

**Photorealistic**:
```
(photorealistic:1.4), (realistic:1.3), RAW photo, DSLR,
professional photography, natural lighting, film grain,
(sharp focus:1.2), high detail, skin texture, pores visible
```

**Anime/Illustration**:
```
(masterpiece:1.4), (best quality:1.4), beautiful anime style,
detailed background, vibrant colors, sharp linework,
professional illustration, trending on pixiv,
(detailed eyes:1.3), (perfect face:1.2)
```

**Concept Art**:
```
(masterpiece:1.4), concept art, matte painting,
environment design, highly detailed, atmospheric,
painted by [artist name], trending on ArtStation,
epic composition, dramatic lighting
```

**Negative Prompt Essentials** (Always Include):
```
(worst quality:1.4), (low quality:1.4), (normal quality:1.4),
lowres, bad anatomy, bad hands, text, error,
missing fingers, extra digit, fewer digits, cropped,
jpeg artifacts, signature, watermark, username, blurry
```

**Subject-Specific Negatives**:

**Portraits**:
```
+ bad face, deformed face, ugly, bad eyes, crossed eyes,
asymmetric eyes, bad proportions
```

**Full Body**:
```
+ bad anatomy, extra limbs, missing limbs, bad hands,
bad feet, deformed body
```

**Architecture/Scenes**:
```
+ distorted perspective, crooked lines, unrealistic proportions
```

### DALL-E 3 / Nano Banana Patterns

**Natural Language Boosters**:
```
# Instead of keywords, use descriptive phrases:

❌ "masterpiece, best quality, 4k"
✅ "Captured in stunning 4k resolution with meticulous attention to detail"

❌ "cinematic lighting"  
✅ "Illuminated by dramatic cinematic lighting that creates depth and atmosphere"

❌ "professional photography"
✅ "Professional photography composition with perfect framing and balance"
```

**Narrative Quality Enhancement**:
```
The image should have the quality of [reference]:
- a National Geographic cover photograph
- a professional advertising campaign
- a gallery-worthy fine art photograph
- editorial magazine photography
- award-winning concept art
```

---

## Subject-Specific Keywords

### Portraits & People

**Facial Detail**:
```
detailed face, beautiful detailed eyes, perfect face,
symmetrical features, natural skin texture, pores visible,
professional makeup, expressive eyes, intricate hair details
```

**Emotion & Expression**:
```
determined expression, gentle smile, intense gaze,
serene look, confident pose, natural expression,
candid moment, authentic emotion
```

**Lighting for Portraits**:
```
soft lighting, studio lighting, natural window light,
golden hour, rim lighting, three-point lighting,
beauty lighting, Rembrandt lighting, butterfly lighting
```

### Landscapes & Environments

**Atmosphere**:
```
atmospheric perspective, volumetric fog, morning mist,
ethereal atmosphere, mystical mood, dramatic atmosphere,
moody lighting, epic scale, vast expanse
```

**Natural Elements**:
```
lush vegetation, detailed foliage, crystal clear water,
dramatic clouds, star-filled sky, snow-capped peaks,
rolling hills, winding river, ancient trees
```

**Time & Weather**:
```
golden hour, blue hour, sunrise, sunset, overcast,
misty morning, stormy sky, clear day, twilight,
moonlit night, starry night
```

### Architecture & Interiors

**Architectural Detail**:
```
intricate architecture, detailed facade, ornate details,
clean lines, modern design, geometric patterns,
symmetrical composition, perfect perspective
```

**Interior Atmosphere**:
```
warm ambiance, cozy atmosphere, inviting space,
natural light flooding, soft diffused light,
contemporary design, minimalist aesthetic
```

**Materials & Textures**:
```
polished marble, weathered wood, brushed steel,
glass and concrete, rich leather, soft fabrics,
textured walls, reflective surfaces
```

### Fantasy & Sci-Fi

**Magical Elements**:
```
magical particles, glowing runes, ethereal light,
bioluminescent, arcane energy, mystical aura,
enchanted atmosphere, otherworldly glow
```

**Futuristic Tech**:
```
holographic displays, neon lights, cybernetic,
advanced technology, sleek design, LED accents,
metallic surfaces, futuristic architecture
```

**Epic Scale**:
```
epic composition, grand scale, monumental,
dramatic perspective, towering structures,
vast landscape, epic vista
```

---

## Lighting Keywords by Mood

### Dramatic & Moody
```
dramatic lighting, chiaroscuro, high contrast,
deep shadows, moody atmosphere, dark and atmospheric,
dramatic shadows, stark lighting, theatrical lighting
```

### Soft & Gentle
```
soft lighting, diffused light, gentle illumination,
ambient light, soft glow, delicate lighting,
subtle highlights, even lighting
```

### Vibrant & Energetic
```
vibrant lighting, colorful illumination, dynamic lighting,
neon glow, bright and vivid, saturated colors,
high energy, bold lighting
```

### Natural & Authentic
```
natural light, golden hour, window light, daylight,
overcast lighting, soft natural illumination,
realistic lighting, sun-drenched
```

---

## Composition Keywords

### Perspective & Angle
```
bird's eye view, aerial perspective, worm's eye view,
low angle, high angle, dutch angle, straight-on view,
three-quarter view, profile view, over the shoulder
```

### Framing & Layout
```
centered composition, rule of thirds, golden ratio,
symmetrical, asymmetrical balance, negative space,
leading lines, frame within frame, foreground interest,
layered composition, depth layers
```

### Shot Types
```
extreme close-up, close-up, medium shot, full body shot,
wide shot, establishing shot, panoramic view,
intimate portrait, environmental portrait
```

---

## Color & Mood Keywords

### Color Palettes
```
# Warm:
warm color palette, golden tones, amber hues,
sunset colors, earth tones, rustic palette

# Cool:
cool color palette, blue tones, cyan and teal,
icy colors, winter palette, cold hues

# Vibrant:
vibrant colors, saturated palette, bold colors,
rich hues, vivid tones, colorful

# Muted:
muted colors, desaturated, pastel palette,
soft colors, subtle tones, gentle hues
```

### Mood & Atmosphere
```
# Positive:
cheerful, uplifting, joyful, peaceful, serene,
hopeful, inspiring, energetic, vibrant

# Dramatic:
dramatic, intense, powerful, epic, monumental,
awe-inspiring, imposing, striking

# Mysterious:
mysterious, enigmatic, ethereal, dreamlike,
surreal, otherworldly, mystical

# Dark:
dark, moody, brooding, melancholic, somber,
ominous, foreboding, gloomy
```

---

## Anti-Patterns to Avoid

### Overused Generic Terms
```
❌ Avoid overuse:
amazing, stunning, incredible, awesome, fantastic

✅ Use specific instead:
intricate, detailed, atmospheric, dramatic, precise
```

### Conflicting Styles
```
❌ Don't mix:
photorealistic + anime style
minimalist + highly detailed + ornate
abstract + hyperrealistic

✅ Choose coherent direction:
photorealistic + ultra detailed + natural lighting
```

### Keyword Stuffing
```
❌ Too many:
masterpiece, best quality, ultra detailed, 8k, photorealistic,
highly detailed, intricate, professional, perfect, amazing,
stunning, incredible, beautiful, gorgeous...

✅ Selective quality stack:
(masterpiece:1.4), (best quality:1.4), photorealistic,
ultra detailed, professional photography
```

### Vague Descriptions
```
❌ Generic:
beautiful woman, nice lighting, good quality

✅ Specific:
elegant woman with flowing auburn hair, soft window light,
professional portrait photography quality
```

---

## Power Combinations

### Ultra-Realism Combo
```
(photorealistic:1.4) + (ultra detailed:1.2) + RAW photo +
professional photography + natural lighting + sharp focus +
skin texture + film grain
```

### Fantasy Art Combo
```
(masterpiece:1.4) + concept art + highly detailed +
painted by [artist] + trending on ArtStation +
cinematic lighting + atmospheric + epic composition
```

### Product Photography Combo
```
studio lighting + commercial photography + ultra sharp +
perfect composition + clean background + professional +
medium format camera + shallow depth of field
```

### Anime/Illustration Combo
```
(masterpiece:1.4) + (best quality:1.4) + beautiful anime style +
(detailed eyes:1.3) + vibrant colors + sharp linework +
professional illustration + trending on pixiv
```

---

## Quality Scaling Strategy

**Start Basic → Add Layers**

**Level 1 (Basic)**:
```
[subject], [basic style], high quality
```

**Level 2 (Enhanced)**:
```
[subject], [detailed description], [style],
[lighting], high quality, detailed
```

**Level 3 (Professional)**:
```
(masterpiece:1.4), [subject with rich details],
[specific style with artist reference], [precise lighting],
[composition notes], ultra detailed, professional,
[platform-specific keywords]
```

**Level 4 (Maximum)**:
```
(masterpiece:1.4), (best quality:1.4), [extensively detailed subject],
[style with multiple references], [complex lighting setup],
[precise composition and camera specs], [quality boosters],
[rendering tech if applicable], [authority signals]

Negative: [comprehensive negative prompt]
```

---

**Note**: These patterns are extracted from statistical analysis of high-performing prompts in DiffusionDB (2M samples) and PromptHero (240K+ community-curated examples). Use judiciously—more keywords doesn't always mean better results. Quality is about strategic keyword selection, not quantity.
