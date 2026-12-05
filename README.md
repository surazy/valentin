# Valentine's Surprise

A small React/Vite web experience with animated hearts, confetti, and a finale. An optional Gemini integration experiments with personalized messages.

## Run locally

```sh
git clone https://github.com/surazy/valentin.git
cd valentin
npm install
npm run dev
```

Use `npm run build` and `npm run preview` to inspect a static build of the experience.

## AI feature and deployment

Leave real Gemini credentials unset when running or distributing the current frontend. [Vite configuration](vite.config.ts) can embed the key into the client build, where visitors could read it. To publish the AI feature, first move credentialed requests to a server and rotate any key included in a previous public build. The [Gemini service](services/geminiService.ts) is the integration entry point.
