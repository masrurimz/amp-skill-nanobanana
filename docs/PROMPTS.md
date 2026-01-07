# Image Generation Prompt Guide

Tips and examples for getting the best results from Nanobanana image generation.

## Prompt Engineering Basics

### Be Specific

❌ "A cat"
✅ "A fluffy orange tabby cat sitting on a windowsill, backlit by afternoon sun"

### Include Key Elements

1. **Subject**: What is the main focus?
2. **Style**: Photorealistic, watercolor, 3D render, etc.
3. **Lighting**: Golden hour, dramatic, soft, neon
4. **Composition**: Close-up, wide angle, aerial view
5. **Mood**: Peaceful, dramatic, mysterious

## Model Comparison

### gemini-2.0-flash-exp

- **Speed**: ~5-10 seconds
- **Best for**: Quick iterations, drafts, testing prompts
- **Quality**: Good for most use cases

### gemini-2.0-pro-exp

- **Speed**: ~15-30 seconds
- **Best for**: Final renders, detailed scenes, professional output
- **Quality**: Higher detail, better coherence

## Example Prompts by Category

### Landscapes

```
Photorealistic image of a misty mountain valley at sunrise, 
with a river winding through pine forests, shot with a telephoto lens
```

### Portraits

```
Studio portrait of a person with dramatic Rembrandt lighting,
dark background, shallow depth of field, high contrast
```

### Architecture

```
Modern minimalist house with floor-to-ceiling windows,
perched on a cliff overlooking the ocean, golden hour lighting
```

### Abstract Art

```
Abstract expressionist painting with bold brushstrokes,
deep blues and vibrant oranges, textured canvas visible
```

### Product Photography

```
Premium wireless headphones on a marble surface,
soft studio lighting, subtle reflection, minimalist composition
```

### Fantasy/Concept Art

```
Massive ancient tree city with bioluminescent fungi,
tiny floating lanterns, misty atmosphere, fantasy art style
```

## Iterative Refinement Workflow

Start broad, refine with continue_editing:

```
1. Generate: "Futuristic city skyline"
2. Continue: "Add flying vehicles between buildings"  
3. Continue: "Make it nighttime with neon lights"
4. Continue: "Add rain and reflections on wet streets"
```

## Editing Existing Images

When editing uploaded images:

```
Edit: Remove the text watermark
Edit: Change the background to a beach sunset
Edit: Make the colors more vibrant and saturated
Edit: Add a soft vignette effect
```

## Style Keywords

### Artistic Styles

- Photorealistic, hyperrealistic
- Oil painting, watercolor, acrylic
- Pencil sketch, charcoal drawing
- Digital art, 3D render, CGI
- Anime, manga, comic book style
- Impressionist, expressionist, surrealist

### Photography Styles

- Portrait, landscape, macro
- Long exposure, high speed
- HDR, low key, high key
- Bokeh, shallow depth of field
- Film grain, vintage

### Lighting

- Golden hour, blue hour
- Dramatic, moody, atmospheric
- Soft, diffused, ambient
- Neon, cyberpunk, futuristic
- Rim light, backlit, silhouette

## Output Locations

Generated images are saved to a local directory. The tool returns the full file path which you can:

- View in your file manager
- Open in an image editor
- Reference for further editing

## Tips for Best Results

1. **Iterate quickly** with flash model, polish with pro
2. **Build complexity gradually** using continue_editing
3. **Be specific** about style, lighting, and mood
4. **Use reference terms** like "shot on 35mm film" or "studio lighting"
5. **Avoid conflicting instructions** like "bright sunny night scene"
