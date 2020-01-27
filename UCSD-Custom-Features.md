### Custom Feature Flags:

* **ENABLE_EMAIL_INSTEAD_ZENDESK:**
  Use this flag to switch between zendesk support ticket creation flow or support email notification flow. 
  The default value of the flag is True to send support email notifications. Anyone 
  can set it's value false in lms.env.json file to disable email and continue with the default edX Zendesk flow.

  Email Recipients:
  SUPPORT_DESK_EMAILS variable defined in lms.env.json (lms-environment) file contain list of all receivers 
  emails.

  Email Sender:
  DEFAULT_FROM_EMAIL

* **DISABLE_REFUND_FAILURE_NOTIFICATION:**
  Use this flag to disable the edX default feature of sending refund failure notification form the edx-platform 
  side. 
  We need this flag to be True by default as we are sending a refund failure emails from the ecommerce site 
  instead of edx-platform to get more error details in support email.

* **AUTOMATIC_PERMANENT_ACCOUNT_VERIFICATION:**


### Custom Enviroment Variables:

* **SUPPORT_DESK_EMAILS:**
  List of emails to receive support notification from the edx-platform side.

