# Exercise 0.4 - New note Tradicional App

```mermaid
sequenceDiagram
participant browser
participant server

Note over browser: User enters a new note and clicks Save

browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
activate server
Note right of server: Server saves the new note
server-->>browser: Redirect 302
deactivate server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes (automatic after 302 redirect)
activate server
server-->>browser: HTML document
deactivate server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
activate server
server-->>browser: the css file
deactivate server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
activate server
server-->>browser: the JavaScript file
deactivate server

Note right of browser: The browser starts executing the JavaScript code that fetches the JSON from the server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
activate server
server-->>browser: [{ "content": "HTML is easy", "date": "2023-1-1" }, ... ]
deactivate server

Note right of browser: The browser executes the callback function that renders the notes
```

# Exercise 0.5 - Single page app

```mermaid
sequenceDiagram
participant browser
participant server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa 
activate server
server-->>browser: HTML document
deactivate server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
activate server
server-->>browser: the css file
deactivate server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa.js
activate server
server-->>browser: the JavaScript file
deactivate server

Note right of browser: The browser starts executing the JavaScript code that fetches the JSON from the server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
activate server
server-->>browser: [{ "content": "HTML is easy", "date": "2023-1-1" }, ... ]
deactivate server

Note right of browser: The browser executes the callback function that renders the notes
```

# Exercise 0.6 - New note SPA

```mermaid
sequenceDiagram
participant browser
participant server

Note over browser: User enters a new note and clicks Save.

browser->>browser: The browser create new note  

browser->>browser: The browser adds new note to array

browser->>browser: Re-render the notes list

browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa  (JSON: content, date)
activate server
server-->>browser: 201 Created {"message":"note created"} 
deactivate server
```