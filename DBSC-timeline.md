# Estimated timeline
This is an estimated timeline for informational purposes. It can change at any point for many different reasons, we will try to update here when we know about changes but may not always be able to do so.

## End goal
The end goal is to have an origin trial in Chrome by the end of 2024. We will attempt to implement DBSC behind a flag that user can turn on if wanted to get access to early functionality.

## Milestones

These milestones are behind a flag called #enable-standard-device-bound-session-credentials. It can be enabled in chrome://flags/.

### Chrome 126
Registration working behind a flag. DBSC header detected, and signed registration request sent to websites.

### Chrome 127
1p refresh prototype

### Chrome 129
3p refresh prototype, requests held while refreshing.

### Chrome 130
Persistence prototype, background refreshes.

### Chrome 131
Dev tools support. Origin trial support.

### Chrome 132
Fix issues from 131.
