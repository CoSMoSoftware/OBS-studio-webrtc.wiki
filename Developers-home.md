# Introduction

Welcome to the project.

We strongly suggest that you start with the m73-port branch which contains a lot of improvements, and remove the need to build libwebrtc against OpenSSL.

## a word on forking.

The first temptation for a new vendor is to fork the code, make it private and/or remove any sign of any other vendor. Don't.

First, you cannot legally keep it private if you distribute the result outside your organization, as the code is GPL. Then, forking means updating libwebrtc and OBS versions by yourself, or be late updating compare to the others. Finally, we have put into place a "skin" mechanism by which everyone can customised the look and feel of the final application and its installer.

That way, you can have a fully customised binary to provide to your customers, while keeping all the advantages in terms of update and maintenance of a common core.

Who cares if the class to support other vendors are present, as long as they do not appear in your binary, and you would have to keep the code open source anyway.

# Design

## Goal

The idea is to use OBS great capturer and input mixers instead of webrtc capturers, but then use webrtc for the media stack (encoder, RTP packetizer, RTCP controller),  security (DTLS-SRTP encryption), NAT traversal (ICE Transport), and Network Transport.

## Implementation 

In principle, webrtc is closer to RTMP than to HLS or MPEG-DASH, in the sense that it is not file-based, and not HTTP-based. It made sense to re-use the rtmp-service and obs-outputs core plugins to implement WebRTC support. 

However, unlike rtmp or any other protocol before, WebRTC 1.0 does not mandate any signalling protocol, or signalling transport protocol, even if the handshake itself is standardised (JSEP). Most of the vendors out there use (secure) web socket, so we have added a web socket plugin to implement signalling. We have also implemented the signalling protocol for the Janus (VideoRoom) open source server, the millicast service, and a few others. One can inspire him/herself from them when writing their own. They are used in production. They are all sharing the same media stack.

The code design of the interfaces between OBS capturer and output with libwebrtc, and how to extend the classes to add additional vendors support is detailed on a separate page.
 
# Build

## Dependencies

### libwebrtc

This project required a precompiled libwebrtc library which can be found and used using cmake "find_package" API. In other words, you need not only the pre-compiled library, public headers, definition, ..... but also a cmake script to help find_package find it.

You can either:
- use a cosmo "Community" libwebrtc package, which will be cosmo branded (included the media streams), and will allow you very quickly to validate that the project works as expected. This is what is used in the Continuous Integration scripts.
- use a commercial cosmo libwebrtc package (strongly suggested for production, and to gain time). This is what is used in the main professional builds. It does not contain anything else than what is in the open source libwebrtc, it's a convenience package (for GPL compliance).
- compile libwebrtc yourself from the source.

In that last case, in order to be compliant with find_package you can either prepare a libwebrtcConfig.cmake file, which should be located along the build artefacts, or a FindLibwebrtc.cmake module that you can keep in your repository. CoSMo packages directly provide their libwebrtcConfig.cmake, and [the following fork](https://github.com/SCG82/OBS-studio-webrtc) has a working example of a FindLibwebrtc.cmake with a manual build of webrtc.

What you do NOT want is to hardcode libwebrtc support in your project.

### Qt5

### OpenSSL

### CMake

## compilers and build toolchains

## getting the source code

## local build

### CMake

# Local Install and Test

# Continuous integration Scripts

# Packaging, remote Install and Test

## Dependencies