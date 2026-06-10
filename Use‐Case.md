# Use Case Diagram

## Actors

| Actor | Description |
|-------|-------------|
| 👤 User | Regular user |
| 👑 Admin | Administrator |

## Use Case Diagram

```mermaid
graph TD
    subgraph Actors
        U[👤 User]
        A[👑 Admin]
    end

    subgraph UseCases
        UC1((Login))
        UC2((Add item))
        UC3((Delete item))
        UC4((Edit item))
        UC5((Apply filter))
        UC6((Reset filter))
        UC7((Sort ascending))
        UC8((Sort descending))
        UC9((View users list))
        UC10((Delete user))
        UC11((View statistics))
    end

    U --- UC1
    U --- UC2
    U --- UC3
    U --- UC4
    U --- UC5
    U --- UC6
    U --- UC7
    U --- UC8
    
    A --- UC1
    A --- UC9
    A --- UC10
    A --- UC11