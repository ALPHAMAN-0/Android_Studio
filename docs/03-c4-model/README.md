# C4 model: architecture diagrams

The [C4 model](https://c4model.com) shows the architecture as maps at different zoom levels, like
a map app. Each level answers a different question. The diagrams here are the single source: the
[arc42 pages](../02-arc42/README.md) link to them and do not copy them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The app as one box, its user and the external Telegram service | Everyone |
| 2 | [Container](02-container.md) | The runnable parts (Android Shell, Web App, Device Preferences) and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the Web App | Developers |
| 4 | [Code](04-code.md) | The data types of the file index and settings | Developers |
| + | [Deployment](05-deployment.md) | Where the app is built and runs | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

The same colours mean the same kind of element in every level: dark blue for the person, blue for
the system, light blue for containers, pale blue for components, grey for external systems. Arrows
are labelled with what they do and the protocol or technology they use.

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that gives its level and scope.
4. A diagram has at most about 15 to 20 elements. Larger areas are split.
5. Names are the same in all levels, in arc42, in the ADRs and in the [RTM](../05-rtm/README.md).
6. Only what exists in the code or configuration is drawn. Arrows that come from platform behaviour
   are marked `(inferred)`.

## Names used everywhere

| Name | C4 type | Meaning |
|------|---------|---------|
| App user | Person | The person who installs the app, creates the bot and channel, and stores files |
| Unlimitade Storage | Software system | The Android app as a whole |
| Android Shell | Container | The Android app project that hosts the WebView (Capacitor 7, Gradle) |
| Web App | Container | The React 19 single-page app that runs inside the WebView |
| Device Preferences | Container (data store) | Capacitor Preferences on the device: settings, key and database blob |
| Telegram Bot API | External system | The Telegram HTTPS API at `api.telegram.org` and the user's private channel |
| Bootstrap, Router and layout, Pages, File components, Setup wizard, Hooks, Upload store, Telegram service, Database service, Settings and crypto service, Thumbnail service | Components | Parts of the Web App, see [Level 3](03-component.md) |
