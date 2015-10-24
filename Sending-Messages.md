# Sending a Message

Sending messages can be done using the `send_message` method of the `PushManager` class.  There are API [restrictions](https://pushover.net/api#limits) that are required by Pushover but are NOT handled by `py_pushover`. It is intended that the user will maintain all of these requirements. 

The `PushManager` requires an app_token for the `send_message` method to work. 

## Basic Flow

1. Create an object of the `PushManager` class:

    `pm = py_po.PushManager(<app_token>, <group/user key>)`

2. Call the `push_message` method:

    `pm.push_message('Message Body')`

## Supported Add'l Parameters
* `client` (string): user or group id to send the message to
* `title` (string): your message's title, otherwise your app's name is used
* `device` (string): your user's device name to send the message directly to that device 
* `device` (list of strings): your user's devices names to send the message directly to that device
* `url` (string): a supplementary URL to show with your message
* `url_title` (string): a title for your supplementary URL, otherwise just the URL is shown
* `priority` (string): message priority (Use the `Priorities` constants to select)
* `retry` (string): how often (in seconds) the Pushover servers will retry the notification to the user (required only with priority level of Emergency)
* `expire` (string): how many seconds your notification will continue to be retried (required only with priority level of Emergency)
* `timestamp` (string): a Unix timestamp of your message's date and time to display to the user
* `sound` (string): the name of the sound to override the user's default sound choice (Use the `Sounds` constants to select)