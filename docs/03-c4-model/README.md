# C4 model

The [C4 model](https://c4model.com) shows the architecture of Pandas Lessons as maps at different zoom levels. Each level answers a different question, and each page here zooms one step further in.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The system as one box, its people and the external systems it uses | Everyone |
| 2 | [02-container.md](02-container.md) | The runnable and stored parts (scripts, data files, notes, image files) | Technical readers |
| 3 | [03-component.md](03-component.md) | The scripts inside the Lesson Scripts container | Developers |
| 4 | [04-code.md](04-code.md) | Code-level structure, only where it helps | Not applicable here |
| + | [05-deployment.md](05-deployment.md) | Where the parts run on a learner computer | Developers, learners |

A "container" in C4 is anything that runs or stores data separately. It is not a Docker container.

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

## Notation rules

1. Every element shows its name, its type in brackets, its technology and a one-line responsibility.
2. Every arrow has a verb-phrase label and, where there is one, the technology in brackets. A dotted arrow is a link with no runtime call.
3. Every diagram has a heading that gives its level and scope.
4. Element names are the same on every page, in [arc42](../02-arc42/README.md) and in the [RTM](../05-rtm/README.md).
5. Only what the repository shows is drawn. Every element and arrow is backed by a file listed in its page's Evidence line.

**Evidence:** `README.md`, `ARCHITECTURE.md`, the folder tree of the repository.
