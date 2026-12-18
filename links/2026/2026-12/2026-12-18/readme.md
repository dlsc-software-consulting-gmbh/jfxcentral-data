Did we miss anything? Is there anything you want to have included in one of the next overviews? Let us know via links@jfx-central.com.

This is the last JavaFX Links Of The Week overview of 2026. Thank you to everyone who built, shared and wrote about JavaFX this year, and to all of you who sent in links. We're looking forward to many more amazing JavaFX projects in 2027!

## Core

* From the mailing list:
  * [Integrated: 8396922: RichTextArea caret blink Timeline is never stopped](https://www.mail-archive.com/openjfx-dev@openjdk.org/msg31362.html): Fix merged into OpenJFX for a `RichTextArea` caret blink `Timeline` that was never stopped, which caused continuous pulses and a memory leak.
  * [Integrated: 8387727: Hover state is not cleared when cursor moves onto window buttons of extended stage](https://www.mail-archive.com/openjfx-dev@openjdk.org/msg31375.html): Fix merged into OpenJFX so the hover state is now cleared when the cursor moves onto the window buttons of an extended stage.
  * [Integrated: 8397225: Pulse logger throws NPE and breaks applications](https://www.mail-archive.com/openjfx-dev@openjdk.org/msg31387.html): The fix for the Pulse logger throwing a NullPointerException that could break applications has been integrated into OpenJFX.

## Applications

* **Adam Carroll** released new versions of his two open source JavaFX applications after a multi-year hiatus. Both now run on Java 25 and JavaFX 27, and come as installable bundles built with `jpackage`. The Mac builds are for Apple Silicon and notarised with Apple.
  * [Santulator 1.4.0](https://github.com/Santulator/santulator/releases): An open source application for running Secret Santa draws for your friends or work colleagues.
  * [VocabHunter 2.4.0](https://github.com/VocabHunter/VocabHunter/releases): An open source tool designed to help you to learn a foreign language.
* **Frank Delporte** published [Learning to play music with MelodyMatrix: never lose your place in the score](https://webtechie.be/post/learning-to-play-music-with-melodymatrix-never-lose-your-place-in-the-score/): an overview of the different views in MelodyMatrix, built on his open source SheetMusic4J library, that show where you are in the score: a staff highlighting the played notes, a Learn Strip scrolling under a fixed cursor, a full-page Sheet Music view, and a 3D Fly-Over view. Songs can also be slowed down to play along.

## Components, Libraries, Tools

* **Dirk Lemmermann** published [AnimatorFX](https://dlsc-software-consulting-gmbh.github.io/AnimatorFX/): a free, open source (Apache 2.0) motion design tool for JavaFX, with a visual editor to create animations and a lightweight `AnimationView` player to run them in your own application. It also imports and exports Lottie files, powered by [Lottie4J](https://lottie4j.com/).
* **ToeOk0815** shared on Reddit [OpenCascade / JavaFX Binding](https://github.com/skfcz/occjfx): an FMM-based binding between OpenCascade and Java, which also contains a viewer solution for JavaFX. Discussed in [this Reddit post](https://www.reddit.com/r/JavaFX/comments/1yj1oue/opencascade_javafx_binding/).

## Podcasts, Videos, Books

* **OddEstimate1627** shared on Reddit a video of [JavaOne 2013's Duke chess demo rebuilt for mobile](https://www.reddit.com/r/JavaFX/comments/1yji70l/javaone_2013s_duke_chess_demo_rebuilt_for_mobile/): an AI-assisted recreation of the original JavaOne 2013 chess demo, made while getting close to releasing the MobileFX library (Compose and iOS skins for JavaFX with mobile targets). It uses the original Duke Chess models and animations from OpenJDK, with the missing shaders for mesh skinning in JavaFX 3D figured out by an agent. It's fully playable and hooked up to the Calvin 6.1.1 Java chess engine using the Vector API. The video shows it running on JavaFX 27.0.1 as a GraalVM 25.6 Native Image on Windows, macOS, a Raspberry Pi, Android, and iOS.
