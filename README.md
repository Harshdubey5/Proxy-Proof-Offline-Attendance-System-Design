# Proxy-Proof Offline Attendance System — Design

## Assumptions
- Every student and teacher has their own smartphone (no extra hardware).
- Rooms have zero network (WiFi + mobile data) during class, but every device gets internet
  at some point later in the day.
- Enrollment (one-time setup: device binding + reference selfie) happens once per term, when
  network is available — not during class.
- A "class session" is a defined unit (course + date + time slot) known to both teacher and
  student apps in advance (synced during a prior online moment, e.g. at the start of the day).

## The three requirements are in tension
- **Zero proxy** pushes toward more verification.
- **Extremely simple (<10s)** pushes toward fewer steps.
- **Offline-first** removes real-time server-side verification as an option.
The design below picks mechanisms that satisfy one requirement without actively breaking
another, and is explicit about the one residual gap that remains.

## Threats considered
1. **Remote/credential-shared marking** — logging in as someone else from outside the room.
2. **Screenshot/QR relay** — photographing a projected QR and sending it to someone outside.
3. **In-room physical handoff** — handing your own phone to a friend to tap for you.
4. **Post-hoc tampering** — editing a locally stored record before it syncs.
5. **Sync-time duplication** — the same record being saved twice due to retries or accidental
   re-scans.

## Enrollment (once, online, start of term)
- Student's app binds to **one specific device** (app-instance/hardware identifier), tied to
  their account. The app will not function, or requires re-verification, on any other device.
- Student captures **one reference selfie**, stored securely on-device only (not uploaded) —
  used later for on-device face matching, same category of tech as phone unlock (Face
  ID/Android face unlock). No central biometric database needed.

## In-class flow (teacher side)
1. Teacher opens the app, selects the pre-synced class session (already cached from earlier
   in the day when they had network).
2. App displays a **QR code that rotates every ~10 seconds**. Purely local generation — no
   network needed, since both teacher and student apps can derive the rotating value from a
   shared seed set at session-sync time.

## In-class flow (student side) — target: under 10 seconds
1. Student opens the app (already knows today's session from earlier sync).
2. Scans the currently-displayed QR code.
3. App immediately captures a live selfie and runs an **on-device face match** against the
   stored reference selfie (no server round-trip, works fully offline, similar latency to
   unlocking a phone).
4. Only on a confident match does "Submit" activate, creating a signed local attendance record.

## What each attendance record contains
| Field | Purpose |
|---|---|
| Student ID + bound device ID | Confirms it's the enrolled device, not a stranger's |
| Session ID | Which class this attendance belongs to |
| Rotating QR value at scan time | Proves recency — rules out stale screenshots sent from outside |
| Local device timestamp | Secondary time signal alongside QR rotation |
| Randomly generated UUID (once, at creation) | Used for sync-time duplicate detection |
| Cryptographic signature over all of the above | Makes any later tampering detectable |

The signature is generated using a private key held in the phone's secure hardware enclave
(the same secure storage used for biometric data) — it acts as a tamper-evident seal. If any
field is edited after creation, the signature no longer matches, and this is detected the
moment the server verifies it at sync time.

## Tamper resistance while offline
- **Root/developer-mode detection** (the same pattern used by apps like UPI in India): the app
  refuses to run, or flags the session, if it detects a rooted device or developer mode enabled.
  This is a preventive, but bypassable, first line of defense.
- **Cryptographic signing** (above) is the actual guarantee: it doesn't prevent tampering, but
  makes it mathematically detectable even if root detection is bypassed. The server rejects or
  flags any record whose signature doesn't match its content.

## Sync process (once the device gets internet later that day)
Two separate deduplication checks run at the server, solving two different problems:

1. **UUID-level check** — catches the *same event* being uploaded more than once (e.g. a
   network retry resending an already-received record). If the UUID was already processed,
   discard the resend.
2. **(student_id + session_id)-level check** — catches the *same student* submitting more than
   one attendance record for the *same class session*, even if each attempt has a different
   UUID (e.g. an accidental double-scan). Only the first valid record for that pairing is kept.

Signature verification happens for every incoming record before it's accepted — any record
with an invalid signature is flagged for manual review rather than silently accepted or
silently dropped.

## Honest residual limitation
If a student hands their already-unlocked, bound device to a friend **while still physically
in the room**, and the friend also manages to pass the on-device face check (e.g. an
identical twin, or a friend deliberately being photographed), every signal in this design is
technically satisfied. **No phone-only system can make this cryptographically impossible** —
this is stated here explicitly rather than glossed over. Mitigations that don't add hardware
or meaningfully slow down the flow: occasional teacher visual spot-checks during class, and
post-hoc admin review of a random sample of stored selfie thumbnails against known faces.

## Why this stays simple
- Student flow: open app → scan QR → face check (auto) → submit activates → tap. Comparable
  in time to unlocking a phone and scanning a payment QR — well under 10 seconds.
- Teacher flow: open app → select session → QR is already displaying. One step.
- No extra hardware, no manual admin work during class, no network dependency in the room.

## Tradeoffs summary
| Choice | Gains | Cost/Limitation |
|---|---|---|
| Rotating QR (not static) | Blocks screenshot/relay attacks | None significant |
| On-device face match (not server-side) | Fast, fully offline, no central biometric DB | Weaker than server-grade matching; twins/lookalikes could pass |
| Device binding | Blocks remote/credential-shared marking | Lost/replaced phone needs a re-enrollment step |
| Root detection | Blocks casual tampering | Bypassable by determined technical users |
| Cryptographic signing | Makes tampering detectable regardless of bypass | Detective, not preventive — doesn't stop the act, only exposes it |
| Dual dedup (UUID + student+session) | Prevents both network-retry duplicates and accidental double-marks | Requires both checks to be implemented correctly at sync |
