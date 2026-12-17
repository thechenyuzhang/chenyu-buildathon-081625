# Five prototypes in five hours

**AI Fund × DeepLearning.AI buildathon · August 2025**

I built these five demos solo, using several coding agents in parallel. With five hours to divide between them, I gave each experiment one user decision to support. The [React navigation](src/App.js) is the quickest way to see the five decisions side by side.

## Start with the inbox

If a newsletter and a request due tomorrow land in the same cluster, is it safe to archive the whole group? The [inbox screen](src/components/InboxTriage.js) separates fetching mail, grouping messages and acting on a cluster. The [backend route](backend/routes/inboxTriage.js) attaches a priority to each group and exposes an archive action.

A short demo can show the path from messages to a group action. Finding out whether the grouping protects rare urgent requests takes a separate evaluation. I would start with an invented inbox, add one urgent message to otherwise routine mail and count how often that message would disappear in a group action. A convincing demo should let the reviewer inspect the group before doing anything irreversible.

## Pick a task

| Route | Starting material | Question for the demo |
|---|---|---|
| [`/visual-memory`](src/components/VisualMemory.js) | A collection of images | Can I find an image without knowing its filename? |
| [`/voice-to-slide`](src/components/VoiceToSlide.js) | A spoken idea | What should appear on the slide? |
| [`/employee-engagement`](src/components/EmployeeEngagement.js) | Workplace feedback | Which themes deserve follow-up? |
| [`/codebase-time-machine`](src/components/CodebaseTimeMachine.js) | Repository history | How did this piece of code evolve? |
| [`/inbox-triage`](src/components/InboxTriage.js) | Messages | What needs my attention first? |

The [component directory](src/components) and [service routes](backend/routes) also contain a Knowledge Graph prototype. The five entries above reflect what appears in the demo navigation.

<details>
<summary>Start the React interface and inspect service requirements</summary>

```sh
npm ci
npm start
```

This starts the client. Consult the [backend notes](backend/DEV_README.md) for separate service requirements. Keep real inboxes, employee data and personal screenshots out of the demonstration.

The source review confirmed the five routes. Full builds and integrations were outside the check. A useful follow-up would be to ship one small synthetic fixture for each route so the five ideas can be compared without connecting accounts.

</details>

[Buildathon implementation notes (archive)](https://github.com/thechenyuzhang/chenyu-buildathon-081625/blob/d34c6e442b9ab6cfdb9dc75c2fd7322dfdc73615/README.md)

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
