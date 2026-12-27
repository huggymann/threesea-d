# 0042 — threesea-d: a linked device of its own

Status: accepted (2026-12-27, user decision)

## Context

harbour-threesea is always the *existing* device of a Threema ID: it is licensed, creates or
restores the ID, and links Threema for Desktop to itself (ADR 0011). The user wants the other
role too: a Sailfish app that joins the device group of an ID whose main app runs elsewhere
(Threema for Android or iOS, or harbour-threesea), runs beside it and does what Threema for
Desktop does.

What the protocol gives (Device Join Protocol, `md-d2d-join.proto`): the new device (ND) shows a
`threema://device-group/join#…` QR code (variant *request to join*, ND is RID), the existing
device (ED) scans it, both compare the rendezvous path hash (three emojis), and ED sends `Begin`,
the blobs and the `EssentialData` (identity with its client key, profile, settings, contacts,
groups, device group key, hashed nonces). ND registers with the mediator and answers
`Registered`. Android 6.6.1 accepts exactly this variant from any ND (`DeviceLinkingPartOneTask`)
and has no history transfer: messages from before linking stay on the phone, as with Threema
for Desktop.

What harbour-threesea already has and threesea-d keeps: the mediator connection, leader and
non-leader handling, reflection in both directions, contact/group/profile/settings sync, the
rendezvous protocol (libthreema has both roles; we used RRD only) and the ED half of the join
(`core/src/join.rs`), which is the counterpart ND has to read.

Options looked at: a mode of harbour-threesea chosen at setup, a third flavour of it, or an app
of its own. The user chose an app of its own (2026-12-27): its own folder and repository
(`huggymann/threesea-d`, public), started **once as a copy** of harbour-threesea 0.5.4 with its
history, developed separately from then on; Lite **and** Full like harbour-threesea.

## Decision

- Package `harbour-threesea-d`, launcher name "Threesea D", D-Bus `org.threesea.harbour-threesea-d`
  / `org.threesea.harbourthreesead`, Secrets collection `harbourthreesead`, notification category
  `x-threesea-d.call`, data folder `~/.local/share/org.threesea/harbour-threesea-d`: it installs
  and runs beside harbour-threesea without touching its data.
- **It only works as a linked device of a licensed main app**, like Threema for Desktop (user
  decision 2026-12-27): no license key, no ID creation, no restore from Safe, ID backup or data
  backup. Setup is linking only. What is the main app's alone is not offered: the license check,
  Threema Safe, ID export, revocation password, linking the own e-mail address or phone number,
  linking further devices, Threema Web, PFS (off in every device group). "Delete ID and data"
  becomes "Remove this device"; a device dropped from the group wipes its data and returns to
  linking.
- It names itself honestly to the group: `DeviceInfo` platform `UNSPECIFIED`, label
  "Threesea D (Sailfish OS)", and our own `client-info` (ADR 0015).
- Feature target: what Threema for Desktop does (Beta 69, 2026-12-21: messages, files, voice and
  video messages, polls, reactions, edit and delete, profile and group pictures, contacts and
  groups, group calls), and whatever harbour-threesea already does beyond it where the protocol
  allows it on a linked device. Calls on a linked device are researched before they are built.

## Consequences

- The licensing question stays open with Threema. Threema's texts (read 2026-12-27): the Shop
  licence is "to use the Product on a single device only"; the desktop app needs "no additional
  license"; "A Threema ID cannot be used on multiple mobile devices … at the same time"; the
  multi-device beta allows "one mobile device … and up to two computers". threesea-d on a phone is
  a second mobile device of the ID, which Threema's own apps don't offer. The user decided to
  build it like Threema for Desktop, without a licence of its own; the README states it, and
  Threema's tolerance of third-party clients (harbour-threesea CLAUDE.md §11: clearly
  unofficial, no circumvention of the licensing) is the reason to keep the app's limits exact.
- A fix in the shared code (core, bridge, UI) has to be carried over by hand between the two
  repositories.
- harbour-threesea's ADRs 0001–0041 stay valid here where they are not about being the existing
  device; this file and those after it are threesea-d's own.
