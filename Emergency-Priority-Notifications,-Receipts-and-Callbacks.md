# Emergency Priority Notifications, Receipts and Callbacks

When sending notifications using an "Emergency" Priority, [receipts](https://pushover.net/api#receipt) can be used to track the status of that notification.  

Callback URLS can be used instead of polling periodically the Pushover API.  Once a Notification is acknowledged, the callback URL is accessed from the Pushover servers.  See the official API documentation for more information. 

## Methods

* `check_receipt` - Checks the receipt of an emergency priority notification.  Returns `True` if acknowledges; `False` if unacknowledged.  
* `cancel_retries` - Cancels any further retries to notify the user of the emergency priority notification. 

## Addl Parameters to `push_message`

* `retry` - How often (in seconds) the Pushover servers will retry the notification to the user.  Must be a minimum of 30 seconds.  
* `expire` - The 

## Basic Overflow