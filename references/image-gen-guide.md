# Image Generation Prompt Guide (Midjourney / Stable Diffusion / DALL-E)

## 1. Midjourney Formula
`[Subject] + [Art Style] + [Lighting/Atmosphere] + [Camera/Technical] + [Parameters]`

### Common Parameters
- `--ar 16:9` (Aspect Ratio: Landscape)
- `--ar 9:16` (Aspect Ratio: Portrait)
- `--v 6.0` (Version 6)
- `--stylize 250` (0-1000, higher = more artistic, less adherence to prompt)
- `--weird 0` (0-3000, introduces quirkiness)
- `--no [element]` (Negative prompting, e.g., `--no text blur`)

### Key Descriptors
- **Lighting**: Cinematic lighting, volumetric fog, rim light, golden hour, softbox, chiaroscuro.
- **Camera**: 35mm, 85mm, macro, wide angle, depth of field, bokeh.
- **Quality**: 8k, photorealistic, hyper-detailed, unreal engine 5 render, octane render.

## 2. DALL-E 3 / Nano Banana (Google Gemini Image) Formula
These autoregressive models differ from diffusion models. They possess high semantic understanding and prefer natural language over keywords.

*   **Principles**:
    *   **Descriptive & Logical**: Write full sentences. Explain relationships (e.g., "A holding B").
    *   **No "Word Salad"**: Avoid `masterpiece, best quality, 4k`. Instead, use "Captured in stunning 4k resolution with a focus on..."
    *   **Nuance**: You can describe emotions, atmosphere, and subtle details.
    *   **Text Rendering**: They are excellent at rendering text. Format as: `text "Hello World" written on...`.

*   **Example**:
    "A photorealistic close-up of a futuristic robot. The robot has a sleek white casing with glowing blue eyes. It is holding a sign that says 'Hello Human'. The background is a blurred cityscape at night with neon lights reflecting off the robot's surface."

## 3. Stable Diffusion Formula
`[Subject], [Style], [Details], [Artist References], [Technical specs]`
*   Often uses weighting: `(best quality:1.2)`, `(masterpiece:1.2)`.
*   Heavy reliance on specific artist names to trigger styles.

## 4. Prompt Engineering for Images

### Subject
Who or what is in the image? Be specific about quantity, age, emotion, clothing.

### Environment
Where is it? "Indoor" is weak. "In a futuristic glass office overlooking Tokyo at night" is strong.

### Lighting & Mood
"Cinematic lighting" is the ketchup of image prompting - it fixes everything.
Also try: "Moody", "Ethereal", "Neon-lit", "Natural light".

### Composition
"Wide shot", "Close up", "Low angle", "Symmetrical".
