The following is a running list of possible optimizations and technical debt.
Much of this has to do with upgrading to a new version of Sails, which now
supports associated models (joins).

As these tasks become actionable, they should be cut into issues.

## Simplify project architecture

Currently Open Opportunities has a few redundant dependencies. Consolidating these
will make set up easier and give us a chance to improve cross-platform support.

- ~~`make`, `grunt`, and `npm` can all build the project. `grunt` is required by
Sails, so lets move the `make` commands over to `npm` scripts. [in progress: #647] ~~
- ~~Require.js is slow in development since it requests each file separately.
Using Browserify would simplify the build process, speed up development, and
give us the chance to compile templates~~

## File management
- ~~file uploads are uploaded to the database. It would be more efficient to
upload these to a file directory or S3 for AWS deployments. There's also a bug
where file data blogs gets converted to JSON and gets really large when
`migrate: alter` is set~~

## Themes

- We could standardize the theme process to make more repeatable

## Emails

- ~~Open Opportunities used to support multiple emails per user. We've moved away
from this to using the `username` attribute of a user as email address, but there
are still
`UserEmail` models and a bunch of code around supporting that. We can remove all
of this to speed up user lookups~~
- ~~The notifications system is robust but overbuilt for where Open Opportunities
has gone. Setting up notifications should be as simple as possible and we can make
assumptions about a range of triggers and templates~~

## Tags

- ~~Tags apply to users, tasks, and projects. They're split into two models:
`TagEntities`, which are unique tags, and `Tags`, which are the relationship of a
TagEntity to another model. Looking up a user or task can set off a chain of tens,
even hundreds of lookups against the `TagEntity` table. This could be simplified
by using associations between tags and other models~~

## Authentication

- ~~The implementation of Passport for authentication could be simplified to take
advantage of model associations~~

## Front-end Application Autonomy

- Open Opportunities is really two distinct applications: a backend Node.js application using
the Sails framework to produce a RESTFUL API, and a client-side JavaScript
application using Backbone.js to interface with the API. These applications could
be separated into separate repositories and hosted separately. Doing so would
allow for a more scalable front-end application and allow people to make contributions
to the layout and interface without having to build the entire API application.
