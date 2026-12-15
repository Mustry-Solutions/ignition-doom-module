# Security policy

## Supported versions

Only the latest release gets security fixes. The latest release is listed on
the [releases page](https://github.com/Mustry-Solutions/ignition-doom-module/releases/latest).

## Reporting a vulnerability

Do not open a public issue. Report it privately through GitHub:
[report a vulnerability](https://github.com/Mustry-Solutions/ignition-doom-module/security/advisories/new).

Examples of what to report: a session that can read or overwrite another
user's save games or telemetry; a way into the deathmatch relay or the WAD
route without a ticket; a request that reads files outside the module's
data folders; anything else in the module that affects the gateway; a
problem with the release signatures or artifacts.

Please include:

* the Mustry Doom version (Gateway, Config, Modules) and the Ignition
  version;
* the steps to reproduce it, with a small, hand-written example view or
  project if one is needed (no customer data);
* what an attacker can do with it.

## What to expect

We aim to acknowledge your report within a few working days. We will keep
you informed while we look into it, and agree with you on when to publish
the fix and the advisory. We credit reporters in the advisory unless you
prefer not to be named.
