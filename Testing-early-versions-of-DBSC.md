How to try the current status of DBSC:
- Must use Windows, Mac, or Linux. On Mac or Linux, you must enable the chrome://flags entry `enable-bound-session-credentials-software-keys-for-manual-testing`. This flag eliminates any security guarantees from DBSC, but allows for broader testing.
  - Note that the software keys enabled by `enable-bound-session-credentials-software-keys-for-manual-testing` only support ES256 
- Download a recent Chrome or build yourself. Official releases after version 134.0.6988.0 or local builds after https://chromium.googlesource.com/chromium/src.git/+/00256d047d3cd331085b09f5e4d417bc3b35681c are expected to support basic refresh flows.
- Set the chrome://flags entries `enable-standard-device-bound-session-credentials` and `enable-standard-device-bound-session-persistence`.
  - Note: starting in M135 it's recommended to set `enable-standard-device-bound-session-credentials` to "Enabled - For developers". This removes several checks that could make development harder, including: not validating Origin Trial tokens, not enforcing a refresh quota, and not checking .well-knowns for registration from subdomains.
- Go to a webpage that sets the DBSC registration headers. A test server is provided at https://drubery-dbsc-test-server.deno.dev/

If you're participating in the Origin Trial, we encourage you to check the [changelog](https://github.com/w3c/webappsec-dbsc/wiki/Chrome-Changelog) regularly for any updates to Chrome. We will aim to minimize backwards-incompatible changes, but the API is still under active development.

Debugging tips:
- Chrome is not currently fully compliant with the spec. See [here](https://issues.chromium.org/hotlists/6965438) for known deficiencies. 
- DBSC requests are not currently integrated with DevTools. They can be directly inspected via chrome://net-export
- UMA histograms can help debug DBSC. To use them:
  - Open chrome://histograms/#Net.DeviceBoundSessions and switch to Monitoring Mode
  - Leave that tab open and attempt a DBSC flow.
  - Return to that tab and see the histogram definitions [here](https://source.chromium.org/chromium/chromium/src/+/main:tools/metrics/histograms/metadata/net/histograms.xml;drc=c955b68f1825e9ec12c1ff3d123ee490bdc81c05;l=1054).

Any questions please open an issue here or email drubery@google.com.