# Members and faces: step-up check

Asks a member for a face check only when a risk rule fires, so most sessions are never interrupted.

## Decisions

**Everything runs on the device.** Confirms a savings-group member before a withdrawal at the monthly meeting. A phone at the meeting hall should keep working when the network does not, and biometric images should not travel for a simple check.

**Liveness before the match.** A spoof should never get a similarity score to argue about.

**One thing per project.** `RiskRules.needsFace` looks at the event (amount, new device, unusual hour, location jump). If it fires, the `StepUpViewModel` moves to `NeedFace`, runs identify with liveness, and only clears the session when the face matches the account that is signed in.

**Thresholds live in one file.** `Policy.kt`, because the right numbers depend on your cameras: 0.82 for matching and 0.55 for liveness are where I started.

**Treasurers hold the phone, not the member. Show the result on the side facing the treasurer.**

## Setup

1. Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
2. Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
3. Sync Gradle in Android Studio (JDK 17).
4. Use a physical device; liveness needs a real camera.
5. Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

## Credit and related

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).

When you outgrow a single on-device check, [idv-agent](https://github.com/faceonlive/idv-agent) is the FaceOnLive reference for the complete identity-verification flow.
