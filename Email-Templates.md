E-mail templates may be configured for the following notifications:

## General

1. Welcome email (when someone creates an account: *user.create.welcome*)
1. Email sent to the user when they request that their password be reset
(*userpasswordreset.create.token*)
1. Badge is awarded (*badge.create.owner*) -- could be for task creators or do-ers

## Task do-er emails

1. Thanks for your interest (when someone signs up for a task: *volunteer.create.thanks*)
1. Opportunity is yours! (when a task is assigned *task.update.assigned*)
1. Opportunity assigned to someone else (*volunteer.destroy.decline*)
1. Opportunity completed (*task.update.completed*)
1. Task is due soon (*task.due.soon*)
1. Task duration passed (*task.due.today*)

## Task creator

1. Draft Created (when someone creates a task and clicks 'Save as Draft' *task.update.submitted*)
1. Draft/Task Modified (when someone creates a task and clicks 'Save as Draft' *task.create.draft*)
1. Task Submitted (when someone clicks 'Submit for Review' *task.create.thanks*)
1. Task Published (admin changes to "open" state *task.update.opened*)
1. Notify Project or Task Owner when someone posts a comment or reply in the
discussion (*comment.create.owner*)
1. Notify the owner when a user volunteers for the task (*CCed on
   `volunteer.create.thanks`*)
1. Notify the owner when a volunteer is removed from a task (*CCed on
   `volunteer.destroy.decline`*)

For the full the text of the emails, see
[api/notifications](https://github.com/18F/openopps-platform/tree/dev/api/notifications).

For developer information on how to add notifications,
see [Notifications](https://github.com/18F/openopps-platform/wiki/Notifications).

## User Generated Emails
Users can generate emails by clicking a "share" button on a project, opportunity
or profile.  The text of the email is auto-filled and then the person can edit it.

- [share a task](https://github.com/18F/openopps-platform/blob/dev/assets/js/backbone/apps/tasks/show/templates/task_share_template.txt)
- [share a user profile](https://github.com/18F/openopps-platform/blob/dev/assets/js/backbone/apps/profiles/show/templates/profile_share_template.txt)
- [share a project](https://github.com/18F/openopps-platform/blob/dev/assets/js/backbone/apps/project/show/templates/project_share_template.txt)


