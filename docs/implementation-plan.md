# AI Video Generator POC - Implementation Plan

## Overview

A **dynamic canvas builder** where users add data blocks to generate AI advertisement videos.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Nuxt 3 |
| **Backend** | Node.js + Express |
| **AI Script** | Gemini API |
| **TTS** | Edge-TTS (free) |
| **Lip Sync** | Replicate SadTalker |
| **Video** | FFmpeg |

---

## Block Types

| Type | Icon | Purpose |
|------|------|---------|
| `prompt` | 📝 | Text descriptions, scripts, storylines |
| `image` | 🖼️ | Product photos, human presenter, logos |
| `audio` | 🎵 | Pre-recorded voiceover, background music |
| `video` | 🎬 | B-roll footage, existing clips to include |
| `pdf` | 📄 | Product specs, brand guidelines |
| `url` | 🔗 | Website to scrape for context |

---

## Setup Instructions

### 1. FFmpeg Installation (macOS)

```bash
# Install Homebrew if not installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install FFmpeg
brew install ffmpeg

# Verify installation
ffmpeg -version
```

### 2. Gemini API Key

1. Go to [Google AI Studio](https://aistudio.google.com/apikey)
2. Click "Create API Key"
3. Copy and save the key

### 3. Replicate API Key

1. Go to [Replicate Dashboard](https://replicate.com/account/api-tokens)
2. Copy your API token (should already be there after registration)
3. Test with:
```bash
curl -H "Authorization: Bearer YOUR_TOKEN" https://api.replicate.com/v1/models
# Should return list of models, not an error
```

---

## Project Structure

```
ai-video-generator-poc/
├── frontend/                    # Nuxt 3 app
│   ├── components/
│   │   ├── Canvas.vue           # Main canvas
│   │   ├── BlockCard.vue        # Individual block display
│   │   └── AddBlockModal.vue    # Modal for adding blocks
│   ├── pages/
│   │   └── index.vue
│   └── nuxt.config.ts
├── backend/                     # Node.js API
│   ├── src/
│   │   ├── services/
│   │   │   ├── gemini.js        # Script generation
│   │   │   ├── tts.js           # Edge-TTS
│   │   │   ├── lipsync.js       # Replicate
│   │   │   └── video.js         # FFmpeg
│   │   ├── routes/
│   │   └── index.js
│   └── package.json
├── docs/
│   ├── architecture.md          # For clients
│   └── n8n-comparison.md        # Scaling options
└── README.md
```

---

## API Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Nuxt Frontend
    participant B as Backend API
    participant G as Gemini
    participant T as Edge-TTS
    participant R as Replicate
    participant FF as FFmpeg

    U->>F: Add blocks + Submit
    F->>B: POST /api/generate
    B->>G: Build context, generate script
    G-->>B: Script text
    B->>T: Convert script to audio
    T-->>B: audio.mp3
    alt Has human image
        B->>R: Lip sync (image + audio)
        R-->>B: talking_head.mp4
    else No human image
        B->>FF: Slideshow (images + audio)
        FF-->>B: slideshow.mp4
    end
    B-->>F: Video URL
    F-->>U: Download video
```

---

## Scaling Options

### Option 1: n8n Workflow (Low-code)

Pros:
- Visual workflow builder
- Easy to modify without coding
- Built-in integrations

Cons:
- Less flexible for complex logic
- Harder to version control
- May hit limits at scale

### Option 2: Custom Code (This POC)

Pros:
- Full control
- Optimized performance
- Easy to scale with queues/workers
- Git version control

Cons:
- Requires developers
- More initial setup

### Recommendation

Start with custom code (this POC), then add:
1. **Queue system** (Redis + Bull) for async jobs
2. **Cloud storage** (S3) for files
3. **CDN** for video delivery
4. **Kubernetes** for auto-scaling

---

## Timeline

| Task | Time |
|------|------|
| Nuxt 3 frontend (canvas UI) | 2.5 hours |
| Backend setup + services | 3 hours |
| Gemini + TTS integration | 1.5 hours |
| Replicate lip sync | 1.5 hours |
| FFmpeg video composition | 1.5 hours |
| Documentation | 1 hour |
| **Total** | **~11 hours** |
