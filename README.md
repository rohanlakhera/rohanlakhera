### Rohan Lakhera

Android and Kotlin Multiplatform developer. I'm most interested in the work underneath the UI: telling two faces apart, keeping a group call in sync, and making one codebase feel native on two platforms.

<p align="center">
  <a href="https://github.com/rohanlakhera/facegrid"><img src="assets/facegrid.png" width="22%" alt="FaceGrid" /></a>
  &nbsp;
  <a href="https://github.com/Dukan-Konnect/dukan-cmp-client"><img src="assets/dukankonnect.png" width="22%" alt="DukanKonnect" /></a>
  &nbsp;
  <a href="https://github.com/rohanlakhera/LinkLive"><img src="assets/linklive.png" width="22%" alt="LinkLive" /></a>
  &nbsp;
    <a href="https://github.com/rohanlakhera/Geopunch"><img src="assets/geopunch.png" width="22%" alt="GeoPunch" /></a>
</p>

#### Notes from the projects

**[FaceGrid](https://github.com/rohanlakhera/facegrid)** — Two people in the same frame can never be the same person, so the clustering forbids it. That one rule fixed most of the wrong merges. One-frame detections get dropped as camera-pan noise.

**[DukanKonnect](https://github.com/Dukan-Konnect/dukan-cmp-client)** — Shared UI is the easy half of Compose Multiplatform. Payments and push notifications aren't, so they sit behind `expect`/`actual` and call each platform's native SDK. I picked MapLibre over Google Maps because it renders the same map on both.

**[LinkLive](https://github.com/rohanlakhera/LinkLive)** — Peer-to-peer video falls apart as a call grows, since everyone uploads to everyone. LinkLive routes streams through a MediaSoup server instead, so each person uploads once, and the app handles sign-in, join requests, screen sharing and in-call chat on top.

**[GeoPunch](https://github.com/rohanlakhera/Geopunch)** — Attendance that marks itself: walk into a geofence and you're checked in, walk out and you're checked out. Each account is bound to a single device, so nobody can check in from a friend's phone.

<br>

Kotlin · Compose · Compose Multiplatform · Coroutines · Hilt · Room · Ktor · Retrofit · Spring Boot · Supabase · TensorFlow Lite

**Now:** Interning as an Android developer, while going deeper into system design and the internals of the Android Framework I use every day.

[LinkedIn](https://linkedin.com/in/rohanlakhera) · [LeetCode](https://leetcode.com/rohanlakhera) · rohanlakhera023@gmail.com
