Much of the midas platform is organized around tags.  Tags can be used to store data that is not freeform, and may be used to facet data objects within the application.  For example, tags used for location can be used to query all people by a specific location, or tags used for skills can query projects that require a certain skill.

Tags are designed to be very flexible.  They are (mostly) managed by the frontend backbone applications.  The backend sailsjs application simply treats tags as `(id, type, name)` tuples and does not apply any special validation to them.

# Tag Models

Tags are organized as follows:

## TagEntity

Entities are the actual values of the tags that will later be associated with a user, project, or task (opportunity).  They are structured as follows:

```javascript
{
    id: 'INTEGER',  // set automatically by midas on create
    type: 'STRING', // the category of the type, such as 'skill'
    name: 'STRING'  // the name of this particular tag, such as 'node.js'
}
```

Within the UI, `TagEntity` objects can only be created through the _new tag_ backbone application in `assets/js/backbone/apps/tag/new`.

There is no `TagEntity` controller endpoint, instead all requests to create a new tag entity go through the `api/TagController`

Application admins have api access to `TagController` for the purpose of an admin panel.

## Tag

The `Tag` object associates users, projects, and tasks with a TagEntity.  They are structured as follows:

```javascript
{
    id: 'INTEGER',        // the id of this tag association, generated automatically
    projectId: 'INTEGER', // the id of the project associated with this tag
    taskId: 'INTEGER',    // the id of the task associated with this tag
    userId: 'INTEGER',    // the id of the user associated with this tag
    tagId: 'INTEGER'      // the id of the tag entity of interest
}
```

Each `Tag` object provides the mapping for the other object in the application.

**Note**: Only _one_ of `projectId`, `taskId`, or `userId` should be specified.  Specifying multiple ids in a single `Tag` object has unknown behavior.  The backend application attempts to prevent multiple ids from being specified, but diligence is encouraged.

The `api/tag` endpoint provides the standard `GET/POST/PUT/DELETE` operations.

### Example 1: Create a tag

Add a tag to project.

Let's say there's a `TagEntity`:

```javascript
{
    id: 5,
    type: 'skill',
    name: 'node.js'
}
```

And a project with id `8`.  To create a tag for that project, perform a `POST` operation to `api/tag` with the following data:

```javascript
{
    tagId: 5,
    projectId: 8
}
```

You'll receive a response back that looks something like this:

```javascript
{
    id: 37,
    tagId: 5,
    projectId: 8,
    createdAt: "2013-12-12T17:25:51.000Z",
    updatedAt: "2013-12-12T17:25:51.000Z",
    deletedAt: null
}
```

You've created a new tag for project `8` with tag `5`.

### Example 2: Delete a tag

Make an http call, authenticated as an owner of the project:

    DELETE /api/tag/37

Upon successful deletion, you'll receive the same object back that you deleted (the `Tag` object) as confirmation.

### Example 3: Create a tag for a user

The backend api knows that if no `projectId` or `taskId` is specified, then the tag should be associated with the currently logged in user.  In this case, you can `POST` simply:

```javascript
{
    tagId: 5
}
```

and the result will be:

```javascript
{
    id: 37,
    tagId: 5,
    userId: 98,
    createdAt: "2013-12-12T17:25:51.000Z",
    updatedAt: "2013-12-12T17:25:51.000Z",
    deletedAt: null
}
```

where `98` is the `userId` of the currently logged in user.

### Storage in the Database

It helps to see how this is stored in the database. One way to do so is with the ```psql``` command line tool. Remember that PostgreSQL by default converts column names to lower case, which doesn't play well with the Midas schema, so put column names in quotes.

```
select type, name from tag, tagentity 
where tag."tagId" = tagentity.id 
and tag."userId" = 6 
and tag."deletedAt" is null;

   type   |          name
----------+------------------------
 skill    | Finance
 skill    | Accounting
 location | Menlo Park, California
 agency   | OSTP
```