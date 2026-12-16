# Five prototypes in five hours

A buildathon explored five ways to turn stored information into something a person can use. The React navigation is the clearest record of what made it into the demo.

I built all five prototypes solo during a five-hour challenge hosted by AI Fund and DeepLearning.AI. I used coding agents to work through the implementations. The time constraint shaped the scope. Each idea needed a short path from one recognizable input to a screen someone could inspect.

## Pick a task

| Route | Starting material | Question for the demo |
|---|---|---|
| `/visual-memory` | A collection of images | Can I find an image without knowing its filename? |
| `/voice-to-slide` | A spoken idea | What should appear on the slide? |
| `/employee-engagement` | Workplace feedback | Which themes deserve follow-up? |
| `/codebase-time-machine` | Repository history | How did this piece of code evolve? |
| `/inbox-triage` | Messages | What needs my attention first? |

## Walk through inbox triage

Use a fictional inbox containing a calendar reminder, a newsletter and a request due tomorrow. Before looking at the UI, decide which message needs action and why. Trace the page from [the router](src/App.js) to [the screen](src/components) and its [backend route](backend/routes). Check where the interface gets its data and what happens when a result is missing. This is a walkthrough prompt, with no recorded accuracy score.

The code also contains a Knowledge Graph component. The five routes above are the ones in the demo navigation. Counting components alone gives a different total.

## Start with the interface

```sh
npm ci
npm start
```

This starts the client. Consult the [backend notes](backend/DEV_README.md) for separate service requirements. Keep real inboxes, employee data and personal screenshots out of the demonstration.

The source review confirmed the five routes. Full builds and integrations were outside the check. A useful follow-up would be to ship one small synthetic fixture for each route so the five ideas can be compared without connecting accounts.

[Buildathon implementation notes (archive)](https://github.com/thechenyuzhang/chenyu-buildathon-081625/blob/d34c6e442b9ab6cfdb9dc75c2fd7322dfdc73615/README.md)

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
