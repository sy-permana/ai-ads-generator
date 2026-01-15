# AI Video Generator - Developer Guide 🤖

> **For programmers who know code but are new to AI integration**

---

## The Big Picture: It's Just APIs

If you've ever called a REST API (like Stripe, Twilio, or any third-party service), **you already know how to use AI**. 

AI services are just APIs that:
1. You send data to (text, images, audio)
2. They process it with their models
3. They return results

**That's it.** No PhD in machine learning required.

---

## If You Know PHP/Drupal, You Already Get This

Think about how you'd integrate a payment gateway in Drupal/PHP:

```php
// PHP - Calling Stripe API
$stripe = new \Stripe\StripeClient('sk_test_xxx');
$charge = $stripe->charges->create([
    'amount' => 2000,
    'currency' => 'usd',
    'source' => 'tok_visa',
]);
// $charge contains the result
```

**AI is exactly the same pattern:**

```php
// PHP - Calling OpenAI API (same concept)
$client = new OpenAI\Client('sk-xxx');
$response = $client->chat()->create([
    'model' => 'gpt-4',
    'messages' => [
        ['role' => 'user', 'content' => 'Write a product description for a water bottle']
    ]
]);
// $response contains the generated text
```

**Same pattern:** Initialize client → Call method → Get result.

---

## IoT Analogy: AI Services = Smart Sensors

Think of AI services like smart sensors in an IoT system:

| IoT System | AI Video Generator |
|------------|-------------------|
| **Temperature sensor** reads environment → returns number | **Gemini** reads product info → returns script text |
| **Camera module** captures image → returns image data | **TTS service** reads text → returns audio file |
| **Central hub** orchestrates all sensors | **Our backend** orchestrates all AI services |
| Sensors do the specialized work | AI services do the specialized work |
| You write code to connect & process | You write code to connect & process |

**Key insight:** Just like you don't build your own temperature sensor (you buy one and integrate it), you don't build your own AI model (you use an API and integrate it).

---

## How This Project Works

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   User Input    │ ──▶ │   Our Backend   │ ──▶ │   AI Services   │
│  (text, images) │     │   (Node.js)     │     │   (APIs)        │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                │
                                ▼
                        ┌─────────────────┐
                        │  Output Video   │
                        │    (.mp4)       │
                        └─────────────────┘
```

We're essentially **orchestrating** multiple AI services, each doing one thing well.

---

## Service 1: Script Generation (Gemini)

**What it does:** Takes product info and generates a video script

**The "ChatGPT" way you might think:**
> "Hey ChatGPT, write me a script for a water bottle ad"

**The actual code way:**

```javascript
import { GoogleGenerativeAI } from '@google/generative-ai';

const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY);

async function generateScript(productInfo) {
  const model = genAI.getGenerativeModel({ model: 'gemini-pro' });
  
  const prompt = `
    Create a 30-second video ad script for:
    Product: ${productInfo.name}
    Description: ${productInfo.description}
    Target audience: ${productInfo.audience}
    
    Return JSON format:
    { "voiceover": "...", "scenes": [...] }
  `;
  
  const result = await model.generateContent(prompt);
  return JSON.parse(result.response.text());
}

// Usage
const script = await generateScript({
  name: "Titanium Water Bottle",
  description: "Unbreakable, keeps drinks cold for 24 hours",
  audience: "Outdoor enthusiasts"
});

console.log(script.voiceover);
// "Meet the last water bottle you'll ever need..."
```

**Key insight:** It's just an HTTP call that returns text. We structure the prompt to get JSON back, then parse it like any API response.

---

## Service 2: Text-to-Speech (Edge-TTS)

**What it does:** Converts text to natural-sounding audio

**You might think:** "I need expensive software or complex ML models"

**Reality:** Free API, 3 lines of code:

```javascript
import { MsEdgeTTS } from 'msedge-tts';

async function textToSpeech(text, outputPath) {
  const tts = new MsEdgeTTS();
  await tts.setMetadata('en-US-AriaNeural', 'audio-24khz-96kbitrate-mono-mp3');
  
  // That's it. Text in, audio file out.
  await tts.toFile(outputPath, text);
}

// Usage
await textToSpeech(
  "Meet the last water bottle you'll ever need",
  "./output/voiceover.mp3"
);
```

**Key insight:** Microsoft provides this free. No API key needed. Same voices used in Edge browser's "Read Aloud" feature.

---

## Service 3: Lip Sync Video (Replicate)

**What it does:** Takes a photo + audio → makes the person "speak"

**You might think:** "This must be super complex deepfake stuff"

**Reality:** One API call:

```javascript
import Replicate from 'replicate';

