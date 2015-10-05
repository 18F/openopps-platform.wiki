## Community
Here are some recommendations for a new community deploying the platform:

* Modify the footer to have an link to Google Group or support email
* Creating a successful community is not just deploying software.  For more detail on how government agencies are doing this, see: [Starter Kit for Creating a New Agile Workforce Initiative](https://pages.18f.gov/govconnect/)
* Consider adapting guidance for your own community.  Best way to do this is to get a group of people together who are interested in posting opportunities and participating -- could even be the first "open opportunities" you post on the platform:
  * [10 tips for creating the perfect task](http://www.digitalgov.gov/resources/open-opportunities-task-creator-toolkit/10-tips-for-creating-the-perfect-open-opportunity-task/)
  * [Task Creator Toolkit](http://www.digitalgov.gov/resources/open-opportunities-task-creator-toolkit/)
  * [Prompts for Task Creators](http://www.digitalgov.gov/resources/open-opportunities-task-creator-toolkit/prompts-for-task-creators/)


## Technical Details

* recommend turning off "Workgroups" (which under the hood is called "project") in `assets/js/backbone/config/ui.json`

```
"project": {
    "show": false
  }
```

* turn off LinkedIn (they changed their ToS and don't support our usecase anymore)

in `config/email.js`
* make sure you have outgoing emails configured - we use mandrill for this
* consider: adminstrator cc/bcc  (notificationsCC and notificationsBCC)


