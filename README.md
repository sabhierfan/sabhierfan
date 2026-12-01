# Syed Abdul Hadi Sabih

I built [Voxely](https://voxely.space/), a voice AI receptionist that answers business calls around the clock, books appointments, and takes messages. I specialize in real-time audio over WebRTC and self-hosted speech recognition and synthesis.

### Flagship Projects

**Voxely**

When a caller finishes speaking, the receptionist has to start its reply quickly enough to keep the conversation flowing. I built a WebRTC pipeline that coordinates speech recognition, response generation, and speech synthesis with a sub-second turn latency target. The application uses FastAPI and React with TypeScript.

**Voice Cloning Engine** [[Code](https://github.com/sabhierfan/voice-cloning-engine)]
- **Problem**: Third-party voice synthesis APIs are expensive and introduce network latency to real-time pipelines.
- **Stack**: PyTorch, RVC v2, HiFi-GAN vocoders, ContentVec.
- **Hard part**: Optimizing feature extraction and vocoder inference for strict real-time execution.
- **Result**: Self-hosted, high-fidelity voice cloning engine trained on just 2 hours of clean audio data.

**Concurrent Voice Session Infrastructure**

I built a Python framework to run concurrent headless voice sessions on a single Linux host. Each Docker container reads from its own virtual microphone through ALSA/PulseAudio. That isolation lets each session transcribe its own audio and handle intent independently.

```mermaid
flowchart TB
    subgraph host["Single Linux host"]
        micA["Virtual microphone A"] --> sessionA["Headless session A · Docker container"]
        micB["Virtual microphone B"] --> sessionB["Headless session B · Docker container"]
    end
```

### Other Projects

- **Medinova** — Healthcare scheduling platform prototype with patient/doctor/admin dashboards and an AI symptom-triage assistant. [[Code](https://github.com/sabhierfan/medinova)] [[Live Demo](https://medinova.21108124ml.workers.dev)]
- **HourHive.ai** — Timetable management system for universities with AI-optimized generation and conflict resolution. [[Code](https://github.com/sabhierfan/HourHive.ai)]
- **Skin Analyze** — Cross-platform React Native app for skin analysis with camera capture and on-device ML inference. [[Code](https://github.com/sabhierfan/Skin_Analyze)]
- **ChronosAI** — Schedule and timetable management web app with Firebase-backed auth. [[Live Demo](https://chronosai-frontend.pages.dev)]
- **Little Story Teller** — AI-powered storytelling app generating stories via NLP. [[Code](https://github.com/sabhierfan/Little-Story-Teller)]

### Client Work

- **Earth Engineering Associates** — Website for a geotechnical/geological engineering consulting firm. [[Live Demo](https://earth-engineering-website.pages.dev)]
- **Designer Portfolio** — Portfolio site built for a visual and brand designer client. [[Live Demo](https://saad-portfolio.21108124ml.workers.dev)]

### NDA
- More client & enterprise projects across AI, web, and mobile — under NDA.

### Contact

- **Email**: [sabhi@voxely.space](mailto:sabhi@voxely.space)
- **LinkedIn**: [abdulhadiai](https://www.linkedin.com/in/abdulhadiai/)
- **Upwork**: [Profile](https://www.upwork.com/freelancers/~01eb73aa00b031cb53?mp_source=share)
- **Fiverr**: [Profile](https://www.fiverr.com/s/5rg3apE)
