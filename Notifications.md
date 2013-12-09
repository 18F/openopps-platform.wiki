All midas notifications will be handled by a central server-side notification system. The system will consist of event relays between "builder" objects, each tackling the persistence of data models required by the process. 

**Data Models**: (image forthcoming)

* ActionTrigger: Persists a write-only representation of a date-stamped site activity. These are triggered by user actions, either directly or incidentally, or by application events and crons. ActionTriggers in turn trigger the creation of associated Notifications. It is necessary to log these activities to recreate the process chain that initiated or failed to initiate notifications as intended.

* ActionTriggerNotification: Persists a relation between ActionTriggers and Notifications. Right now, the association will be one(ActionTrigger)-to-many(Notification). This was designed as a many-to-many association to accommodate dynamic, multi-action notifications to be delivered on a scheduled date (digests are a good example).

* Notification: Persists a flexible, user-directed communication as a product of site/user action. Notifications are addressed to exactly one user and are generated uniformly (user-specific settings do not apply) configured by global definition. This is to allow for flexibility in recreating deliveries should user notification settings change to become less-restrictive.

* Delivery: Persists a representation of a time-sensitive user delivery of arbitrary type (email, external notification, instant message, etc.). 

**Builders**
Builders function broadly as in-memory node module exports (should suffice to exist as a singleton or take up as small of a memory footprint as possible). Builders are node emitters responsible for listening/responding to triggers and ensuring that each data model is properly persisted through until delivery execution.

**Delivery Manager**
Deliveries will be managed in-memory with a Delivery Manager responsible for issuing deliveries, wiring up the appropriate vehicle for each delivery, and maintaining the integrity of in-memory deliveries.

**Tentative Workflow Idea**


   * application/user activity triggers specific Action Trigger Initiation events on Action Trigger Builder

   * Action Trigger Builder responds

      * these are singletons or a singleton with factory functions corresponding to different Action Trigger Initiation events
      * ATBs listen for Action Trigger Initiation events and respond with appropriate Action Trigger Factory functions
      * Action Trigger Factory function instantiates and persists an ActionTrigger model
      * ActionTrigger model save callback function instantiates a temporary ActionTrigger listener for the corresponding new model. This listener will respond to an Action Trigger Notified event by setting the ActionTrigger model’s isProcessed flag and persisting, triggering an Action Trigger Completion event, and destroying itself.
      * ActionTrigger model save callback function triggers an Action Trigger Pending event on Notification Builder

   * Notification Builder responds

      * these are singletons or a singleton with factory functions corresponding to different Action Trigger Pending events
      * NBs listen for Action Trigger Pending events and respond with appropriate Notification Factory functions
      * Notification Factory functions instantiate and persist any number of Notification models, depending upon the information passed in
      * Notification model save callback functions instantiate temporary Notification listeners for the corresponding new model. This listener will respond to 2 events:

         * a Notification Linked event is triggered once a corresponding ActionTrigger_Notification model has been persisted. Once all related ActionTrigger_Notification models have been associated and persisted and all expected Notification Linked events have been triggered on this listener (accomplished with async library), this listener sets the Notification model’s isLinkedToTrigger flag to true.
         * a Notification Dispatched event is triggered once a corresponding Delivery has been persisted for this Notification. Once all related Delivery models have been persisted and all expected Notification Dispatched events have been triggered on this listener (accomplished with async library), this listener sets the Notification model’s isProcessed flag to true.

      * once all associated Notification Linked and Notification Dispatched events have been triggered, a Notification Completion event is triggered and the listener destroys itself 
      * Notification model save callback functions instantiate and persist ActionTrigger_Notification models for each callback, linking that model to the corresponding ActionTrigger
      * Notification model save callback functions trigger Notification Pending event on Delivery Builder
      * (Notifications each point to exactly one user as the notified user)
      * (Notifications are generated without regard for global or user notification delivery configurations. Notifications are generated with the intention of achieving maximum generality)


      * ActionTrigger_Notification model save callbacks instantiate temporary Notification listeners for the corresponding new model. This listener will respond to a Notification Notified event by setting the Notification model’s isProcessed flag and persisting.
      * once all ActionTrigger_Notification model save callbacks have been executed (accomplished with async library), an Action Trigger Notified event is triggered on the corresponding ActionTrigger listener


   * Delivery Builder responds

      * these are singletons or a singleton with factory functions corresponding to different Notification Pending events
      * DBs listen for Notification Pending events and respond with appropriate Delivery Factory functions
      * Delivery Factory functions instantiate and persist any number of Delivery models, depending on the information passed in
      * the information passed in to these DF functions is used to consult global setting and user settings pertaining to the defined delivery options for the given notification. The outcome of these consultations determines the nature of the Delivery models instantiated and persisted
      * Delivery model save callback functions instantiate a temporary Delivery listener for the corresponding new model. This listener will respond to a Delivery Delivered event

   * Delivery Builders or Builder are/is singletons or a singleton with factory functions 
(Last portion of process TBD)