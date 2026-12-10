# Software tabs: the simple software style

Approved by the user on a real client project (Dec 2026). Use it on every software tab (Firmware, Backend, Frontend, Code, App) in every hub. Goal: a newcomer understands the software in one minute, with very little text.

## What the tab shows, in this order
1. **Details**: one or two sentences (`summary`), the stack chips, owner, status.
2. **Block diagram** (`kind: "blocks"`): hardware or inputs on the left, the tasks or services in the middle, storage and cloud on the right. 5 to 10 blocks, one word or two per label, one short verb per arrow.
3. **State machine** (`kind: "states"`): the device or app states as pills, the event that moves between them on each arrow. 4 to 8 states.
4. **Runtime tasks** (`runtime`, title in `runtimeTitle`, for example "FreeRTOS tasks"): name, priority, stack, job in a few words. For a web backend: workers or jobs.
5. **Files and functions** (`code`): the whole source tree in dash style, every file with its functions under it.

Leave out `layers`, `items` and `tree` when this style is used: they repeat the diagram and the code tree. Old hubs that have them still show them.

## Data
```js
sections: { firmware: {
  summary: "C on ESP-IDF v5 with FreeRTOS. Skeleton builds; 5 tests pass.", stack: ["C", "ESP-IDF v5", "FreeRTOS"], owner: "Karim", status: "doing",
  runtimeTitle: "FreeRTOS tasks",
  runtime: [{ name: "task_measure", prio: "5", stack: "4 KB", job: "Read the 4 load cells 10 times a second" }],
  code: ["- firmware/", "--- main/", "------- main.c", "---------- app_main() | start everything", "--- components/", "------- scale/", "---------- scale.c", "------------- scale_read() | grams"]
} }
diagrams: [
  { id: "fwb", kind: "blocks", tab: "Firmware", status: "proposed", title: "Software block diagram", note: "One short line.", cols: 6, rows: 4,
    labels: [{ col: 0, row: 0, text: "Hardware" }, { col: 1, row: 0, text: "FreeRTOS tasks" }],
    nodes: [{ id: "cells", label: "4 load cells", col: 0, row: 0, tone: "hw" }, { id: "measure", label: "MEASURE", col: 1, row: 0, tone: "task" }],
    edges: [{ from: "cells", to: "measure", label: "weight" }] },
  { id: "fws", kind: "states", tab: "Firmware", status: "proposed", title: "Device state machine", cols: 6, rows: 3.3,
    nodes: [{ id: "boot", label: "BOOT", col: 0, row: 1, tone: "plain" }, { id: "weigh", label: "WEIGHING", sub: "Wi-Fi off", col: 2, row: 1, tone: "task" }],
    edges: [{ from: "boot", to: "weigh", label: "Wi-Fi saved" }, { from: "weigh", to: "boot", label: "reboot", via: [[2.5, 3.15], [0.5, 3.15]] }] }
]
```

- **Grid.** Each block sits in a cell: `col`, `row` (from 0), optional `w` (cells wide). Leave an empty column between blocks whose arrows carry long labels.
- **Tones.** `task` (lime: tasks, services, the main state), `warn` (orange: zeroing, error, special state), `hw` (hardware, inputs), `store` (storage, database), `cloud` (blue outline: platform, external service), `plain` (other states).
- **Arrows.** Same row or column: a straight line; two arrows in opposite directions sit side by side. Otherwise an elbow. For a loop or a route around blocks give `via` points in grid units (0.5 = cell centre) that line up with the block centres.
- **Labels.** `labels` puts small headings on the grid. Arrow labels sit on the longest segment.

## Code tree rules
- Dash style, as the user writes it: `-` root, then 2, 4 or 3 more dashes per level (`---`, `-------`, `----------`, `-------------`). Folders end with `/`, functions end with `()`.
- A note after ` | `: three words at most (`to do`, `pin map`, `4 cells at once`).
- Take the functions from the headers or the code; never invent them. Files not written yet get `| planned`.

## Writing
- Few words. No paragraphs inside the tab. Explain in the arrow label or not at all.
- Diagrams stay `proposed` until the user confirms them.
- Check the tab in both themes with a headless browser after a change; labels must not touch blocks.
