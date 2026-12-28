# Training

# Coach Maya — Student Soft Skills Trainer

An interactive, single-file HTML web app that helps students practice spoken English and soft skills using Text-to-Speech (TTS) and Speech-to-Text (STT). It runs directly in the browser with no external libraries, CDNs, or API keys required.

## Features

- **Personalized Onboarding:** Coach Maya greets the student aloud, asks for their name, and reuses it across all modules, feedback cards, scorecards, and exit messages.
- **20 Practical Modules:** Covers everyday conversations, emotions, asking for directions, college/bank/doctor requests, phone calls, expressing opinions (Parts 1–4), CV writing, and interviews (Parts 1–2).
- **Indian English Voice Controls:** Prioritizes an Indian female (`en-IN`) browser voice when available, with **Voice Tone** and **Speech Speed** selectors, a **Test Speaker** chime, and mid-session voice settings.
- **Speech-to-Text with Typing Fallback:** Uses the Web Speech API (`en-IN`) for voice replies with live transcription, plus a text box for typing.
- **Instant Coaching Feedback:** Evaluates responses out of 10 using a context-aware 4-criteria rubric (**Tone/Politeness**, **Clarity**, **Confidence**, and **Relevance**), includes a **Polish Check** for typos or missing words, and provides hints with vocabulary chips.
- **Best Ways to Say It:** Offers 3 tailored alternative responses per module (*Natural & Everyday*, *Expressive & Clear*, and *Polite & Professional*) with individual **Listen** buttons and **Hear All 3** sequential playback.
- **Flexible Navigation & Progress:** Jump to any module via the menu with completion checkmarks and scores, retry answers, or **Exit** after any module to view the Session Summary with a spoken goodbye.

## How to Use

- **Desktop/Laptop:** Open the `.html` file directly in Google Chrome.
- **Mobile Phones (recommended for students):** Rename the HTML file (e.g., `coach_maya_soft_skills.html`) to `index.html`, enable **GitHub Pages** (`Settings → Pages`), and share the `https://` link.

> **Mobile Note:** Serving the app over `https://` allows mobile browsers (Chrome on Android, Safari on iOS) to show the microphone permission prompt and connect cleanly to Text-to-Speech. On Android, make sure **Speech Services by Google** is enabled with the **English (India)** voice pack installed. Mobile speech-to-text generally requires an active internet connection unless offline speech packs are downloaded.
