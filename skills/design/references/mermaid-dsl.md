# Mermaid dsl rules (toolmaker-agent UML)

These rules come from real rendering failures in toolmaker-agent. The server doesn't parse dsl: a broken diagram saves fine and then fails to render in the UI.

## Contents

- General
- architecture-beta (kind=architecturediagram)
- usecase-beta (kind=usecasediagram)
- Examples for the other kinds

## General

- The first line is the kind's keyword; see the kind table in SKILL.md.
- Write complete, renderable source that reflects what the user described. The examples show syntax only; don't copy them as is.
- Quote a label that contains `( ) [ ] { } "` or arrow-like sequences such as `--` or `-->`.

## architecture-beta

- **Always quote** the text in `[label]`: `service db(database)["Database"]`. An unquoted non-ASCII label (e.g. Chinese) breaks the lexer; quoting is always valid.
- Keep connections a simple chain or tree. When two different services connect to the same target from the same side (two lines like `X:R -- L:target`), the grid layout can put both sources in one cell and draw them on top of each other. Route through one path instead.

```
architecture-beta
    group api(cloud)["API layer"]
    service gw(server)["Gateway"] in api
    service db(database)["Database"] in api
    gw:R -- L:db
```

## usecase-beta

This is Mermaid's own syntax, not PlantUML. The keyword is `usecase-beta` (not `usecaseDiagram`).

- Actors: `actor Customer` or `actor Customer("Customer")`. There is no `as` keyword.
- **Every actor needs its own `actor` line.** An identifier that only appears in a relationship renders as a use case ellipse, with no error.
- Use cases: `PlaceOrder("Place order")` is an ellipse, `PlaceOrder["Place order"]` a rectangle.
- Relationship endpoints are **bare identifiers**: `Customer --> PlaceOrder`. `Customer --> (Place order)` fails to parse.
- Close a system boundary with `end`, not braces:

```
usecase-beta
    direction LR
    actor Customer("Customer")
    systemBoundary "Order system"
        PlaceOrder("Place order")
        Pay("Pay")
    end
    Customer --> PlaceOrder
    PlaceOrder ..> : include Pay
```

- Relationships: association `-->`, `<-->`, optionally with `: label`; `A ..> : include B` and `A ..> : extend B` need use cases at both ends; generalization `A --|> B` needs two actors or two use cases.
- Optional `direction TD/TB/BT/LR/RL` right after the first line.

## Examples for the other kinds

```
flowchart TD
    A[Start] --> B{Logged in?}
    B -->|Yes| C[Home]
    B -->|No| D[Login page]
```

```
classDiagram
    class Product {
        +int oid
        +string name
    }
    Product "1" --> "*" Feature
```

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

```
stateDiagram-v2
    [*] --> draft
    draft --> reviewing
    reviewing --> approved
    approved --> [*]
```

```
erDiagram
    PRODUCT ||--o{ FEATURE : contains
    FEATURE ||--o{ REQUIREMENT : contains
```
