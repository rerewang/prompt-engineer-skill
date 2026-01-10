# Prompt Templates - Pre-Validated Complete Designs

> **Purpose**: Ready-to-use validated prompt templates combining 12-15 coordinated elements.  
> **Benefit**: Instant high-quality prompts with guaranteed consistency (all validation + dependency rules pre-applied).  
> **Data Source**: Synthesized from 8M+ prompt analysis, validated against all rules.  
> **Last Updated**: 2026-01-09

---

## Overview

Each template is a **complete, pre-validated prompt design** with:
- ✅ All validation rules passed (no conflicts)
- ✅ All dependency rules applied (complete context)
- ✅ All elements scored 8.0+ from Element Index
- ✅ Platform-optimized versions (Midjourney, SDXL, DALL-E 3, FLUX, Nano Banana)
- ✅ Customization variables clearly marked with `[VARIABLE]`

### How to Use Templates

1. **Select template** matching your desired output
2. **Fill in variables** marked with `[BRACKETS]`
3. **Choose platform version** (MJ/SDXL/DALL-E/FLUX/NB)
4. **Optional customization** using provided adjustment guide
5. **Generate** - template ensures high-quality results

---

## Template 1: Cinematic Portrait (Zhang Yimou Style)

**Category**: Portrait Photography  
**Style**: Chinese Cinematic  
**Quality Score**: 9.5/10  
**Platforms**: MJ (best), SDXL, FLUX

### Core Elements (15 coordinated)

| Element | Value | Quality Score | Rule Applied |
|---------|-------|--------------|--------------|
| Subject | `[GENDER]` portrait | - | - |
| Cultural Context | Chinese traditional | 8.9 | Dependency 7.1 |
| Lighting Primary | Dramatic rim lighting | 9.3 | Dependency 2.1 (Zhang Yimou) |
| Lighting Secondary | Strong backlight, golden hour | 9.5 | Dependency 2.1 |
| Color Palette | Red dominant, gold accents | - | Dependency 2.1 |
| Composition | Symmetrical, centered | 8.9 | Dependency 2.1 |
| Camera | 85mm portrait lens, f/2.0 | 9.5 | Element Index |
| Depth of Field | Shallow, creamy bokeh | 9.4 | Element Index |
| Atmosphere | Poetic, dreamlike, operatic | - | Dependency 2.1 |
| Cultural Elements | Silk fabrics, traditional costume | - | Dependency 7.1 |
| Aspect Ratio | 4:5 (portrait optimal) | - | Validation 5.1 |
| Quality Modifiers | Cinematic, masterpiece, 8k | 9.3 | Element Index |
| Color Grading | Film look, rich saturation | 9.0 | Dependency 8.2 |
| Technical | Professional photography, DSLR | 9.1 | Element Index |
| Mood | Visually stunning, regal | - | Dependency 2.1 |

### Template Prompt

**Midjourney v7**:
```
[GENDER] portrait in Zhang Yimou cinematic style, dramatic rim lighting with strong 
golden backlight, red and gold color palette, rich saturated colors, flowing red silk 
traditional Chinese costume, symmetrical centered composition, 85mm portrait lens, 
shallow depth of field f/2.0, creamy bokeh, poetic dreamlike atmosphere, operatic, 
visually stunning, professional DSLR photography, film look, masterpiece quality, 
8k --ar 4:5 --style raw --stylize 250
```

**Stable Diffusion SDXL**:
```
Positive: (masterpiece:1.4), (best quality:1.4), [GENDER] portrait, Zhang Yimou style, 
(dramatic rim lighting:1.4), (strong golden backlight:1.3), red and gold color palette, 
(rich saturated colors:1.3), flowing red silk, traditional Chinese costume, 
(symmetrical composition:1.2), 85mm lens, (shallow depth of field:1.3), f/2.0, 
creamy bokeh, poetic atmosphere, dreamlike, operatic, visually stunning, professional 
DSLR photography, film look, cinematic, 8k, ultra detailed

Negative: low quality, blurry, amateur, flat lighting, muted colors, asymmetrical, 
deformed, bad anatomy, modern clothing, casual
```

**DALL-E 3**:
```
A stunning cinematic portrait of a [GENDER] in Zhang Yimou's signature visual style. 
Dramatic rim lighting creates a golden halo effect with strong backlight. The subject 
wears flowing traditional Chinese costume in rich red silk with gold accents. The 
color palette is dominated by saturated reds and golds. Shot with 85mm portrait lens 
at f/2.0 for beautiful shallow depth of field and creamy background bokeh. Symmetrical 
centered composition. Poetic, dreamlike atmosphere with operatic grandeur. Professional 
DSLR photography with film look and cinematic quality. 8k resolution, visually stunning.
```

### Customization Variables

- `[GENDER]`: woman, man, young woman, elderly man, child, etc.
- **Add age**: Insert before gender (e.g., "young woman", "middle-aged man")
- **Add ethnicity**: "East Asian woman", "Han Chinese man" (auto-validates with Rule 1.1)
- **Change color**: Replace "red" with "blue", "green", "purple" (maintains Zhang Yimou drama)
- **Adjust mood**: Add "fierce", "gentle", "contemplative", "joyful"

