# Use Case Diagram

```mermaid
flowchart TD
    subgraph User["User"]
        A1[Login]
        A2[Add item]
        A3[Delete item]
        A4[Edit item]
        A5[Apply filter]
        A6[Reset filter]
        A7[Sort ascending]
        A8[Sort descending]
    end
    
    subgraph Admin["Admin"]
        B1[Login]
        B2[View users list]
        B3[Delete user]
        B4[View statistics]
    end
    
    subgraph System["TextFilter System"]
        C1[Authorization]
        C2[List management]
        C3[Filtering]
        C4[Sorting]
        C5[User management]
    end
    
    User --> System
    Admin --> System