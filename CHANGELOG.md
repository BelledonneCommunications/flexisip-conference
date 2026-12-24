# Change Log

All notable changes to this project will be documented in this file.

Group changes to describe their impact on the project, as follows:

| **Group name** | **Description**                                                             |
|----------------|-----------------------------------------------------------------------------|
| Added          | New features                                                                |
| Changed        | Changes in existing functionality                                           |
| Deprecated     | Once-stable features removed in upcoming releases                           |
| Removed        | Deprecated features removed in this release                                 |
| Fixed          | Any bug fixes                                                               |
| Security       | To invite users to upgrade in case of vulnerabilities                       |
| Known Issues   | Issues whose fix has not been tested and cannot be included in this release |

## [1.1.0] - Alpha
- **SDK version:** 5.6-alpha

### [Added]
- Add parameter `supported-audio-codecs` to set the list of supported audio codecs for audio/video conferences. If
  `audio-engine-mode` is set to `sfu`, then only the first codec will be used.
- Add parameter `supported-video-codec` to set the supported video codec for video conferences.
- Add parameter `max-participants-per-chatroom` to limit the number of participants per chatroom.
- Add parameter `chatroom-address-unification` to enable the chatroom address unification process at startup.
- Add parameter `database-migration-on-startup` to enable the database migration process at startup.
- Add parameter `handled-chatroom-category` to specify which type of chatroom the server will handle.
- Add parameter `conference-invite-new-devices` to set whether the server automatically sends a SIP INVITE to any
  participant device that is scheduled for joining a chatroom. If disabled, it is up to the participant devices to join
  the chatroom by themselves (feature available in linphone-sdk based clients starting with version 5.6). Using this
  (disabled) mode drastically reduces startup duration of the server.
- Add startup option "--check-database" to verify if the database schema needs to be upgraded.
- Add startup option "--upgrade-database" to manually upgrade the database schema.
- **Packaging:** Support for Rocky Linux 10.

### [Fixed]
- Call logs are disabled to avoid memory accumulation
- Reduced excessive shutdown times when the server uses external registration subscriptions for chatroom participants
  from external SIP domains. This was caused by an optimization issue.

## [1.0.4] - Hotfix
- **SDK version:** 5.5.43

### [Added]
- Parameter `enable-network-state-monitoring` to enable the server to be notified of addition and removal of network
  interfaces.

## [1.0.3] - 2026-12-21
- **SDK version:** 5.5.43

### [Fixed]
- Frequent crashes happening when the 200Ok NOTIFY response comes in after a chatroom is deleted.

## [1.0.2] - 2026-10-29
- **SDK version:** 5.5.23

### [Fixed]
- The conference subject can only be changed by a participant with the administrator role.
- A call no longer enters the 'PausedByRemote' state when the participant is leaving the conference.

## [1.0.1] - 2026-07-30
- **SDK version:** 5.5.7

### [Security]
- An authenticated XXE injection allowed a user to read arbitrary files from the server filesystem via a crafted XML body.
  See [GHSA-9vqh-gj4f-3mhc](https://github.com/BelledonneCommunications/flexisip/security/advisories/GHSA-9vqh-gj4f-3mhc).
- **SDK (bZRTP):** A heap buffer overflow in bZRTP during the reassembly of fragmented ZRTP packets could have led to a
  crash or potentially remote code execution.
  See [GHSA-7gjm-4676-rhrj](https://github.com/BelledonneCommunications/linphone-sdk/security/advisories/GHSA-7gjm-4676-rhrj).

## [1.0.0] - 2026-07-07
The following changes are made in comparison to the conference server released in Flexisip 2.5.1.

A [migration guide](https://wiki.linphone.org/xwiki/wiki/public/view/Flexisip/HOWTOs/Flexisip%202.5%20to%202.6%20migration%20guide/)
is available in our wiki to facilitate the transition from **Flexisip 2.5** and older to **Flexisip-conference 1.0**.
- **SDK version:** 5.5-beta

### [Added]
- Add the 'no-rtp-timeout' parameter that allows to set the delay before the call is automatically hung up because no
  RTP data is received.
- Add parameter 'cleanup-expired-conferences' to enable periodic removal of expired conferences.
- Add parameter 'conferences-availability-before-start' to set how long before the start time of a conference it is
  possible to join it.
- Add parameter 'conferences-expiry-time' to set how long after the end of a conference it is still possible to join it.
- Add support for end-to-end conference encryption by installing the EKT server plugin. For customers under a
  proprietary license, this functionality is under a specific license.
- **Build:**
    - Add support for C++20.
    - Add support for Ubuntu 26.04.
- **Global:** Parameter `global/watchdog-notify-interval` set the interval between notifications of a flexisip service
    to the watchdog of SystemD.
- **Command line:**
    - Option `--disable-stdout` in command line to not display the log in standard output.
    - Option `--remove-deprecated` in command line. When dumping the configuration, all deprecated parameters will be 
      removed even if they have a value explicitly set.

### [Changed]
- **Service:** The Flexisip services are now managed and started directly by SystemD. Service behavior is configured in
    the SystemD unit files. By default, a service notifies SystemD once startup is complete (using `Type=notify`). The
    service's main loop periodically notifies the SystemD watchdog to confirm that the process is alive and not blocked.
    The watchdog timeout can be enabled by configuring `WatchdogSec` in the service's unit file, while the main loop
    notification interval is set via the global parameter `watchdog-notify-interval`. Flexisip now uses
    `Restart=on-failure` in its SystemD service units. This ensures that if a service crashes, exits with a non-zero
    status or fails to notify the watchdog before the timeout, SystemD automatically restarts it.

### [Deprecated]
- **Global:** Parameter `global/auto-respawn` no longer has any effect.

### [Fixed]
- **Redis client:**
    - Wait 1 second before retrying to connect when the connection to the server fails instead of retrying immediately.

### [Removed]
- Parameter `conference-server/conference-factory-uri` (deprecated in Flexisip 2.1.0)
- Parameter `conference-server/enable-one-to-one-chat-room` (deprecated in Flexisip 2.2.0)
- **Configuration:** Parameters of type `StringList` can no longer be declared using the character `','` to separate
  each element.
- **Debian 11:** Support discontinued, as distribution will reach its end-of-life (2026-08-31).
- **Ubuntu 22.04:** Support discontinued
- **Global:**
    - Option `--daemon` in flexisip services start command
    - Parameter `global/tls-certificates-dir` (deprecated in Flexisip 2.2.0)
    - `tls-certificates-dir` was removed from transports parameters (deprecated in 2.2.0)
- **Registrar:** 
    - Unused `ctdumper` and `serializer` tools.
    - MSGPACK feature (deprecated in Flexisip 2.4.0).
- **All servers:** The launcher and watchdog processus are replaced by the SystemD startup with `Type=notify` and its watchdog.
- **Command line:** Option `--server` in command line since the only choice is `conference`.
