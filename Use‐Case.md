# Use Case Diagram for TextFilter

```mermaid
graph TD
    User["👤 User"]
    Admin["👑 Admin"]
    
    User --- Login
    User --- Add
    User --- Delete
    User --- Edit
    User --- Filter
    User --- Reset
    User --- SortAsc
    User --- SortDesc
    
    Admin --- Login
    Admin --- ViewUsers
    Admin --- DeleteUser
    Admin --- Stats
    
    Login(("Login"))
    Add(("Add item"))
    Delete(("Delete item"))
    Edit(("Edit item"))
    Filter(("Apply filter"))
    Reset(("Reset filter"))
    SortAsc(("Sort ascending"))
    SortDesc(("Sort descending"))
    ViewUsers(("View users list"))
    DeleteUser(("Delete user"))
    Stats(("View statistics"))