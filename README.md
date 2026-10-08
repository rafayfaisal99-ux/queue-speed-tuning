# Attendees and faces: threshold tuner

Helps you pick a match threshold for the attendees from your own photos instead of guessing.

## Decisions

**Everything runs on the device.** Matches ticket holders to the photo they registered with at the gate. A phone at the main gate should keep working when the network does not, and biometric images should not travel for a simple check.

**Liveness before the match.** A spoof should never get a similarity score to argue about.

**One thing per project.** Select a batch of photos named `person_1.jpg`, `person_2.jpg` and so on. The app compares every pair, treats pairs with the same prefix as the same person, and sweeps thresholds to show false accept and false reject rates plus the equal-error point.

**Thresholds live in one file.** `Policy.kt`, because the right numbers depend on your cameras: 0.78 for matching and 0.50 for liveness are where I started.

**Gates peak in bursts. Throughput beats perfection, so keep the frame gap low and always have a manual lane.**

## Setup

1. `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
2. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
3. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
4. Deploy to a phone, not an emulator.
5. Select a folder's worth of photos named `person_1.jpg`, `person_2.jpg`... and read the table.

## Credit and related

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android

For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent.
