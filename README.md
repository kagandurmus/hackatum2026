# MedSim: Practice Diagnosing with a Virtual Patient

> A voice-based AI patient simulator where doctor candidates can make mistakes safely and learn to diagnose better.

<p align="center">
  <img src="images/thumbnail.png" alt="MedSim thumbnail" width="300">
</p>

[Try it live](https://medsim-sandbox.mxapps.io/index.html?profile=Responsive) | [Devpost submission](https://devpost.com/software/medsim-k6lndf)

Built at HackaTUM 2026.

## Test access

The live demo requires a login. To get your own test credentials, fill out the [access request form](https://tally.so/r/5Xxold). Accounts are created manually, so please allow some time for a reply.

MedSim is a simulator. Please do not enter real personal or medical data.

## The idea

Our aim is to help doctor candidates have a safe space to make mistakes and make sure they are capable of diagnosing patients in the best way possible. 

## What it does

**MedSim** is a voice-based virtual patient simulator. A student starts a consultation and simply *talks* to an AI patient who answers in real time, with a personality, an emotional state, and a hidden diagnosis.

When the student ends the consultation, MedSim reviews the whole session and returns customized feedback based on three things:

- **Tone:** how the student spoke to the patient (empathy, pacing, clarity).
- **Question quality:** whether the questions asked were relevant and covered what the case required.
- **The case study:** how the student's questions and final diagnosis compare with the underlying case.

## Walkthrough

### 1. Log in

![Login screen](images/login_screen.png)

### 2. Talk to the patient in real time

The student speaks naturally. The patient answers with voice, reacts to how it is being treated, and may hold back or distort information depending on its personality and state.

![Realtime voice conversation](images/realtime_voice_conversation.png)

### 3. Submit your diagnosis

![Diagnosis submission](images/diagnosis_submission_form.png)

### 4. Receive personalized feedback

![Sample consultation feedback](images/sample_consultation_feedback.png)

## How it works

MedSim separates **what the patient sounds like** from **who the patient is**. The speech model handles the live voice conversation, while a server-side patient engine keeps the character consistent and drives its emotional state. After the call, a feedback engine evaluates the full session.

```mermaid
flowchart LR
    subgraph BROWSER["Browser"]
        direction TB
        MIC["Student microphone"]
        SPK["Patient voice playback"]
        UI["Patient view: mood and behavioral cues"]
        FB["Feedback screen"]
    end

    subgraph OPENAI["OpenAI Realtime API"]
        direction TB
        SPEECH["Speech model: speech in, speech out"]
    end

    subgraph SERVER["Server"]
        direction TB
        ENGINE["Patient engine: persona, emotional state, hidden diagnosis"]
        LOG["Session record: transcript, tone, questions asked"]
        COACH["Feedback engine"]
    end

    CASES[("Case studies")]

    MIC -- "student audio" --> SPEECH
    SPEECH -- "patient voice" --> SPK
    SPEECH <-- "sideband events" --> ENGINE
    ENGINE -- "mood and cues" --> UI
    CASES --> ENGINE
    SPEECH -- "transcript and audio signals" --> LOG
    ENGINE -- "state changes" --> LOG
    UI -- "hang up and diagnosis" --> COACH
    LOG --> COACH
    CASES --> COACH
    COACH -- "customized feedback" --> FB
```

**Step by step**

1. The student's microphone audio streams from the browser to the OpenAI Realtime speech model, which answers with the patient's voice in real time.
2. In parallel, a sideband channel connects the speech model to the server-side patient engine. The engine decides how the patient behaves: its current emotional state, what it reveals, and what it withholds, all driven by the selected case study.
3. The engine sends mood and behavioral cues back to the browser, so the interface reflects how the patient is feeling.
4. Throughout the call, the server records the transcript, the student's tone, and the questions asked.
5. When the student hangs up and submits a diagnosis, the feedback engine compares the session against the case study and produces customized feedback on tone, question relevance, and diagnostic accuracy.

## Challenges we ran into

- **Making the voice feel natural.** Latency, interruptions and keeping the patient in character took a lot of prompt tuning.
- **Fair, structured scoring.** Getting an LLM to return consistent scores with real evidence from the transcript, and not just generic praise, needed careful prompt design and a strict output format.
- **Working inside a low-code platform.** Voice streaming needed a custom widget, and many UI changes had to be made by hand in Mendix Studio Pro.

## What's next for MedSim

- More case studies across specialties and difficulty levels
- Progress tracking across multiple sessions
- Additional languages

## Built with

- Custom voice-streaming widget, written in Java and JS
- OpenAI Realtime API for speech in and speech out
- LLM-based feedback engine

## Team

- Dilser, Backend, APIs
- Kağan , Frontend, APIs