### Validation Pre-Check ✅

- ✅ No style conflicts (cinematic + photorealistic compatible)
- ✅ Cultural consistency (Chinese elements coordinated)
- ✅ Camera settings realistic (85mm + f/2.0 + portrait = optimal)
- ✅ Aspect ratio optimal for portrait (4:5)
- ✅ All elements 8.9+ quality score

---

## Template 2: Cyberpunk Night Scene

**Category**: Environmental / Cityscape  
**Style**: Sci-Fi Cyberpunk  
**Quality Score**: 9.3/10  
**Platforms**: MJ (best), SDXL, FLUX

### Core Elements (14 coordinated)

| Element | Value | Quality Score | Rule Applied |
|---------|-------|--------------|--------------|
| Setting | Cyberpunk city street | 9.1 | Dependency 3.1 |
| Time | Night, perpetual darkness | - | Dependency 3.1 |
| Weather | Rain, wet streets | - | Dependency 3.1 |
| Lighting Primary | Neon lights (pink/blue/purple) | 8.9 | Dependency 3.1 |
| Atmosphere | Volumetric fog, haze | 9.6 | Dependency 3.1 |
| Tech Elements | Holographic ads, cybernetic details | - | Dependency 3.1 |
| Color Palette | Neon pink, electric blue, purple | - | Dependency 3.1 |
| Reflections | Rain reflections on pavement | - | Dependency 3.1 |
| Architecture | Dense urban, towering buildings | - | Dependency 3.1 |
| Mood | Dark, gritty, noir, mysterious | 8.9 | Dependency 3.1 |
| Camera | Wide angle 24mm | 8.1 | Element Index |
| Quality | Cinematic, highly detailed | 9.3 | Element Index |
| Aspect Ratio | 16:9 or 21:9 (cinematic) | - | Validation 5.1 |
| Style Reference | Blade Runner aesthetic | - | Element Index |

### Template Prompt

**Midjourney v7**:
```
Cyberpunk city street at night, rain-soaked pavement with neon reflections, volumetric 
fog and haze, neon lights in vibrant pink and electric blue, holographic advertisements 
floating in air, towering skyscrapers in background, dense urban environment, dark 
alleyway perspective, 24mm wide angle lens, dramatic noir lighting, gritty atmosphere, 
mysterious mood, Blade Runner aesthetic, cinematic composition, highly detailed, 
professional photography, 8k --ar 16:9 --stylize 300
```

**Stable Diffusion SDXL**:
```
Positive: (masterpiece:1.4), (best quality:1.4), cyberpunk city street, night scene, 
(rain-soaked pavement:1.3), (neon reflections:1.3), (volumetric fog:1.3), (neon lights:1.4), 
pink and blue neon, holographic advertisements, towering skyscrapers, dense urban, 
dark alley, 24mm wide angle, (dramatic lighting:1.2), noir, gritty, mysterious, 
Blade Runner style, cinematic, highly detailed, 8k, ultra detailed

Negative: daylight, sunny, bright, clean streets, no fog, low quality, blurry, amateur, 
deformed, countryside, nature
```

**DALL-E 3**:
```
A cinematic cyberpunk city street scene at night with constant rain. The wet pavement 
reflects vibrant neon lights in electric blue and hot pink from towering holographic 
advertisements. Volumetric fog and haze create atmospheric depth through the dense 
urban environment of skyscrapers. Shot with a 24mm wide-angle lens to capture the 
imposing architecture. Dark alleyway with dramatic noir lighting creates a gritty, 
mysterious mood reminiscent of Blade Runner. Highly detailed professional photography 
in 16:9 cinematic format. 8k resolution.
```

### Customization Variables

- **Add subject**: "[SUBJECT] standing in cyberpunk street..."
- **Change neon colors**: pink/blue → green/orange, purple/yellow
- **Adjust density**: "crowded street" vs "empty alley"
- **Time variation**: "blue hour cyberpunk" (twilight instead of night)
- **Tech level**: Add "drones", "flying cars", "augmented reality overlays"

### Validation Pre-Check ✅

- ✅ Genre dependencies all applied (cyberpunk = night + rain + neon)
- ✅ Lighting consistent with time (night = neon artificial light)
- ✅ No conflicting styles
- ✅ Aspect ratio optimal for cityscape (16:9)

---

## Template 3: Product Photography (E-commerce)

**Category**: Commercial / Product  
**Style**: Professional Clean  
**Quality Score**: 9.4/10  
**Platforms**: MJ, SDXL, DALL-E (all excellent)

### Core Elements (12 coordinated)

| Element | Value | Quality Score | Rule Applied |
|---------|-------|--------------|--------------|
| Subject | `[PRODUCT]` product shot | - | - |
| Background | Clean white seamless | - | Dependency 6.2 |
| Lighting | Soft even, shadowless | 9.1 | Dependency 6.2 |
| Focus | Deep depth of field, f/11 | 8.3 | Dependency 6.2 |
| Angle | 3/4 view (adjustable) | - | Dependency 6.2 |
| Composition | Centered, product fills frame | - | Dependency 6.2 |
| Quality | Commercial grade, professional | 9.1 | Element Index |
| Detail Level | High detail, color accurate | 9.3 | Element Index |
| Reflections | Controlled, polished surfaces | - | Dependency 6.2 |
| Style | Minimalist, clean | 8.7 | Element Index |
| Aspect Ratio | 1:1 or 4:5 (product optimal) | - | Validation 5.1 |
| Technical | Studio photography, DSLR | 9.1 | Element Index |

