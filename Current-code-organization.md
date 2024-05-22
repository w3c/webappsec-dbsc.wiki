# Chromium code

## Crypto
The code that interfaces directly with the TPM lives [in crypto/](https://source.chromium.org/chromium/chromium/src/+/main:crypto/unexportable_key.h). There is code for Win HW TPM, Win VBS and Mac secure enclave.

## Unexportable keys
There is [a component components/unexportable_keys](https://source.chromium.org/chromium/chromium/src/+/main:components/unexportable_keys/) for handling the keys. The goal here is to prioritize multiple users of the TPM, and to make it easier to work with the slow functions using async callbacks.

## Net code
The part of the code interfacing with the network code can be found [in net/device_bound_sessions.](https://source.chromium.org/chromium/chromium/src/+/main:net/device_bound_sessions/)

## Google prototype
There is a currently a Google prototype to prove the concept and see how well it works on a large scale. This is currently fully deployed to all Chrome users, and the code [lives in chrome/browser/signin.](https://source.chromium.org/chromium/chromium/src/+/main:chrome/browser/signin/bound_session_credentials/)