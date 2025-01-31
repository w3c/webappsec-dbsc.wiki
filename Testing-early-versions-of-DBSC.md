How to try the current status of DBSC:
- Must use Windows, Mac, or Linux. On Mac or Linux, you must enable the chrome://flags entry enable-bound-session-credentials-software-keys-for-manual-testing. This flag eliminates any security from DBSC, but allows for broader testing. 
- Download a recent Chrome or build yourself. Official releases after version 134.0.6988.0 or local builds after https://chromium.googlesource.com/chromium/src.git/+/00256d047d3cd331085b09f5e4d417bc3b35681c are expected to support basic refresh flows.
- Set the chrome://flags entries enable-standard-device-bound-session-credentials and enable-standard-device-bound-session-persistence.
- Go to a webpage that sets the DBSC registration headers. A test server is provided at https://dbsc-prototype-server.glitch.me/

Any questions please open an issue here or email drubery@google.com.