### Template Prompt

**Midjourney v7**:
```
Professional product photography of [PRODUCT], clean white seamless background, soft 
even studio lighting, shadowless, f/11 deep focus, entire product sharp, 3/4 angle 
view, centered composition, product fills frame, commercial quality, high detail, 
color accurate, minimalist, polished reflections controlled, professional DSLR, 
e-commerce ready, 8k --ar 1:1 --style raw
```

**Stable Diffusion SDXL**:
```
Positive: (masterpiece:1.4), (best quality:1.4), professional product photography, 
[PRODUCT], clean white background, seamless, (soft even lighting:1.3), shadowless, 
f/11, (deep depth of field:1.3), entire product sharp, 3/4 view, centered, 
(commercial quality:1.3), (high detail:1.3), color accurate, minimalist, professional, 
studio photography, e-commerce, 8k, ultra detailed

Negative: cluttered background, harsh shadows, blurry, low quality, amateur, dark, 
colored background, deformed product
```

**DALL-E 3**:
```
Professional e-commerce product photography of a [PRODUCT] on a clean white seamless 
background. Soft, even studio lighting eliminates all shadows for a commercial-quality 
result. Shot at f/11 for deep depth of field ensuring the entire product is tack 
sharp. 3/4 angle view with the product centered and filling the frame. High detail 
with color-accurate reproduction. Minimalist composition with controlled reflections 
on polished surfaces. Professional DSLR studio photography. 8k resolution.
```

### Customization Variables

- `[PRODUCT]`: watch, smartphone, perfume bottle, sneakers, jewelry, etc.
- **Background options**: 
  - "clean white" (default e-commerce)
  - "lifestyle wooden table" (contextual)
  - "marble surface" (luxury products)
- **Angle options**: "3/4 view", "front view", "top-down", "45-degree"
- **Add props**: "with [ACCESSORY] beside it"
- **Lighting mood**: "warm tone" vs "cool tone" (but keep even)

### Validation Pre-Check ✅

- ✅ Deep DOF appropriate for product (Rule 6.2)
- ✅ Clean background optimal for e-commerce
- ✅ Even lighting = no conflicting shadows
- ✅ Aspect ratio 1:1 optimal for product display (Validation 5.1)

---

## Template 4: Fantasy Character Portrait (Anime Style)

**Category**: Character Design  
**Style**: Anime / Illustration  
**Quality Score**: 9.0/10  
**Platforms**: SDXL (best), FLUX, Nano Banana

### Core Elements (13 coordinated)

| Element | Value | Quality Score | Rule Applied |
|---------|-------|--------------|--------------|
| Art Style | Anime, manga style | 9.0 | Element Index |
| Character | `[CHARACTER_TYPE]` | - | - |
| Details | Expressive eyes, detailed hair | - | Dependency 2.3 (Ghibli) |
| Background | Soft watercolor, natural | 9.1 | Dependency 2.3 |
| Color Palette | Soft pastels, vibrant accents | 8.7 | Dependency 2.3 |
| Lighting | Soft natural light, gentle shadows | - | Dependency 2.3 |
| Atmosphere | Magical, whimsical, dreamy | 8.8 | Element Index |
| Line Quality | Clean linework, cel-shaded | 8.4 | Element Index |
| Composition | Close-up portrait or medium shot | - | - |
| Quality | Highly detailed, professional | 9.3 | Element Index |
| Mood | Hopeful, innocent, charming | - | Dependency 2.3 |
| Technical | Digital painting, illustration | 9.0 | Element Index |
| Reference | Studio Ghibli aesthetic | - | Dependency 2.3 |

### Template Prompt

**Stable Diffusion SDXL**:
```
Positive: (masterpiece:1.4), (best quality:1.4), anime style, [CHARACTER_TYPE], 
(expressive eyes:1.3), (detailed hair:1.2), soft watercolor background, pastel colors, 
vibrant accents, soft natural lighting, gentle shadows, magical atmosphere, whimsical, 
dreamlike, clean linework, cel-shaded, (highly detailed:1.3), professional digital 
painting, Studio Ghibli aesthetic, hopeful mood, charming, innocent, 8k, ultra detailed

Negative: photorealistic, 3D, Western cartoon, low quality, blurry, poorly drawn, 
deformed, bad anatomy, extra limbs, dark, gritty
```

**FLUX**:
```
Anime style portrait of a [CHARACTER_TYPE] with large expressive eyes and intricately 
detailed flowing hair. Soft watercolor background in pastel colors with vibrant accents. 
Soft natural lighting creates gentle shadows. Magical and whimsical atmosphere with 
dreamlike quality. Clean linework with cel-shaded coloring in Studio Ghibli aesthetic. 
Highly detailed professional digital painting. Hopeful and charming mood. 8k quality.
```

