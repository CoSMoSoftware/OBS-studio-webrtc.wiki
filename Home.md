Welcome to the OBS-studio-webrtc wiki!

This modified version of OBS-Studio code adds the following features:
- websocket support
- libwebrtc support
- Janus VideoRoom protocol support
- integration of OBS (capturers) and all of the above to connect to a Janus Instance, inspired from the rtmp-output plugin

It's part of a bigger system with a collection of clients (native mobile, Qt, ...) and traversal features (Double Encryption, VP9, ..). This is a send-only client in that portfolio, focussed on screen and application sharing. If you are interested, contact CoSMo at www.cosmosoftware.io

A small Janus instance has been set-up for tests:
For WebSocket:         ws://janus1.cosmosoftware.io:8188 [DO NOT USE]
For Secure WebSocket: wss://janus1.cosmosoftware.io

Also, you access the web client at this following URL:
https://clientweb.cosmosoftware.io/janusweb/videoroomtest.html