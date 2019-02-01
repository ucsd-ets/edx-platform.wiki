The `caliper_tracking` app has been made completely independent such that it can be enabled by simply performing the following steps.

1. Clone the code for the `caliper_tracking` app to the path `openedx/features/`. So the final path from the root folder of Open edX code will be `openedx/features/caliper_tracking`

2. Edit the `lms.env.json` and `cms.env.json` files and add the following key/value pair to it.

```
"CUSTOM_EVENT_PROCESSORS": [
    {"ENGINE": "openedx.features.caliper_tracking.processor.CaliperProcessor"}
]
```

3. Edit the `lms.auth.json` and `cms.auth.json` files and add the following key/value pair to it.
```
"TRACKING_BACKENDS": {
    'logger': {
        'ENGINE': 'openedx.features.caliper_tracking.processor.CaliperProcessor',
        'OPTIONS': {
            'name': 'caliper'
        }
    },
}
```

4. Restart the server and your app should be installed and active!