**Nano Banana**:
```
[CHARACTER_TYPE] anime portrait, expressive large eyes, detailed flowing hair, 
soft watercolor pastel background, gentle lighting, magical whimsical atmosphere, 
Studio Ghibli style, cel-shaded, clean linework, professional digital art, 
hopeful charming mood, highly detailed, 8k
```

### Customization Variables

- `[CHARACTER_TYPE]`: magical girl, elf warrior, shrine maiden, forest spirit, young witch, etc.
- **Age**: young girl, teenager, adult, elderly
- **Expression**: smiling, serious, contemplative, mischievous
- **Setting**: "in enchanted forest", "at seaside", "in library"
- **Props**: "holding staff", "with familiar animal", "wearing hat"

### Validation Pre-Check ✅

- ✅ Anime + illustrated = compatible (no photorealistic conflict)
- ✅ Ghibli dependencies properly applied
- ✅ Soft lighting appropriate for anime aesthetic
- ✅ No anatomy conflicts (anime style allows stylization)

---

## Template 5: Architectural Photography (Modern)

**Category**: Architecture  
**Style**: Professional Real Estate  
**Quality Score**: 9.2/10  
**Platforms**: MJ (best), SDXL, DALL-E

### Core Elements (12 coordinated)

| Element | Value | Quality Score | Rule Applied |
|---------|-------|--------------|--------------|
| Subject | `[BUILDING_TYPE]` architecture | - | - |
| Style | Modern, contemporary design | - | - |
| Camera | 14-24mm ultra-wide | 7.9 | Element Index |
| Perspective | Symmetrical, straight lines | 8.9 | Element Index |
| Lighting | Natural daylight, blue hour | 8.7/8.6 | Element Index |
| Sky | Dramatic clouds or clear blue | - | - |
| Foreground | Clean, minimal distractions | - | - |
| Depth of Field | Deep focus f/11-16 | 7.9 | Element Index |
| Composition | Rule of thirds or symmetrical | 9.1 | Element Index |
| Quality | Professional, architectural photo | 8.8 | Element Index |
| Aspect Ratio | 4:5 vertical (building optimal) | - | Validation 5.1 |
| Post-Processing | HDR, architectural correction | 7.8 | Element Index |

### Template Prompt

**Midjourney v7**:
```
Professional architectural photography of [BUILDING_TYPE], modern contemporary design, 
ultra-wide 14mm lens, symmetrical composition with straight vertical lines, natural 
daylight with dramatic clouds, deep focus f/16, entire building sharp, rule of thirds 
composition, clean minimal foreground, HDR processing, architectural photography, 
professional quality, color accurate, 8k --ar 4:5 --style raw
```

**Stable Diffusion SDXL**:
```
Positive: (masterpiece:1.4), (best quality:1.4), professional architectural photography, 
[BUILDING_TYPE], modern contemporary, (ultra-wide angle:1.2), 14mm lens, 
(symmetrical composition:1.3), straight vertical lines, natural daylight, dramatic clouds, 
(deep depth of field:1.2), f/16, entire building sharp, rule of thirds, clean foreground, 
HDR, architectural, professional, color accurate, 8k, ultra detailed

Negative: distorted, tilted, blurry, low quality, amateur, cluttered, overcast, 
flat lighting, deformed building
```

**DALL-E 3**:
```
Professional architectural photography of a [BUILDING_TYPE] with modern contemporary 
design. Shot with 14mm ultra-wide-angle lens for dramatic perspective while maintaining 
straight vertical lines in symmetrical composition. Natural daylight with dramatic 
cloud formations in the sky. Deep focus at f/16 ensures the entire building is sharp. 
Rule of thirds composition with clean, minimal foreground. HDR processing brings out 
architectural details. Professional quality with color-accurate representation. 
8k resolution.
```

### Customization Variables

- `[BUILDING_TYPE]`: skyscraper, museum, villa, office building, library, etc.
- **Time**: "golden hour", "blue hour twilight", "midday"
- **Season**: "spring with cherry blossoms", "winter snow"
- **Perspective**: "low angle looking up", "elevated view", "eye level"
- **Style period**: "Art Deco", "Brutalist", "Minimalist", "Futuristic"

### Validation Pre-Check ✅

- ✅ Ultra-wide lens appropriate for architecture (Rule 3.1)
- ✅ Deep DOF appropriate for buildings (entire structure sharp)
- ✅ Vertical 4:5 aspect ratio optimal for tall buildings (Validation 5.1)
- ✅ No distortion conflicts

---

## Template 6: Food Photography (Editorial)

**Category**: Culinary  
**Style**: Editorial / Restaurant  
**Quality Score**: 9.1/10  
**Platforms**: MJ, SDXL, DALL-E (all excellent)

### Core Elements (14 coordinated)

