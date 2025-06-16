# Customers and faces: Jetpack Compose UI

A small Compose app that walks a customer through pick, check and result, with the state held in one ViewModel.

Early and small. The flow works end to end in the sample, but expect rough edges.

## Recipes

### 1. Run it

- **SDK:** Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
- **Licence:** Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
- **Build:** Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
- **Device:** Plug in an arm64 phone and run the `app` configuration.
- **Try it:** Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.85 and liveness is 0.60. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own customer flow

A teller confirms a walk-in customer matches the account photo before a larger cash transaction. Change the strings and the decision callback; the engine calls stay the same. Treat a pass as supporting evidence, never as authorisation by itself.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.
