### Feature Flags:

* **ENABLE_EMAIL_INSTEAD_ZENDESK:**

  This flag can be used to switch between zendesk support ticket creation flow or support email notification flow. 
The default value of the flag is True to send support email notifications. Anyone can set it's value false in lms.env.json file to disable email and continue with the default edX Zendesk flow.

  **Email Recipients**:
  
  SUPPORT_DESK_EMAILS variable defined in lms.env.json (lms-environment) file contain list of all receivers 
  emails.

  **Email Sender:**
  
  DEFAULT_FROM_EMAIL

* **DISABLE_REFUND_FAILURE_NOTIFICATION:**
  
  This flag can be used to disable the edX default feature of sending refund failure notification from the edx-platform side. The default value of this is True as we are sending a refund failure emails from the ecommerce instead of edx-platform to get more error details in support email.

* **AUTOMATIC_PERMANENT_ACCOUNT_VERIFICATION:**
 
  This flag can be used to automate the identity verification process. It will create permanent verification for all users that will register after enabling this flag. 
To verify all existing users following command can be used:

```
$ make lms-shell
$ ./manage.py verify_all_users
```
 
### Enviroment Variables:

* **SUPPORT_DESK_EMAILS:**
  List of emails to receive support notification.

### Commands

* **verify_all_users:**
  This command can be used to verify all existing users (automate identity verification process).