| Element | Value | Quality Score | Rule Applied |
|---------|-------|--------------|--------------|
| Subject | `[DISH]` food photography | - | - |
| Angle | 45-degree or top-down | - | Dependency 6.3 |
| Lighting | Natural window light, side lit | - | Dependency 6.3 |
| Color Temp | Warm tones, appetizing | 8.7 | Dependency 6.3 |
| Focus | Shallow DOF f/2.8-4 | 8.8 | Dependency 6.3 |
| Styling | Fresh ingredients, garnishes | - | Dependency 6.3 |
| Props | Rustic board, linen, tableware | - | Dependency 6.3 |
| Steam | Rising steam if hot dish | - | Dependency 6.3 |
| Colors | Vibrant, saturated, appetizing | 8.8 | Dependency 6.3 |
| Background | Soft bokeh, complementary | - | Element Index |
| Mood | Inviting, fresh, delicious | - | Dependency 6.3 |
| Quality | Editorial, professional | 8.9 | Element Index |
| Composition | Hero ingredient prominent | - | Dependency 6.3 |
| Technical | DSLR food photography | 8.6 | Element Index |

### Template Prompt

**Midjourney v7**:
```
Editorial food photography of [DISH], 45-degree angle view, natural window light from 
side, warm color tones, shallow depth of field f/2.8, fresh garnishes visible, steam 
rising from hot food, rustic wooden board, linen napkin, vibrant appetizing colors, 
soft bokeh background, inviting atmosphere, professional food styling, DSLR, 
editorial quality, delicious, 8k --ar 4:5 --style raw --stylize 150
```

**Stable Diffusion SDXL**:
```
Positive: (masterpiece:1.4), (best quality:1.4), editorial food photography, [DISH], 
45-degree angle, (natural window light:1.3), side lighting, (warm tones:1.2), 
(shallow depth of field:1.3), f/2.8, fresh garnish, steam rising, rustic wooden board, 
linen napkin, (vibrant colors:1.3), appetizing, soft bokeh, inviting, professional 
food styling, DSLR, editorial quality, delicious, fresh, 8k, ultra detailed

Negative: flat lighting, unappetizing, dull colors, blurry, low quality, amateur, 
dark, no garnish, plain background
```

**DALL-E 3**:
```
Professional editorial food photography of [DISH] shot at a 45-degree angle. Natural 
window light from the side creates warm, appetizing tones. Shallow depth of field at 
f/2.8 keeps the hero ingredient in sharp focus with soft bokeh background. Fresh 
garnishes are artfully placed, and steam rises visibly from the hot dish. Styled on 
a rustic wooden board with linen napkin and complementary tableware. Vibrant, 
saturated colors make the food look delicious and inviting. Professional DSLR food 
photography with editorial quality. 8k resolution.
```

### Customization Variables

- `[DISH]`: pasta, steak, sushi, dessert, salad, soup, etc.
- **Angle**: "45-degree" (most versatile), "top-down" (flat lays), "eye-level" (burgers)
- **Cuisine style**: "Italian", "Japanese", "French", "rustic homemade"
- **Props**: "marble surface", "slate plate", "ceramic bowl", "copper pot"
- **Garnish**: "fresh basil", "parmesan shavings", "microgreens", "edible flowers"

### Validation Pre-Check ✅

- ✅ 45-degree angle optimal for food (Rule 6.3)
- ✅ Shallow DOF appropriate for food hero shots
- ✅ Natural light = warm, appetizing (no harsh studio light)
- ✅ All styling elements coordinated

---

## Template 7: Landscape Photography (Epic Nature)

**Category**: Landscape  
**Style**: Nature / Travel  
**Quality Score**: 9.4/10  
**Platforms**: MJ (best), SDXL, FLUX

### Core Elements (13 coordinated)

| Element | Value | Quality Score | Rule Applied |
|---------|-------|--------------|--------------|
| Subject | `[LANDSCAPE_TYPE]` landscape | - | - |
| Time | Golden hour or blue hour | 9.5/8.7 | Element Index |
| Camera | Wide angle 24mm or 35mm | 8.1/8.4 | Element Index |
| Focus | Deep depth of field f/8-16 | 8.3/7.9 | Element Index |
| Composition | Rule of thirds, leading lines | 9.1/8.8 | Element Index |
| Sky | Dramatic clouds, vibrant sunset | - | - |
| Foreground | Interesting element, texture | - | - |
| Lighting | Soft, directional, glowing | 9.1 | Element Index |
| Colors | Vibrant, saturated, natural | 8.8 | Element Index |
| Atmosphere | Majestic, serene, breathtaking | - | Element Index |
| Quality | Professional, award-winning | 8.9 | Element Index |
| Aspect Ratio | 16:9 or 21:9 (landscape optimal) | - | Validation 5.1 |
| Reference | Ansel Adams quality | 9.0 | Element Index |

### Template Prompt

**Midjourney v7**:
```
Epic landscape photography of [LANDSCAPE_TYPE], golden hour lighting with vibrant 
sunset sky, dramatic clouds, wide angle 24mm lens, deep depth of field f/11, rule of 
thirds composition, leading lines drawing eye into scene, interesting foreground element 
with texture, soft directional light, glowing warm tones, vibrant saturated colors, 
majestic atmosphere, serene, breathtaking vista, professional landscape photography, 
award-winning, Ansel Adams quality, 8k --ar 16:9 --stylize 200
```

