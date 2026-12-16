# Five prototypes in five hours

A buildathon explored five ways to turn stored information into something a person can use. The React navigation is the clearest record of what made it into the demo.

## How it works

Start in [the router](src/App.js). Visit `/visual-memory` for image recall, `/voice-to-slide` for audio, `/employee-engagement` for feedback, `/codebase-time-machine` for repository history and `/inbox-triage` for messages.

Each screen has a [React component](src/components) and corresponding [server routes](backend/routes). A sixth Knowledge Graph component exists outside the five navigation routes. The [backend guide](backend/DEV_README.md) covers integrations. Use fixtures instead of linking real mail or workplace accounts.

## Local setup

```sh
npm ci && npm start
```

## What you can inspect

The client command starts the interface only. The five routed prototypes and the additional graph code explain why the historical notes mention six applications. External integrations were not exercised.

Local verification covered syntax in 31 JavaScript or TypeScript files. The command above is a setup path. A complete application build remains unverified.

[Buildathon implementation notes at the original revision](https://github.com/thechenyuzhang/chenyu-buildathon-081625/blob/d34c6e442b9ab6cfdb9dc75c2fd7322dfdc73615/README.md)
