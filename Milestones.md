# Milestones
We will implement a library based on GStreamer and a client that uses this library which can discover peers over a link-local network, connect to them, and exchange video and/or audio streams. Multiple simultaneous connections to peers will be supported.

The GStreamer pipelines will be tuned for minimal latency as far as possible. The architecture of the library and the network protocols will be designed for performance and portability to other operating systems (OS X, Windows, Android, iOS).

Both the library and the Linux GUI client will use the GNU Autotools build system (which is the standard build system on Linux systems).

Progress will be divided in milestones, each of which corresponds to a major feature of the implementation.

# Milestone 1: Foundation library
The foundation of the library will be laid; a basic GLib library consisting of a GStreamer pipeline that does capture using the local audio/video capturing hardware (microphone, webcam) with placeholder API for further features.

# Milestone 2: Peer communication
The library will gain the ability to send and receive audio/video data using RTP over UDP to/from a pre-specified list of peers. The video formats supported will be JPEG, keyframe-only H.264, and raw uncompressed video (“null codec”). The audio format supported will be Opus.
An effort will be made to enable Linux-specific audio echo cancellation using the echo-cancellation feature available as part of the PulseAudio sound server (which is the default sound server on Linux systems), if available.
Statistics regarding packet loss and sender/receiver RTCP reports will be exposed by the library for use by client implementations.

# Milestone 3: Peer discovery and communication
Using something similar to zeroconf, each peer will be able to broadcast and find available peers on the link-local network. A peer will be able to request a connection with another peer, which if allowed, will result in N-way connection between the two peers and all other peers in the current conference.
The network protocol used for discovery will be implemented keeping in mind future extension to peer discovery via other mechanisms such as a directory server, NAT and Firewall traversal, etc.
Milestone 4: Linux GUI client
A GUI client application will be created which will demonstrate the peer discovery and video conferencing features implemented in the library. The features implemented by further milestones will be added to this client as part of each milestone.

# Milestone 5: Dynamic bitrate management and failure modes
The library will assume that each peer has enough CPU power and the local network has sufficient bandwidth to handle video transmitted by N peers to each other without intermediary mixing servers. Nevertheless, the library will expose controls to allow tuning of the quality and format of video it is outputting which can be used by clients to dynamically alter the bitrate of videos based on available resources (CPU, network bandwidth, etc). The library will also expose the ability to turn off receiving video from each peer and to turn off broadcasting of video.
The GUI client will implement dynamic degradation of the video sent/received based on the packet loss and RTCP statistics exposed by the library, and in the extreme case will completely drop video, and then the connection itself.

# Milestone 6: Test infrastructure
A minimal set of basic automated tests to test some of the functionality of the library will be implemented. These tests shall be included with the source code of the library itself. These unit tests will primarily serve as an example for adding more unit tests later. Testing real-time communication properly is very challenging and requires more involved setups which are out of scope for this project.