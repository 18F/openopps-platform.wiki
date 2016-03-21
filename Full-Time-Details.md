Full-Time Details are only available to agencies that are specifically enabled in the database.  (For context, inside the federal government, Open Opportunities is deployed with a freemium model, where any federal employee can post or respond to an opportunity, but if an agency wants to run a program within their agency, they may help fund platform development and access additional features.  One of those features is full-time details)

The code checks the agency that the auth’d user has, and then in the db some fields are whitelisted to be displayed to certain agencies.

https://github.com/18F/openopps-platform/blob/dev/assets/js/backbone/apps/tasks/new/views/task_form_view.js#L77-L86

the “full time detail” `task-time-required` tag would be restricted to ‘GSA' -- there's no UI for this yet, to set up up for GSA specifically, [this script](https://github.com/18F/openopps-platform/blob/dev/tools/postgres/addGSAFullTimeDetail.js) was developed, which adds a `Full Time Detail` tag for `task-time-required` with the agency to enable (in the future, this could be a list of agencies).

```
select type,name,data from tagentity where "name"='Full Time Detail';
```

```
        type        |       name       |                                data                                 
--------------------+------------------+---------------------------------------------------------------------
 task-time-required | Full Time Detail | {"agency":{"name":"General Services Administration (GSA)","id":20}}
```