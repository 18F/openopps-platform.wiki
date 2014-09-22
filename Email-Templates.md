E-mail templates may be configured for the following notifications (as of 9/22):

1. Notify Project or Task Owner when someone posts a comment or reply in the discussion (*commentOwnerReply*)
1. Notify the "parent" of a comment when someone posts a reply 
   (e.g., Joe replied to Matt, Matt gets notified) (*commentParentReply*)
1. Notify the owner when a user volunteers for the task (*taskVolunteerAddedOwnerReply*)
1. Email sent to the user when they request that their password be reset (*userPasswordReset*)
1. User clicks on the ‘share’ button on 
   * user profile page (*contactUserAboutProfile*)
   * project page (*contactUserAboutProject)
   * task page (*contactUserAboutTask*)

The templates may be found in the source code at [assets/email/templates](https://github.com/18F/midas/tree/devel/assets/email/templates)

Below were the initially proposed designs:
![calltoactiontemplates 2](https://cloud.githubusercontent.com/assets/5484339/2627884/b207d7fa-be16-11e3-9e61-09cfc1e1820d.png)
_________________________________________________________

A first draft of e-mail templates (2/28). A third template, "Survey," will be completed once I know whether the survey itself is embedded in the e-mail.

![emailtemplate_2-28](https://f.cloud.github.com/assets/5484339/2300025/cd786aba-a0dc-11e3-94ca-971a1613719c.png)