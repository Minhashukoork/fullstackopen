# Exercise 0.6 - New Note in Single Page App Diagram

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User types a note and clicks Save
    Note right of browser: JavaScript prevents the default form submit

    Note right of browser: JS adds the note to the list and updates the page immediately

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    Note right of server: Server saves the new note
    server-->>browser: 201 Created (JSON response)
    deactivate server

    Note right of browser: No redirect, no page reload. The page stays the same.
```