const replicate = new Replicate({ auth: process.env.REPLICATE_API_TOKEN });

async function createTalkingHead(imagePath, audioPath) {
  const output = await replicate.run(
    "cjwbw/sadtalker:latest",  // The AI model
    {
      input: {
        source_image: imagePath,  // Photo of person
        driven_audio: audioPath,  // The voiceover
        enhancer: "gfpgan"        // Improves face quality
      }
    }
  );
  
  return output; // URL to the generated video
}

// Usage
const videoUrl = await createTalkingHead(
  "https://example.com/person.jpg",
  "https://example.com/voiceover.mp3"
);
// Returns: https://replicate.delivery/abc123/output.mp4
```

**Key insight:** Replicate hosts open-source AI models. You pay per second of compute (~$0.01-0.05 per video). No GPU needed on your machine.

---

## Service 4: Video Composition (FFmpeg)

**What it does:** Combines images, audio, transitions into final video

**This one is NOT AI** - it's the same FFmpeg video tool used for decades:

```javascript
import ffmpeg from 'fluent-ffmpeg';

async function createSlideshow(images, audioPath, outputPath) {
  return new Promise((resolve, reject) => {
    let command = ffmpeg();
    
    // Add each image with duration
    images.forEach(img => {
      command = command.input(img).inputOptions(['-loop 1', '-t 5']);
    });
    
    // Add audio
    command
      .input(audioPath)
      .complexFilter([
        // Fade transitions between images
        '[0:v][1:v]xfade=transition=fade:duration=1:offset=4[v01]',
        '[v01][2:v]xfade=transition=fade:duration=1:offset=8[vout]'
      ])
      .outputOptions(['-map [vout]', '-map 3:a', '-shortest'])
      .output(outputPath)
      .on('end', resolve)
      .on('error', reject)
      .run();
  });
}
```

**Key insight:** FFmpeg is battle-tested, free, and runs everywhere. We use it to stitch everything together.

---

## The Complete Flow

```javascript
async function generateVideo(userInput) {
  // 1. Generate script with AI
  const script = await generateScript(userInput.productInfo);
  
  // 2. Convert script to audio
  const audioPath = await textToSpeech(script.voiceover);
  
  // 3. Create video
  if (userInput.hasHumanPhoto) {
    // Make the human "speak" the script
    return await createTalkingHead(userInput.humanPhoto, audioPath);
  } else {
    // Create slideshow of product images
    return await createSlideshow(userInput.productImages, audioPath);
  }
}
```

**That's the entire core logic.** The rest is just:
- File handling
- Error handling
- Status updates
- Frontend UI

---

## Cost Breakdown (POC)

| Service | Cost |
|---------|------|
| Gemini | Free (60 req/min) |
| Edge-TTS | Free |
| Replicate | ~$0.01-0.05 per video |
| FFmpeg | Free |

**Total per video:** Basically free for testing

---

## Common Questions

### "Don't I need a powerful GPU?"

**No.** All the heavy AI processing happens on:
- Google's servers (Gemini)
- Microsoft's servers (Edge-TTS)  
- Replicate's servers (SadTalker)

Your server just orchestrates API calls.

### "What if these services go down or change pricing?"

That's why we document alternatives:
- Gemini → OpenAI, Claude, local LLaMA
- Edge-TTS → OpenAI TTS, ElevenLabs, Coqui (self-hosted)
- Replicate → HuggingFace, self-hosted SadTalker

### "Can we self-host everything?"

**Yes, for production scale:**
- Run LLaMA locally for script generation
- Run Coqui TTS locally for voice
- Run SadTalker on your own GPU server

Trade-off: More infrastructure to manage, but no per-use costs.

### "How is this different from just using ChatGPT?"

| ChatGPT (chat interface) | Our System (API integration) |
|--------------------------|------------------------------|
| Manual copy-paste | Automated pipeline |
| One task at a time | Orchestrated workflow |
| Text output only | Text + audio + video |
| No customization | Full control |

---

## TL;DR

1. **AI services are just APIs** - send data, get results
2. **We orchestrate multiple services** - each does one thing well
3. **No GPU needed** - cloud services handle the heavy lifting
4. **It's all just JavaScript/Node.js** - same skills you already have
5. **Costs are minimal** - mostly free for POC

---

## Ready to dive in?

Check the [implementation-plan.md](./implementation-plan.md) for the full technical breakdown, or start looking at the code once we build it!
