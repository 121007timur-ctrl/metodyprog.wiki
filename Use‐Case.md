# Use Case Diagram

```mermaid
flowchart TD
    User1(["👤 User"])
    Admin1(["👑 Admin"])
    
    User1 --> UC1
    User1 --> UC2
    User1 --> UC3
    User1 --> UC4
    User1 --> UC5
    User1 --> UC6
    User1 --> UC7
    User1 --> UC8
    
    Admin1 --> UC9
    Admin1 --> UC10
    Admin1 --> UC11
    Admin1 --> UC1
    
    UC1(("Login"))
    UC2(("Add item"))
    UC3(("Delete item"))
    UC4(("Edit item"))
    UC5(("Apply filter"))
    UC6(("Reset filter"))
    UC7(("Sort ascending"))
    UC8(("Sort descending"))
    UC9(("View users list"))
    UC10(("Delete user"))
    UC11(("View statistics"))