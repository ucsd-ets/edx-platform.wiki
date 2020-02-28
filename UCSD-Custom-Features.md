### Feature Flags:

* **DISABLE_REFUND_FAILURE_NOTIFICATION:**
  
  This flag can be used to disable the edX default feature of sending refund failure notification from the edx-platform side. The default value of this is True as we are sending a refund failure emails from the ecommerce instead of edx-platform to get more error details in support email.

* **AUTOMATIC_PERMANENT_ACCOUNT_VERIFICATION:**
 
  This flag can be used to automate the identity verification process. It will create permanent verification for all users that will register after enabling this flag. 
To verify all existing users following command can be used:

```
$ make lms-shell
$ ./manage.py verify_all_users
```

### Commands

* **verify_all_users:**
  This command can be used to verify all existing users (automate identity verification process).