# AI Video Generator - Architecture & Concepts Guide

> A comprehensive guide explaining HOW AI video generation works, the tools available, and how to build/host such a system.

---

## Table of Contents

1. [How AI Video Generation Works](#how-ai-video-generation-works)
2. [What is n8n](#what-is-n8n)
3. [Choosing AI Models & Services](#choosing-ai-models--services)
4. [Where to Host](#where-to-host)
5. [Build vs Buy Decision](#build-vs-buy-decision)

---

## How AI Video Generation Works

### The Pipeline

AI video generation is not one single AI model - it's a **pipeline** of specialized services:

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│    INPUT     │ ──▶ │    SCRIPT    │ ──▶ │    AUDIO     │ ──▶ │    VIDEO     │
│  (text/img)  │     │  GENERATION  │     │  GENERATION  │     │  GENERATION  │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                           │                     │                     │
                        Gemini               Edge-TTS             SadTalker
                        OpenAI               ElevenLabs            Wav2Lip
                        Claude               Coqui TTS             D-ID
```

### Step 1: Script Generation (LLM)

**What:** Large Language Models (LLMs) like ChatGPT/Gemini generate text based on prompts.

**How it works:**
1. You send product info + instructions
2. AI generates a video script (voiceover text, scene descriptions)
3. You get structured text back

**Models available:**

| Model | Provider | Cost | Quality |
|-------|----------|------|---------|
| GPT-4 | OpenAI | $0.03/1K tokens | ⭐⭐⭐⭐⭐ |
| GPT-3.5 | OpenAI | $0.002/1K tokens | ⭐⭐⭐⭐ |
| Gemini Pro | Google | Free (60 req/min) | ⭐⭐⭐⭐ |
| Claude | Anthropic | $0.015/1K tokens | ⭐⭐⭐⭐⭐ |
| LLaMA | Meta (self-host) | Free (need GPU) | ⭐⭐⭐⭐ |

---

### Step 2: Text-to-Speech (TTS)

**What:** Converts written script to natural-sounding audio.

**How it works:**
1. Send text to TTS service
2. AI synthesizes human-like voice
3. Get back audio file (MP3/WAV)

**Services available:**

| Service | Cost | Voices | Quality |
|---------|------|--------|---------|
| **Edge-TTS** | FREE | 300+ | ⭐⭐⭐⭐ |
| ElevenLabs | $5-330/mo | Clone any voice | ⭐⭐⭐⭐⭐ |
| OpenAI TTS | $0.015/1K chars | 6 voices | ⭐⭐⭐⭐⭐ |
| Google TTS | $4/1M chars | 200+ | ⭐⭐⭐⭐ |
| Coqui TTS | FREE (self-host) | Customizable | ⭐⭐⭐⭐ |

**Recommendation for POC:** Edge-TTS (completely free, excellent quality)

---

### Step 3: Video Generation

This is the complex part. Several approaches:

#### Option A: Lip Sync (Talking Head)

**What:** Make a photo of a person "speak" the audio.

**How it works:**
1. Upload photo of person + audio file
2. AI analyzes audio for lip movements
3. AI generates video frames with moving mouth
4. Output: Video of person speaking

**Models/Services:**

| Service | How to Use | Cost |
|---------|------------|------|
| **SadTalker** | Replicate API | ~$0.05/video |
| **Wav2Lip** | Replicate API | ~$0.03/video |
| **D-ID** | Their API | $5.90/min video |
| **HeyGen** | Their platform | $24/mo+ |

#### Option B: Slideshow with Voiceover

**What:** Combine product images with voiceover audio.

**How it works:**
1. Input: Multiple product images + audio
2. FFmpeg combines them with transitions
3. Output: Professional slideshow video

**Tools:** FFmpeg (free, runs locally)

#### Option C: AI Video Generation (Advanced)

**What:** Generate video from text prompts.

**Models:**
- Runway Gen-2 (paid, high quality)
- Pika Labs (paid)
- Stable Video Diffusion (self-host, experimental)

**Note:** These are expensive and still experimental for production.

---

## What is n8n

### The Concept

**n8n** is a workflow automation tool - think of it as "IFTTT for developers" or "Zapier you can self-host."

```
┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
│ Trigger │ ──▶ │  Step 1 │ ──▶ │  Step 2 │ ──▶ │  Output │
│ (Start) │     │  (API)  │     │  (API)  │     │  (Save) │
└─────────┘     └─────────┘     └─────────┘     └─────────┘
```

### Visual Workflow Builder

Instead of writing code, you drag-and-drop nodes:

```
┌─────────────────────────────────────────────────────────────────┐
│  n8n Workflow: AI Video Generator                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   [Webhook] ──▶ [OpenAI] ──▶ [HTTP: TTS] ──▶ [HTTP: Replicate]  │
│   Receive       Generate      Convert to      Generate          │
│   Request       Script        Audio           Video             │
│                                                                 │
│                                    └──▶ [Webhook Response]      │
│                                         Return video URL        │
└─────────────────────────────────────────────────────────────────┘
```

### n8n vs Custom Code

| Aspect | n8n | Custom Code (Node.js) |
|--------|-----|----------------------|
| **Learning curve** | Low (visual) | Medium |
| **Speed to MVP** | Very fast | Slower |
| **Flexibility** | Limited by nodes | Unlimited |
| **Complex logic** | Harder | Easier |
| **Debugging** | Visual/easy | Requires logging |
| **Version control** | Harder | Git-friendly |
| **Self-hosting** | Yes (Docker) | Yes |
| **Team scaling** | Low-code team ok | Devs needed |

### When to Use n8n

✅ **Good for:**
- Quick prototypes
- Simple workflows
- Non-developer team members
- Integrating many services quickly

❌ **Not ideal for:**
- Complex business logic
- High-volume processing
- Fine-grained error handling
- Large development teams

### n8n Hosting Options

| Option | Cost | Setup |
|--------|------|-------|
| n8n Cloud | $20/mo+ | None (managed) |
| Self-host (Docker) | Free + server cost | Medium |
| Self-host (npm) | Free + server cost | Easy |

---

## Choosing AI Models & Services

### Decision Framework

```
                    ┌─────────────────┐
                    │  Need GPU?      │
                    └────────┬────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼                             ▼
        ┌─────────┐                   ┌─────────┐
        │   YES   │                   │   NO    │
        └────┬────┘                   └────┬────┘
             │                              │
             ▼                              ▼
    ┌────────────────┐             ┌────────────────┐
    │  Self-host on  │             │   Use Cloud    │
    │  GPU server    │             │   API services │
    │  (Lambda Labs, │             │   (Replicate,  │
    │   RunPod, own) │             │   OpenAI, etc) │
    └────────────────┘             └────────────────┘
```

### Recommended Stack for This POC

| Task | Service | Why |
|------|---------|-----|
| Script generation | **Gemini** | Free tier, good quality |
| Text-to-speech | **Edge-TTS** | Completely free |
| Lip sync video | **Replicate (SadTalker)** | Pay-per-use, no GPU needed |
| Video composition | **FFmpeg** | Free, battle-tested |

### Alternative Stacks

**Budget Option (All Free):**
- LLaMA (via HuggingFace free tier)
- Edge-TTS
- FFmpeg slideshow only (no lip sync)

**Premium Option (Best Quality):**
- GPT-4
- ElevenLabs (voice cloning)
- D-ID or HeyGen

**Self-Hosted Option (No Per-Use Costs):**
- LLaMA locally
- Coqui TTS locally
- SadTalker locally (needs GPU)

---

## Where to Host

### For the POC

| Component | Hosting |
|-----------|---------|
| Nuxt 3 Frontend | Vercel, Netlify (free) |
| Node.js Backend | Railway, Render (free tier) |
| File Storage | Local (POC), S3 later |

### For Production

```
┌─────────────────────────────────────────────────────────────┐
│                         PRODUCTION                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────┐     ┌─────────────┐     ┌─────────────────┐   │
│  │  CDN    │ ◄── │   Vercel    │     │   AWS/GCP       │   │
│  │(videos) │     │  (Frontend) │     │   (Backend)     │   │
│  └─────────┘     └─────────────┘     └─────────────────┘   │
│                                             │               │
│                                             ▼               │
│                                    ┌─────────────────┐      │
│                                    │  Redis Queue    │      │
│                                    │  (Background    │      │
│                                    │   processing)   │      │
│                                    └─────────────────┘      │
│                                             │               │
│                                             ▼               │
│                                    ┌─────────────────┐      │
│                                    │  Worker Server  │      │
│                                    │  (Video jobs)   │      │
│                                    └─────────────────┘      │
│                                             │               │
│                                             ▼               │
│                                    ┌─────────────────┐      │
│                                    │  S3 Storage     │      │
│                                    │  (Files/Videos) │      │
│                                    └─────────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### Hosting Providers Comparison

| Provider | Good For | Monthly Cost |
|----------|----------|--------------|
| **Vercel** | Frontend | Free - $20 |
| **Railway** | Backend + DB | Free - $5+ |
| **Render** | Backend | Free - $7+ |
| **AWS** | Everything (complex) | Pay-per-use |
| **DigitalOcean** | Simple VPS | $6+ |

---

## Build vs Buy Decision

### Option 1: Build Custom (This POC)

**Pros:**
- Full control
- Lower cost at scale
- Exact features you need
- No vendor lock-in

**Cons:**
- Development time
- Maintenance burden
- Need technical expertise

### Option 2: Use Existing Platforms

| Platform | What it Does | Cost |
|----------|--------------|------|
| **HeyGen** | Full AI video solution | $24/mo+ |
| **Synthesia** | AI avatars | $22/mo+ |
| **D-ID** | Talking avatars | $5.90+/video |
| **Pictory** | Text to video | $19/mo+ |

**When to buy:**
- Need it immediately
- No dev resources
- Simple use case
- Budget available

**When to build:**
- Custom requirements
- High volume (cost savings)
- Full control needed
- Have dev resources

### Hybrid Approach (Recommended)

1. **POC Phase:** Build simple version, validate concept
2. **MVP Phase:** Use paid APIs for speed
3. **Scale Phase:** Self-host expensive components

---

## Summary for Your Partner

> **Bottom line:** We're building a system that connects multiple AI services (like connecting smart sensors in IoT). Each service does one thing well - we orchestrate them together.
>
> - **No GPU needed** for POC (cloud APIs handle it)
> - **Mostly free** services for testing
> - **Can scale** by self-hosting later
> - **n8n is optional** - good for quick iteration, but code gives more control
> - **Same patterns** as any API integration in PHP/Node.js
