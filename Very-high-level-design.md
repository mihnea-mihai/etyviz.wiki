```mermaid
flowchart 
    wkt[Wiktextract dump]
    db[(Words and links)]
    ui[Website]
    wkt -->|etyviz-writer| db
    db <-->|etyviz-reader| ui
```