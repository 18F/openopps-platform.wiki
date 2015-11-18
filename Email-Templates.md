E-mail templates may be configured for the following notifications:

## general
1. Welcome email (when someone creates an account: *welcomeUser*)
1. Email sent to the user when they request that their password be reset (*userPasswordReset*)
1. User clicks on the ‘share’ button on 
   * user profile page (*contactUserAboutProfile*)
   * project page (*contactUserAboutProject)
   * task page (*contactUserAboutTask*)

## task do-er emails
1. Thanks for your interest (when someone signs up for a task: *taskVolunteerAdded*)
1. Opportunity is yours! (when a task is assigned *taskAssigned*)
1. Opportunity assigned to someone else (*taskVolunteerRemoved*)
1. TBD: Work completed: https://github.com/18F/midas/issues/818
1. TBD: Task duration passed: https://github.com/18F/midas/issues/820

## task creator
1. Task Created (when someone creates a task *taskCreated*)
1. Notify Project or Task Owner when someone posts a comment or reply in the discussion (*commentOwnerReply*)
1. Notify the owner when a user volunteers for the task (*CCed on taskVolunteerAdded*)
1. Notify the owner when a volunteer is removed from a task (*CCed on taskVolunteerRemoved*)

For the full the text of the emails, see [api/notifications](https://github.com/18F/openopps-platform/tree/dev/api/notifications).

For developer information on how to add notifications, see [Notifications](https://github.com/18F/openopps-platform/wiki/Notifications).
