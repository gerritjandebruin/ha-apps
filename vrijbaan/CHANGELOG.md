# Changelog

## 0.2.1

- Updates van afhankelijkheden (Node 26, npm- en Python-pakketten); iPhone-app in de repository

## 0.2.0

- Pushbericht via Home Assistant bij nieuwe feedback; demo-modus in de Android-app; app krijgt het versienummer van de server

## 0.1.25

- Feedback vanuit de app en de webapp; add-onoptie feedback_token

## 0.1.24

- Lane advice, time left in a jam, delay against the speed limit, planned closures, web app catch-up, weekly section-control snapshot

## 0.1.23

- Wrong-way drivers as their own kind with early warning; spoken warning for section control average

## 0.1.22

- Cause of jams and closures (incidents), delay in minutes, legal speed limit (RWS), bridge openings

## 0.1.21

- Road matching on the NWB road network (N9, no flip-flopping at junctions), ride diagnostics, larger driving screen

## 0.1.20

- Vooruit-balk per meetlus (speed_points), Python 3.15, Node 24

## 0.1.19

- Remove the Open web UI button; use the add-on's own URL

## 0.1.18

- AppArmor profile: path rules again, compiled modules allowed

## 0.1.17

- AppArmor profile: leave file access open so the server starts again

## 0.1.16

- AppArmor profile: allow loading compiled libraries

## 0.1.15

- Own AppArmor profile, raising the security rating to 6

## 0.1.14

- Section controls: warn when matrix signs show a different speed (the section control is then off).

## 0.1.13

- Back off when NDW refuses requests (HTTP 429) instead of retrying.

## 0.1.12

- Test release: Home Assistant now updates the add-on automatically.

## 0.1.11

- Releases: the add-on version is now updated by GitHub Actions after the image build.

## 0.1.10

- Health endpoint reports the running version; releases are now scripted.

## 0.1.9

- Web app: section speed control shows from which measured average the OM issues a fine (its measuring
  margin), next to your own average.

## 0.1.8

- Web app: section speed control shows a time bar next to the distance bar, and the average speed you may
  still drive is no longer capped at the sign.

## 0.1.7

- Section speed controls: time-dependent speed limits applied (e.g. 130 from 19:00 to 06:00), and the
  current section is reported so clients can show your average and the speed you may still drive.

## 0.1.6

- New endpoint `/api/section_controls`: all section speed controls as GeoJSON, e.g. for Kepler.gl.

## 0.1.5

- Section speed controls: fall back to other Overpass servers when the main one is busy, and retry after
  5 minutes instead of an hour while none are loaded yet.

## 0.1.4

- Section speed controls now come from OpenStreetMap (refreshed weekly), also on provincial roads and
  in the Westerschelde tunnel, with the speed limit. Data © OpenStreetMap contributors (ODbL).

## 0.1.3

- Section speed controls (trajectcontroles) on motorways: distance to the start, or to the end when you are
  inside one.

## 0.1.2

- Speed per lane: slow stretches and the measuring point where you are now show the average speed per
  lane, so a queue for an exit shows which lane is stuck.

## 0.1.1

- Portals that show the same speed on every lane are now one line, also when the number of lanes
  changes.

## 0.1.0

- First version: the Vrijbaan server (Python) with the web app, as a prebuilt image from the vrijbaan
  repository.
