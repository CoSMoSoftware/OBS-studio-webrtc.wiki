# H.264 support in WebRTC in general, and in OBS specifically

## Situation at the end of 2018

### libwebrtc

H.264 is NOT a royalty-free codec. The burden of paying the royalties is on the one compiling the H.264 implementation, independently of whether they wrote it or not.

There is support for H.264 in the libwebrtc code base, but it is implemented using a mix of openH264 code (for the encoder), and ffmpeg code (for the decoder). Google has licenses, so when THEY compile it, they’re ok. To protect them from people “accidently” compiling H.264 in,  libwebrtc code does not compile H.264 support by default.

As we are using our own pre-compiled libwebrtc packages, and we did not want to pay H.264 license, we also did not support H.264 in OBS. Mozilla has implemented support of H.264 using OpenH264 libraries precompiled and provided by CIsco. Cisco having already reach the maximum payment for H.264 codecs, they did not mind. Mozilla never ported that option back to libwebrtc. To their defence the on-the-fly downloading and reading of the DLL was using interprocess communication which libwebrtc does not support.

On mobile, libwebrtc does not support software fallback, only hardware acceleration, no royalty is due by the ones compiling the software. We investigated whether it would be possible to limit libwebrtc to only use Hardware accelerated H.264, but it appears that there is only hardware support on mobile.

### OBS-studio

The original OBS situation with respect to H.264 royalties is, AFAWK, not clear and not documented. If the support is hardware only, there is no legal problem, as the hardware vendors pays the royalty. However, if OBS includes software encoders and If we provide pre-compiled OBS-studio binaries, which contains software H.264 (or any royalty bearing codec), we (CoSMo or anyone recompiling the code) are supposed to pay H.264 royalties.
Note that in that last case where we would be liable, there is a minimum threshold of download/usage below which one does not have to pay. We should check with MPEG-LA, the value of the threshold and account for downloads of all our projects and binaries that include H.264, which represent quite an overhead.