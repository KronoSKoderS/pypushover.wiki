# User/Group Verification

You can use `py_pushover` to verify if a group key or user key is valid.  

## Methods:

* `validate_group`: Validates the group key.  Returns a `True` if valid, `False` if invalid.
* `validate_user`: Validates the user key.  Returns a `True` if valid, `False` if invalid.

## Basic Flow

1. Create an object with the `PushManager` class:

        pm = py_po.PushManager(<app_token>)

2. Validate the group/user

        pm.validate_group(<group_token>)
        pm.validate_user(<user_token>)

