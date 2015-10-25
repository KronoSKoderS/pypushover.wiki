# Emergency Priority Notifications, Receipts and Callbacks

When sending notifications using an "Emergency" Priority, [receipts](https://pushover.net/api#receipt) can be used to track the status of that notification.  

Callback URLS can be used instead of polling periodically the Pushover API.  Once a Notification is acknowledged, the callback URL is accessed from the Pushover servers.  See the official API documentation for more information. 

## Methods

* `check_receipt` - 
* `cancel_retries` - 

### `check_receipt`

Checks the receipt of an emergency priority notification.  Returns `True` if acknowledges; `False` if unacknowledged.  

Inputs:
-------
* receipt (string) [optional] - the receipt of the Emergency Priority.  If no receipt if provided, then the latest sent notification is used.  If no receipt is found, and error occurs.  

### `cancel_retries`

Cancels any further retries to notify the user of the emergency priority notification. 
Inputs:
-------
* receipt (string) [optional] - the receipt of the Emergency Priority.  If no receipt if provided, then the latest sent notification is used.  If no receipt is found, and error occurs.  

## Addl Parameters to `push_message`

* `retry` - How often (in seconds) the Pushover servers will retry the notification to the user.  Must be a minimum of 30 seconds.  
* `expire` - How many seconds your notification will continue to be retried.  Must be a minimum of 30 and a maximum of 3600.

## Basic Overflow

1. Create an object from the `PushManager` class:

        pm = py_po.PushManager(<app_token>, <user_key>)

2. Push an Emergency Priority Message to user using the `push_message` method and save the receipt:

        rec = pm.push_message('Warning!', priority=py_po.Priorities.Emergency, retry=30, expire=3600)

3. Confirm that the message has been acknowledged:

        import time
        time_waiting = 0
        while time_waiting > 3600:
            time.sleep(30)
            time_waiting += 30
            if pm.check_reciept(rec):
               break
        else:
           raise SystemError("receipt checking timed out")

## Cancelling Retries

If you want to cancel retries to a user, simply use the `cancel_retries` method:
  
    pm.cancel_retries(rec)