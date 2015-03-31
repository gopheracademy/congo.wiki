## Planned Features
* Registration of attendees
* Register interest before tickets open for sale
* Send updates to groups of people (registered attendees, interested people, sponsors)
* Tracking / management of sponsors
* CFP collection, rating system that ties into a conference scheduling system
* Scheduling system

## Simplification and/or Opinionated Decisions
* Use SendGrid for email
* Prefer Go-powered third party vendors (like SendGrid, DataDog, etc)
* Postgres Database
* Dockerized deployment, with built-in support for standard 12 Factor application methodology (get config from environment, etc)


## Implemented Features