# Main user flow

```mermaid
sequenceDiagram
    actor u as User
    participant app as Social App
    participant db as Database
    participant c as Cache
    participant p as Payment Gateway

    activate u
    u->>+app:keys in who service is for
    app->>+db:fetches client details
    db-->>app:returns client details
    u->>app:keys in location
    app->>db:fetches vendors in proximity
    db-->>app:returns vendors in proximity
    app-->>u:shows available vendors
    u->>app:selects vendor
    app->>db:fetches vendor details + timeslots
    db-->>app:returns vendor details + timeslots
    app->>+c:fetches vendor timeslots
    c-->>app:returns vendor timeslots
    app-->>u:shows vendor details + timeslots
    u->>app:selects vendor timeslots
    app->>c:updates vendor timeslots
    c-->>-app:returns ok
    app-->>u:shows selection success
    app->>u:shows payment screen
    u->>app:makes payment
    app->>+p:sends payment details
    p-->>-app:returns success
    par update db
        app->>db:updates vendor timeslots
        db-->>-app:returns success
    and
        app-->>u:shows payment success
        app->>-u:shows homescreen
    end
    deactivate u
```