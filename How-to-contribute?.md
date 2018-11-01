# Installation
For installation purposes, follow [dev setup](https://github.com/ucsd-ets/edx-platform/wiki/Dev-Setup).

* Add `private.py` in `lms/envs/private.py` and `cms/envs/private.py`. Add following content to `private.py`:

```
from .common import EVENT_TRACKING_BACKENDS
EVENT_TRACKING_BACKENDS['tracking_logs']['OPTIONS']['processors'].append(
    {'ENGINE': 'openedx.features.caliper_tracking.processor.CaliperProcessor'}
)
```

* Add your specific settings in above file.

# Branching
For each task create separate branch. Use following naming convention for your branches.
* `<yourname>/<task_id>/<short_description_of_branch>`
* e.g tasawer/edx-bookmark-accessed-event

# Commit Message
Try to add a self explanatory commit message. e.g `add transformer for bookmark accessed event`, `fix missing fields in bookmark event`

# Pull Requests
* Add title to branch corresponding to commit message.
* Link Trello card in the description of the PR.
* Ask for review.
* Squash and rebase your branch before merging.
* Delete your branch from Github after merging.

# Specific to Event Transformers
* add related file if does not exists at `openedx/features/caliper_tracking/transformers/<events_type>_transformers.py`
* add related method in above file
* add mapping of your event method in `openedx/features/caliper_tracking/caliper_config.py`

# Docstring Convention:
### Module level:
```
"""
This module contains transformers for something.
"""
```
### Function Level:
```
"""
The server emits an specific event when this thing happens.

:param current_event: default log from edx
:param caliper_event: log containing both basic and default attribute
:return: final created log
"""
```

  
# Note
Never commit in a `master` branch.
