All midas notifications will be performed by a central server-side notification system. The system handles notification action triggers by passing trigger parameters to the "notify" utility function within manager.js. The manager processes the action through a series of callback relays which persist data and ultimately dispatch deliveries. Sails service strategies are executed by manager.js, as instructed in the notifications.js config file, to loosely couple business logic relating to constructing recipient audiences, making preflight delivery preparations, and routing final deliveries.

**Data Models** 

* Notification: Persists a high-level representation of the result of a user action. Notifications are addressed to a user within a particular user audience, contain metadata relating to the trigger that spawned them, and retain the initial parameter information passed into the notification function. Notifications are generated uniformly for each user within the notification audience (user-specific settings do not apply). This is to allow for better trace-ability and can potentially add flexibility in recreating deliveries should user notification settings change to become less-restrictive.

* Delivery: Persists a representation of a user delivery of arbitrary type (email, external notification, instant message, etc.). Delivery models contain a boolean flag which is updated once the delivery has been successfully dispatched.

* UserSetting: Persists a user setting which may pertain to delivery options.

**Manager.js**

The manager proceeds through a set of stages. Once a trigger is passed into the notify function, the notifications.js file is consulted to look up the triggerRoute. The triggerRoute defines the services utilized in each stage. First, a separate execution path is made for each audience defined in the triggerRoute. The audience determines a set of eventual recipients for the delivery. A Notification object is persisted for each recipient, fanning out execution paths once more from audience-specific to user-within-audience-specific. Each Notification object captures the parameters passed in to dispatch all deliveries for a given user within a given audience. The triggerRoute defines a set of delivery strategies for each notification. The handling of each of these delivery strategies branches the execution path one last time. At this point, the triggerRoute instructs the manager to perform a set of delivery preflight service functions to prepare the content required for the dispatch function that the delivery strategy is bound to. After this, a delivery model is persisted with the delivery flag set to false. The dispatch service method is then called and the delivery model updated on callback.

