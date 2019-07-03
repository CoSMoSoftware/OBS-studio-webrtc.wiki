# H.264 and VP9 support in WebRTC in general, and in OBS specifically

## Situation at the end of 2018

### libwebrtc

H.264 is NOT a royalty-free codec. The burden of paying the royalties is on the one compiling the H.264 implementation, independently of whether they wrote it or not.

There is support for H.264 in the libwebrtc code base, but it is implemented using a mix of openH264 code (for the encoder), and ffmpeg code (for the decoder). Google has licenses, so when THEY compile it, they’re ok. To protect them from people “accidently” compiling H.264 in,  libwebrtc code does not compile H.264 support by default.

As we are using our own pre-compiled libwebrtc packages, and we did not want to pay H.264 license, we also did not support H.264 in OBS. Mozilla has implemented support of H.264 using OpenH264 libraries precompiled and provided by CIsco. Cisco having already reach the maximum payment for H.264 codecs, they did not mind. Mozilla never ported that option back to libwebrtc. To their defence the on-the-fly downloading and reading of the DLL was using interprocess communication which libwebrtc does not support.

On mobile, libwebrtc does not support software fallback, only hardware acceleration, no royalty is due by the ones compiling the software. We investigated whether it would be possible to limit libwebrtc to only use Hardware accelerated H.264, but it appears that there is only hardware support on mobile.

### OBS-studio

The original OBS situation with respect to H.264 royalties is, AFAWK, not clear and not documented. If the support is hardware only, there is no legal problem, as the hardware vendors pays the royalty. However, if OBS includes software encoders and If we provide pre-compiled OBS-studio binaries, which contains software H.264 (or any royalty bearing codec), we (CoSMo or anyone recompiling the code) are supposed to pay H.264 royalties.
Note that in that last case where we would be liable, there is a minimum threshold of download/usage below which one does not have to pay. We should check with MPEG-LA, the value of the threshold and account for downloads of all our projects and binaries that include H.264, which represent quite an overhead.

## Possible solutions and situation as of july 2019

- Not provide pre-compiled binaries which include H.264. Honestly, it is very difficult for users to compile it. That should be avoided. This is the solution we took for the free “community packages”.
- Use pre-compiled library with google’s H.264 support for internal testing. As long as there is no “distribution”, both the GPL clauses do not kick in, and there is no royalty due. This is perfect for development time, or evaluation. 
- Provide pre-compiled libraries with google’s H.264 support, and put in place accounting of download, hoping to stay under the threshold. We chose not to go this way.
- Use H.264 compiled by others, i.e. OpenH264 libs from Cisco. That is NOT what google does. This is much more work, and possibly maintenance if google does not let us upstream changes, but this is the right thing to do. This is what we have started working on in April 2019. We have a working prototype, being validated across the Desktop operating system, which should be integrated soon.

With CoSMo package, using libwebrtc in the code boils down to a call to the find_package API.
This year we added versioning support, so packages can check at configuration time wether they have the right package or not.

For H.264, we added support for the “COMPONENTS” keyword. One can test is the version of libwebrtc they are compiling against has H.264 support or not, and modify the UI and the app accordingly, or exhibit a human understandable error message. This is part of the added value of the CoSMo packages over manually compiled liwebrtc.

# Support for VP9.

## Status of VP9 (8bits, profile 0) in libwebrtc

VP9 support has been implemented in libwebrtc for a long time. Enabling it in OBS is basically a matter of enabling it during the negotiation with the server or service, i.e. updating the signalling implementation. We suppose that the server/service support it in the first place of course.

## Status of VP9 support in Janus

1. You can set a room’s acceptable codec list to VP9 (or add it to the list) on the server side. This is not something OBS has access to. I list it here just to be thorough.
_set `videocodec = vp9` in the configuration file_

2. You can set a room’s acceptable codec list to only VP9 on the client side at creation time. Then just publishing to the room will force the codec to be VP9 (or the O/A will fail).
_`videocodec:"vp9"` when you create a room._

3. You can set VP9 as the first codec in the codec list for a given room, at which point VP9 is the de-facto standard, and OBS/EBS will behave like in #b,

4. As long as VP9 is in the codec list, whatever its respective position in the list, You can request to use VP9 when publishing a stream. That’s the most generic and explicit way of doing things. 
passing the `videocodec: "vp9"` property in the `request: "configure"` or `request: "publish"` when publishing your stream

Note: The codec is advertised when advertising the new publisher, So that viewers know in advance which codecs are used, even before receiving the SDP offer.

## Which VP9 profile, bit depth and chroma subsampling does libwebrtc support?

Originally, chrome only supports 4:2:0 chroma subsampling, and 8bits. This corresponds to VP9 profile 0.

In m60 (decode only) and  m73 (encode/decode), which is the libwebrtc version the new OBS release will support, Google has added support for 10bits image depth, still with 4:2:0 subsampling, to enable minimum VP9 profile-2 support. It is likely to be linked to the need of Project Stadia which is widely thought to be using a custom version of VP9 (profile-2, BBR congestion control, k-SVC simulcast/layers mix for server-side bandwidth adaptation).

VP9 Profile-1 and profile-3 would require supporting two more subsampling modes: 4:2:2 and 4:4:4, as well as supporting 12bits depth across the entire code base. Note that the video frame format supports all of that already, but not the rest of the media engine. Also, most hardware implementation do not, and use 4:2:0 as a default/standard.

There is no official RoadMap for VP9 (or AV1), but according to comments in the VP9 profile 2 bug, it looks like the goal is to support HDR eventually.

* profile 0 - color depth:     8 bit, chroma subsampling: 4:2:0
* profile 1 - color depth:     8 bit, chroma subsampling: 4:2:0, 4:2:2, 4:4:4
* profile 2 - color depth: 10–12 bit, chroma subsampling: 4:2:0
* profile 3 - color depth: 10–12 bit, chroma subsampling: 4:2:0, 4:2:2, 4:4:4

Some links and references:
* M48 - [Original VP9](https://developers.google.com/web/updates/2016/01/vp9-webrtc)
* M60 - [VP9 profile-2](https://googlechrome.github.io/samples/media/vp9-codec-string.html)
* M73 - PSA explicitly cite VP9 profile 2 for WebRTC
* [Code/Patch for VP9 profile 2 support, as a way to HDR](https://bugs.chromium.org/p/webrtc/issues/detail?id=9376).

### Can Janus VideoRoom plugin support VP9 profile-2?

No.

Also, Janus Does not support **any** negotiated profile for any codec. Even if H.264 is requested with a different profile, for example, you get H.264 baseline profile..

The streaming plugin has more flexibility but it's a manual configuration process. Meetecho will probably add options to support profiles in the future, but with no timeline for now.