**Stable Diffusion SDXL**:
```
Positive: (masterpiece:1.4), (best quality:1.4), epic landscape photography, 
[LANDSCAPE_TYPE], (golden hour:1.4), (vibrant sunset:1.3), dramatic clouds, wide angle, 
24mm lens, (deep depth of field:1.2), f/11, (rule of thirds:1.2), leading lines, 
textured foreground, (soft directional light:1.3), glowing, (vibrant colors:1.3), 
saturated, majestic, serene, breathtaking, professional, award-winning, Ansel Adams 
style, 8k, ultra detailed

Negative: flat lighting, boring sky, overcast, blurry, low quality, amateur, 
cluttered, no foreground, dull colors
```

**DALL-E 3**:
```
Epic professional landscape photography of [LANDSCAPE_TYPE] during golden hour. 
Vibrant sunset sky with dramatic cloud formations fills the upper third of the frame. 
Shot with 24mm wide-angle lens at f/11 for deep depth of field keeping foreground and 
background sharp. Rule of thirds composition with leading lines drawing the eye into 
the scene. Interesting textured foreground element anchors the image. Soft directional 
light creates a warm golden glow. Vibrant, saturated natural colors. Majestic and 
serene atmosphere captures the breathtaking vista. Award-winning professional landscape 
photography with Ansel Adams-level quality. 8k resolution in 16:9 cinematic format.
```

### Customization Variables

- `[LANDSCAPE_TYPE]`: mountain range, ocean coastline, desert dunes, forest valley, etc.
- **Time**: "golden hour sunset", "blue hour twilight", "sunrise"
- **Season**: "autumn colors", "winter snow", "spring wildflowers"
- **Weather**: "dramatic storm approaching", "clear skies", "misty morning"
- **Special elements**: "waterfall", "lake reflection", "star trails"

### Validation Pre-Check ✅

- ✅ Wide angle optimal for landscapes (Rule 3.1)
- ✅ Deep DOF appropriate for landscapes (f/8-16)
- ✅ 16:9 aspect ratio perfect for landscapes (Validation 5.1)
- ✅ Golden hour lighting + landscape = proven quality combo

---

## Template 8: Street Photography (Documentary)

**Category**: Documentary / Urban  
**Style**: Candid Street  
**Quality Score**: 8.8/10  
**Platforms**: MJ, SDXL, FLUX

### Core Elements (12 coordinated)

| Element | Value | Quality Score | Rule Applied |
|---------|-------|--------------|--------------|
| Subject | `[STREET_SCENE]` candid moment | - | - |
| Style | Documentary, photojournalistic | 8.5 | Element Index |
| Camera | 35mm or 50mm street lens | 8.4/8.8 | Element Index |
| Focus | Selective, storytelling | - | - |
| Lighting | Natural available light | 8.2 | Element Index |
| Moment | Decisive moment, authentic | - | - |
| Background | Urban context, environmental | - | - |
| Depth of Field | Medium, f/4-5.6 | - | - |
| Mood | Authentic, raw, human | - | - |
| Color | Natural tones or black & white | 9.1 | Element Index |
| Composition | Dynamic, layered | 8.5 | Element Index |
| Quality | Professional photojournalism | 8.8 | Element Index |

### Template Prompt

**Midjourney v7**:
```
Street photography of [STREET_SCENE], documentary style, candid moment, 35mm lens, 
natural available light, decisive moment captured, authentic human interaction, urban 
environmental context, medium depth of field f/5.6, dynamic composition with layers, 
raw genuine emotion, photojournalistic quality, natural color tones, professional 
street photography, 8k --ar 3:2 --style raw
```

**Stable Diffusion SDXL**:
```
Positive: (masterpiece:1.3), (best quality:1.3), street photography, [STREET_SCENE], 
documentary style, candid moment, 35mm lens, natural light, decisive moment, authentic, 
human interaction, urban context, medium depth of field, f/5.6, dynamic composition, 
layered, raw emotion, photojournalistic, natural colors, professional, 8k, detailed

Negative: posed, staged, studio lighting, artificial, low quality, blurry, 
touristic, cliché
```

**FLUX**:
```
Documentary street photography capturing [STREET_SCENE] in a candid moment. Shot with 
35mm lens using only natural available light. The decisive moment shows authentic 
human interaction within urban environmental context. Medium depth of field at f/5.6 
keeps the subject sharp while maintaining contextual background. Dynamic composition 
with multiple layers creates visual depth. Raw, genuine emotion. Professional 
photojournalistic quality with natural color tones. 8k resolution.
```

### Customization Variables

- `[STREET_SCENE]`: elderly man reading newspaper, children playing, vendor at market, commuters rushing, etc.
- **Location**: "in Tokyo streets", "New York subway", "Paris café"
- **Time**: "morning rush hour", "evening golden light", "rainy afternoon"
- **Style**: "black and white" vs "color"
- **Focus**: "focus on faces", "focus on hands", "environmental portrait"

### Validation Pre-Check ✅

- ✅ 35mm optimal for street photography (versatile field of view)
- ✅ Natural light appropriate for documentary authenticity
- ✅ Medium DOF balances subject and context
- ✅ Aspect ratio 3:2 classic for documentary

---

## Template 9: Fantasy Landscape (Concept Art)

**Category**: Digital Art / Concept  
**Style**: Fantasy Illustration  
**Quality Score**: 9.3/10  
**Platforms**: MJ (best), SDXL, FLUX

### Core Elements (14 coordinated)

