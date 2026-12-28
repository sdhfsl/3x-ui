# Tsubasa inbound demonstration (3x-ui PR #7892)

Recorded from actual panel build dc01b78c in an isolated Linux VM using Tsubasa v313.43. English UI; example.test identifiers and randomly generated disposable test credentials only. The VM has been stopped.

The recording demonstrates opening Inbounds, selecting Tsubasa, creating the inbound and one client, and viewing the raw subscription and per-client share link.

The raw subscription endpoint returned HTTP 200 and decoded to a tsubasa:// link. The inbound summary API separately reported enabled=true, tsubasaAvailable=true, tsubasaRunning=true. The default list view initially labels the runtime status Unknown; the recording does not claim that this label proves a running tunnel or that a third-party client connected.
