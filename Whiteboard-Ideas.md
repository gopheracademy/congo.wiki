# Put your whiteboard ideas here
We'll prioritize them or flesh them out more

{deployment}
It would be most simple to have a single binary deployment for both the static and dynamic bits of congo (admin + conference website)  That may not be ideal for other reasons, but a single app that serves the admin, cfp, conference website, etc, would be easiest to deploy.

# Feature Ideas

GopherCon

* [DP](https://github.com/TheDahv) - Schedule editor and API
  * Calendaring and scheduling can be hard. There are various efforts that have built companies around this ([Sched](https://sched.org/), [Time.ly](http://time.ly/))
  * Would respect sessions, tracks
  * A schedule API could a) ease building of display, b) support embeddable widgets on other sites for cross-promotion
* [DP](https://github.com/TheDahv) - Organizer Financial Dashboard
  * Tickets sold/available
  * Revenue expected/actual
  * Expense planning and receipt management (plenty of mobile scenarios to consider)
* [DP](https://github.com/TheDahv) - Document management
  * Probably a simple wrapper around Dropbox, Google Drive, etc...simplify logging in and finding documents
  * Contracts, insurance policies, press release, etc.
  
# Back-End Concerns

* [DP](https://github.com/TheDahv) - Ticketing Provider interface for swappable ticketing systems
  * The real decision here is whether to defer this abstraction until a later time and just implement for Tito for 