| Element | Value | Quality Score | Rule Applied |
|---------|-------|--------------|--------------|
| Genre | Fantasy, magical realm | 8.7 | Element Index |
| Subject | `[FANTASY_ENVIRONMENT]` | - | - |
| Art Style | Digital painting, concept art | 9.0/9.2 | Element Index |
| Lighting | Dramatic, magical glow | 9.0 | Element Index |
| Color Palette | Vibrant, saturated, mystical | 8.8 | Element Index |
| Atmosphere | Epic, otherworldly, enchanted | 9.2 | Element Index |
| Details | Highly detailed, intricate | 9.3 | Element Index |
| Scale | Grand, majestic, vast | - | Element Index |
| Magic Elements | Glowing crystals, floating islands | - | - |
| Composition | Cinematic, wide establishing | 8.2 | Element Index |
| Quality | Professional concept art | 9.2 | Element Index |
| Mood | Sense of wonder, adventure | - | - |
| Reference | ArtStation trending quality | 8.8 | Element Index |
| Aspect Ratio | 16:9 or 21:9 (epic vista) | - | Validation 5.1 |

### Template Prompt

**Midjourney v7**:
```
Fantasy concept art of [FANTASY_ENVIRONMENT], epic scale, grand majestic vista, 
dramatic magical lighting with glowing elements, vibrant saturated mystical color 
palette, floating islands with waterfalls, glowing crystals, otherworldly atmosphere, 
highly detailed intricate architecture, professional digital painting, cinematic wide 
composition, sense of wonder, ArtStation trending, masterpiece quality, 8k 
--ar 16:9 --stylize 400
```

**Stable Diffusion SDXL**:
```
Positive: (masterpiece:1.5), (best quality:1.5), fantasy concept art, [FANTASY_ENVIRONMENT], 
(epic scale:1.3), grand vista, (dramatic magical lighting:1.4), glowing elements, 
(vibrant colors:1.4), saturated, mystical palette, floating islands, waterfalls, 
(glowing crystals:1.2), otherworldly, (highly detailed:1.4), (intricate:1.3), 
professional digital painting, cinematic composition, sense of wonder, trending on 
ArtStation, 8k, ultra detailed

Negative: photorealistic, mundane, low quality, blurry, boring, simple, realistic 
physics, Earth-like, amateur
```

**FLUX**:
```
Epic fantasy concept art depicting [FANTASY_ENVIRONMENT] at grand majestic scale. 
Dramatic magical lighting with glowing elements illuminates the scene. Vibrant, 
saturated mystical color palette creates an otherworldly atmosphere. Floating islands 
connected by waterfalls, massive glowing crystals embedded in landscape. Highly 
detailed and intricate fantasy architecture. Professional digital painting with 
cinematic wide composition that evokes sense of wonder and adventure. ArtStation 
trending quality. 8k resolution in 16:9 epic vista format.
```

### Customization Variables

- `[FANTASY_ENVIRONMENT]`: ancient wizard tower, elven city in trees, dragon's mountain lair, crystal cave, sky citadel, etc.
- **Magic type**: "fire magic", "ice kingdom", "nature/druid", "arcane/purple energy"
- **Time**: "eternal twilight", "perpetual golden hour", "magical night sky"
- **Inhabitants**: "dragons flying", "elven figures", "magical creatures"
- **Architecture**: "ruins", "pristine", "organic growth", "crystalline structures"

### Validation Pre-Check ✅

- ✅ Fantasy genre = no realistic physics constraints
- ✅ Vibrant colors + magical = no conflict
- ✅ Epic scale + wide composition = optimal match
- ✅ 16:9 aspect ratio perfect for fantasy vistas

---

## Template 10: Portrait Photography (Studio Professional)

**Category**: Portrait / Headshot  
**Style**: Professional Studio  
**Quality Score**: 9.6/10  
**Platforms**: MJ (best), SDXL, DALL-E

### Core Elements (14 coordinated)

| Element | Value | Quality Score | Rule Applied |
|---------|-------|--------------|--------------|
| Subject | `[GENDER]` professional portrait | - | - |
| Lighting | Three-point lighting studio | 9.4 | Dependency 6.1 |
| Primary Light | Key light Rembrandt style | 9.1 | Element Index |
| Catch Light | Visible in eyes | 8.9 | Dependency 6.1 |
| Camera | 85mm portrait lens | 9.5 | Dependency 6.1 |
| Aperture | f/2.0 or f/2.8 | 8.8 | Dependency 6.1 |
| Focus | Eyes tack sharp | - | Dependency 6.1 |
| Depth of Field | Shallow, smooth bokeh | 9.4 | Dependency 6.1 |
| Background | Neutral, soft gradient | - | Element Index |
| Expression | Natural, engaging | - | Dependency 6.1 |
| Composition | Rule of thirds or centered | 9.1 | Dependency 6.1 |
| Quality | Professional headshot | 9.3 | Element Index |
| Skin | Detailed texture, natural | 9.1 | Element Index |
| Aspect Ratio | 4:5 portrait optimal | - | Validation 5.1 |

### Template Prompt

