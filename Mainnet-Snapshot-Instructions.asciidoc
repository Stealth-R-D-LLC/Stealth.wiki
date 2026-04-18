This page has instructions for using a snapshot with the **Stealth** mainnet daemon.
Below these instructions is specific information about the snapshot file itself.

== Summary

* **direct download**: https://tinyurl.com/stealthsnapshot
* **size**: 10.09 GB
* **height**: 33,308,800
* **block time**: Sat Apr  4 05:58:47 2026 UTC

== Instructions

1. Ensure your **Stealth** source directory is up to date, for example do one of the following:
    *  `git clone https://github.com/Stealth-R-D-LLC/Stealth.git`
    *  `cd Stealth && git pull origin master`
3. Make the newest `StealthCoind` (see https://github.com/Stealth-R-D-LLC/Stealth/wiki/Mainnet-Bootstrap-Instructions[the installation guide]):
    *  `cd Stealth && mkdir build && cd build && cmake .. && make`
4. Install the daemon (optional, default is `/usr/local/bin`):
    * `make install`
5. Stop the daemon (assuming we are in the `build` directory):
    * `./StealthCoind stop`
7. Use the `download-stealth-snapshot` utility (created in the `build` directory) to download, verify, and unpack the snapshot.
    * `./download-stealth-snapshot`
9. Start the daemon
    * `./StealthCoind`

**Once `StealthCoind` is running, it may take one or two hours to catch up with the network.**

You can check the progress by tailing the log file:

[source,bash]
----
tail -20 "${HOME}/.StealthCoin/debug.log
----

== Latest Snapshot Info

* **size**: 10.09 GB
* **height**: 33,308,800
* **block time**: Sat Apr  4 05:58:47 2026 UTC
* **block hash**: `02470925603249a64b78e3203ab697c6328bc939fcf387bfa602fd937c547f91`
* **md5**: `567988ecfa508b69fcf7af122f70246c`
* **sha256**: `3c9a68f061f3a459e914d53f4ccbf8ce4d43ece32b910cb3acc6328ca7ec6581`

== Manual Download Permalinks

* Snapshot 7z archive: https://tinyurl.com/stealthsnapshot
* Signature file: https://tinyurl.com/stealthsnapshotsig
* README: https://tinyurl.com/stealthsnapshotreadme