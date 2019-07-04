# Introduction

Welcome to the project.

We strongly suggest that you start with the m73-port branch which contains a lot of improvements over Master (69), and remove the need to build libwebrtc against OpenSSL.

## a word on forking.

The first temptation for a new vendor is to fork the code, make it private and/or remove any sign of any other vendor. Don't.

First, you cannot legally keep it private if you distribute the result outside your organization, as the code is GPL. Then, forking means updating libwebrtc and OBS versions by yourself, or be late updating compare to the others. Finally, we have put into place a "skin" mechanism by which everyone can customise the look and feel of the final application and its installer.

That way, you can have a fully customised binary to provide to your customers, while keeping all the advantages in terms of update and maintenance of a common core.

Who cares if the class to support other vendors are present, as long as they do not appear in your binary, and you would have to keep the code open source anyway.

# [Design](https://github.com/CoSMoSoftware/OBS-studio-webrtc/wiki/Design)

# [Build](https://github.com/CoSMoSoftware/OBS-studio-webrtc/wiki/Build)

# [Local Install and Test](https://github.com/CoSMoSoftware/OBS-studio-webrtc/wiki/LocalInstallAndTest)

# [Continuous integration Scripts](https://github.com/CoSMoSoftware/OBS-studio-webrtc/wiki/CIScripts)

# [Packaging, remote Install and Test](https://github.com/CoSMoSoftware/OBS-studio-webrtc/wiki/PackageRemoteInstallAndTest)