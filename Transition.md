Several services for `rockbox.org` that are hosted by Haxx will be shut down on January 1st, 2021. The time from now until then is known as **the transition**. The time needed to move data and services elsewhere.

There will be no extension. Everything MUST be moved before the end of 2020 or be lost.

Services hosted by Haxx that will be closed down and need to find a new home:

# Services that are shut down 2021

## web site
The main site ("rockbox.org" and "download.rockbox.org")

## wiki
Björn has an initial experimental conversion script to convert it to github wiki

## daily builds
The scripts and code for doing them should all be committed and needs to be setup elsewhere if they should remain functional.

## flyspray
Needs to be moved or converted to another system (github issues?)

## gerrit
Proposal: move over to pull-requests on github, and setup necessary CIs to verify them ahead of time.

## git
This was already before mirrored to github. The proposal is to switch to the github version to be the primary asap and only rely on the rockbox.org one for backup/read-only until it gets shutdown.

# Remains hosted

- DNS
- the mailing lists

 / Daniel && Björn && Linus