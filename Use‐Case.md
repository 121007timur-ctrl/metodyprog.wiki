# Use Case Diagram (UML)

```mermaid
flowchart TD
    User["<b>User</b><br>(actor)"]
    Admin["<b>Admin</b><br>(actor)"]
    
    User --- UC1
    User --- UC2
    User --- UC3
    User --- UC4
    User --- UC5
    User --- UC6
    User --- UC7
    User --- UC8
    
    Admin --- UC1
    Admin --- UC9
    Admin --- UC10
    Admin --- UC11
    
    UC1["<b>Login</b><br><<use case>>"]
    UC2["<b>Add item</b><br><<use case>>"]
    UC3["<b>Delete item</b><br><<use case>>"]
    UC4["<b>Edit item</b><br><<use case>>"]
    UC5["<b>Apply filter</b><br><<use case>>"]
    UC6["<b>Reset filter</b><br><<use case>>"]
    UC7["<b>Sort ascending</b><br><<use case>>"]
    UC8["<b>Sort descending</b><br><<use case>>"]
    UC9["<b>View users list</b><br><<use case>>"]
    UC10["<b>Delete user</b><br><<use case>>"]
    UC11["<b>View statistics</b><br><<use case>>"]