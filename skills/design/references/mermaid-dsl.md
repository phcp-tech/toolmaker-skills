# Mermaid dsl rules (toolmaker-agent UML)

toolmaker-agent renders with Mermaid 13. These rules were checked against that version. The server doesn't parse dsl: a broken diagram saves fine and then fails to render in the UI.

## Contents

- General
- flowchart
- classDiagram (kind=classdiagram)
- sequenceDiagram (kind=sequencediagram)
- stateDiagram (kind=statediagram)
- erDiagram (kind=erdiagram)
- architecture (kind=architecturediagram)
- usecase (kind=usecasediagram)

## General

- The first line is the kind's keyword; see the kind table in SKILL.md.
- Write complete, renderable source that reflects what the user described. The examples show syntax only; don't copy them as is.
- Use short ASCII ids and put the user's language in labels.
- Quote a label that contains `( ) [ ] { } "` or arrow-like sequences such as `--` or `-->`.

## flowchart

- `end` is a keyword: `A --> end` fails. Use `done["end"]`.
- Put spaces around links: `A---oB` draws a circle end to `B`, not a link to `oB`.
- Quote edge labels with brackets too: `A -->|"yes (default)"| B`.
- Close every `subgraph` with `end`; give it an id and a label: `subgraph api["API layer"]`.

```
flowchart TD
    A[Start] --> B{Logged in?}
    B -->|Yes| C[Home]
    B -->|No| D[Login page]
```

## classDiagram

- Use a label for a display name with spaces or brackets: `class Order["Order (main)"]`. `class Order item` silently becomes `Orderitem`.
- Write generics with `~`: `+List~int~ items`.
- Relationships: inheritance `<|--`, realization `<|..`, composition `*--`, aggregation `o--`, association `-->`, dependency `..>`.

```
classDiagram
    class Product {
        +int oid
        +string name
    }
    Product "1" --> "*" Feature
```

## sequenceDiagram

- Don't use `;` or `#` in message text. `;` ends the statement and breaks the diagram; `issue #5` silently renders as `issue`.
- Close every `alt`, `opt`, `loop` and `par` with `end`.
- Deactivate only an active participant: pair `A->>+B` with `B-->>-A`.

```
sequenceDiagram
    actor User
    participant Web
    participant API
    User->>Web: Submit form
    Web->>API: POST /items
    alt Success
        API-->>Web: 201
    else Failure
        API-->>Web: 400
    end
```

## stateDiagram

- A state name with spaces needs an alias: `state "Waiting for payment" as Wait`. `Wait pay --> Paid` silently creates two states.
- Transition labels follow a colon: `Wait --> Paid: payment received`.

```
stateDiagram
    [*] --> draft
    draft --> reviewing
    reviewing --> approved
    approved --> [*]
```

## erDiagram

- Every relationship needs a label. Quote it when it has more than one word: `A ||--o{ B : "has many"`.
- Quote an entity name with spaces: `"ORDER ITEM"`. Unquoted, it silently becomes two entities.
- Attributes are `type name`, optionally with `PK`/`FK` and a quoted comment: `int id PK "primary key"`.

```
erDiagram
    PRODUCT ||--o{ FEATURE : contains
    FEATURE ||--o{ REQUIREMENT : contains
```

## architecture

- Quote the text in `[label]`: `service db(database)["Database"]`.
- The only icons are `cloud`, `database`, `disk`, `internet` and `server`. Any other name renders as a question mark.
- Both ends of a connection need a side: `gw:R -- L:db`, or `gw:R --> L:db` with an arrow. `gw --> db` fails to parse.
- Connect services, not groups. To draw the line from the group's border, add `{group}` to a service inside it: `gw{group}:R --> L:db`.
- Keep connections a simple chain or tree; crossing ones run through other services and labels.

```
architecture
    group api(cloud)["API layer"]
    service gw(server)["Gateway"] in api
    service db(database)["Database"] in api
    gw:R -- L:db
```

## usecase

This is Mermaid's own syntax, not PlantUML. The keyword is `usecase` (not `usecaseDiagram`).

- Ids are ASCII letters, digits and `_` only. Put other text in the label: `actor Customer("顾客")`.
- Actors: `actor Customer` or `actor Customer("Customer")`. There is no `as` keyword.
- **Every actor needs its own `actor` line.** An identifier that only appears in a relationship renders as a use case ellipse, with no error.
- Use cases: `PlaceOrder("Place order")` is an ellipse, `PlaceOrder["Place order"]` a rectangle.
- Relationship endpoints are **bare identifiers**: `Customer --> PlaceOrder`. `Customer --> (Place order)` fails to parse.
- Close a system boundary with `end`, not braces. It holds only actors and use cases: relationships go outside it, and boundaries can't be nested.

```
usecase
    direction LR
    actor Customer("Customer")
    systemBoundary "Order system"
        PlaceOrder("Place order")
        Pay("Pay")
    end
    Customer --> PlaceOrder
    PlaceOrder ..> : include Pay
```

- Relationships: association `-->`, `<--`, `--`, optionally with a label: `Customer -- "places" --> PlaceOrder`; `A ..> : include B` and `A ..> : extend B` need use cases at both ends; generalization `A --|> B` needs two actors or two use cases.
- Optional `direction TD/TB/BT/LR/RL` right after the first line.