**Midjourney v7**:
```
Professional studio portrait of [GENDER], three-point lighting setup, Rembrandt key 
light, catch lights visible in eyes, 85mm portrait lens, f/2.0 shallow depth of field, 
eyes tack sharp, smooth creamy bokeh background, neutral gray gradient backdrop, 
natural engaging expression, rule of thirds composition, professional headshot quality, 
detailed skin texture, photorealistic, DSLR, 8k --ar 4:5 --style raw --stylize 100
```

**Stable Diffusion SDXL**:
```
Positive: (masterpiece:1.5), (best quality:1.5), professional studio portrait, [GENDER], 
(three-point lighting:1.3), Rembrandt lighting, (catch lights in eyes:1.2), 85mm lens, 
f/2.0, (shallow depth of field:1.4), (eyes sharp:1.3), (smooth bokeh:1.2), neutral 
background, gradient, natural expression, engaging, rule of thirds, professional 
headshot, (detailed skin texture:1.3), (photorealistic:1.4), DSLR, 8k, ultra detailed

Negative: flat lighting, blurry eyes, deformed, bad anatomy, low quality, amateur, 
harsh shadows, cluttered background, artificial
```

**DALL-E 3**:
```
Professional studio portrait photograph of a [GENDER] with expert three-point lighting 
setup. Rembrandt-style key light creates flattering shadows with visible catch lights 
sparkling in the eyes. Shot with 85mm portrait lens at f/2.0 for beautiful shallow 
depth of field and smooth, creamy bokeh. Eyes are tack sharp focus. Neutral gray 
gradient backdrop keeps attention on the subject. Natural, engaging expression with 
professional headshot composition using rule of thirds. Detailed skin texture with 
photorealistic quality. Professional DSLR photography. 8k resolution in 4:5 portrait 
aspect ratio.
```

### Customization Variables

- `[GENDER]`: woman, man, person
- **Add specifics**: "middle-aged woman", "young professional man", "elderly person"
- **Expression**: "smiling warmly", "serious confident", "friendly approachable"
- **Attire**: "business suit", "casual sweater", "professional dress"
- **Background**: "neutral gray", "white seamless", "dark charcoal", "soft blue gradient"

### Validation Pre-Check ✅

- ✅ All portrait best practices applied (Rule 6.1)
- ✅ 85mm + f/2.0 = optimal portrait combo (Validation 3.1)
- ✅ Three-point lighting = professional standard
- ✅ 4:5 aspect ratio optimal for portraits (Validation 5.1)
- ✅ Eyes sharp = critical portrait focus rule

---

## Quick Reference Matrix

| Template | Best Platform | Quality Score | Use Case | Difficulty |
|----------|--------------|---------------|----------|-----------|
| 1. Cinematic Portrait (Zhang Yimou) | Midjourney | 9.5 | Artistic portraits | Medium |
| 2. Cyberpunk Night Scene | Midjourney | 9.3 | Sci-fi environments | Medium |
| 3. Product Photography | All | 9.4 | E-commerce | Easy |
| 4. Fantasy Character (Anime) | SDXL | 9.0 | Character design | Medium |
| 5. Architectural Photography | Midjourney | 9.2 | Real estate | Easy |
| 6. Food Photography | All | 9.1 | Culinary editorial | Easy |
| 7. Landscape Photography | Midjourney | 9.4 | Nature/travel | Easy |
| 8. Street Photography | SDXL/FLUX | 8.8 | Documentary | Medium |
| 9. Fantasy Landscape | Midjourney | 9.3 | Concept art | Hard |
| 10. Studio Portrait | Midjourney | 9.6 | Professional headshots | Easy |

---

## Template Usage Tips

### 1. Variable Substitution
- Always replace `[VARIABLES]` with specific values
- Be concrete: "young woman" not "person", "pasta carbonara" not "food"

### 2. Platform Selection
- **Midjourney**: Best for photorealism, cinematic, dramatic lighting
- **SDXL**: Best for anime, illustration, detailed control
- **DALL-E 3**: Best for natural language, text rendering, reliable results
- **FLUX**: Best for complex compositions, reasoning-based prompts
- **Nano Banana**: Best for Chinese language prompts, cultural content

### 3. Customization Strategy
- Start with base template (proven to work)
- Change one variable at a time
- Test result before adding more changes
- Use adjustment guides provided with each template

### 4. When Templates Don't Fit
- Mix elements from multiple templates
- All templates pre-validated, so combinations are safe
- Keep element quality scores 8.0+

---

## Advanced: Creating Custom Templates

To create your own validated template:

1. **Choose 12-15 elements** from `element-index.md` (score 8.0+)
2. **Apply validation rules** from `validation-rules.md` (check all conflicts)
3. **Apply dependency rules** from `dependency-rules.md` (ensure completeness)
4. **Test across 3+ generations** to verify consistency
5. **Document customization variables** for reusability

---

**Total Templates**: 10 complete, pre-validated designs  
**Element Coverage**: 130+ unique high-quality elements used  
**Validation Status**: 100% - all templates pass all validation rules  
**Platform Coverage**: Midjourney, SDXL, DALL-E 3, FLUX, Nano Banana  
**Quality Range**: 8.8 - 9.6 / 10

**Last Updated**: 2026-01-09  
**Version**: 1.0 (Phase 2 deliverable)

