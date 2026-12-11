Did we miss anything? Is there anything you want to have included in one of the next overviews? Let us know via links@jfx-central.com.

## Core

* From the mailing list:
  * [[jfx25u] Integrated: 8378510: Provide media support for libavcodec version 62](https://www.mail-archive.com/openjfx-dev@openjdk.org/msg31289.html): The backport adding JavaFX Media support for FFmpeg's libavcodec 62 has been integrated into the OpenJFX 25 update line.
  * [[jfx21u] Integrated: 8378510: Provide media support for libavcodec version 62](https://www.mail-archive.com/openjfx-dev@openjdk.org/msg31294.html): The same libavcodec 62 media support has been integrated into the OpenJFX 21 update line.
  * [[jfx21u] Integrated: 8338701: Provide media support for libavcodec version 61](https://www.mail-archive.com/openjfx-dev@openjdk.org/msg31291.html): Media support for libavcodec 61 has been integrated into the OpenJFX 21 update line.
  * [WebView crash fix backported to JavaFX 25u: "8364680: HelloWebView demo crashes when msn webpage is scrolled"](https://www.mail-archive.com/openjfx-dev@openjdk.org/msg31307.html): The fix was integrated into the jfx25u update release branch. It was also integrated into jfx21u ([message](https://www.mail-archive.com/openjfx-dev@openjdk.org/msg31308.html)).

## SceneBuilder

* 

## Applications

* [**Pedro Duque Vieira** shared a video demo on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7533574047134060544/) of the latest developments in Komet (IKE – Integrated Knowledge Exchange), a Java and JavaFX application developed as part of the U.S. FDA's SHIELD initiative. Generative AI is integrated into its workflows: users can generate structured content using natural language, review AI-generated content and proposed changes before publishing, and keep refining the data with the AI assistant. "_One of the most interesting challenges from a software engineering and UX perspective is integrating AI into complex workflows while keeping the user in control._"
* **Helal Anwar** shared [an update on Graded Attendance](https://www.linkedin.com/posts/helal-anwar-94571016b_java-javafx-springboot-ugcPost-7535971867233525760-6V6c/) on LinkedIn: after two years of development ([GitHub](https://github.com/24F3004969/GradedAttendance)), this JavaFX education management application is used at the author's coaching centre to manage about 100 students. A Spring Boot backend is now being built to make it more scalable, connected, and accessible across multiple devices.
* **Clemens Lanthaler** released version 2.2.0 of [PhotoSlide](https://github.com/lanthale/PhotoSlide), with a reworked search index, face recognition with OpenCV and ONNX Runtime, in-place reading of Apple Photos, Windows Photos, and Linux photo store libraries, Quick Develop, German as an additional UI language, and lower memory usage. The editor functionality has been transferred from LightZone with the help of AI and is now feature complete as an editing tool. Note that the app is not signed for Apple or Microsoft. Clemens also updated the LibRawFX and LibHeifFX libraries, see "Components, Libraries, Tools" below.
* **Clemens Lanthaler** also shared [JeditFX](https://github.com/lanthale/JeditFX), a vibe-coded proof of concept to find out how well Java and JavaFX are suited for a text editor that can open files far larger than the available memory, even above 100 GB. Editing works up to about 2.1 billion lines (the `int` limit). Native installers (not signed) are created with GraalVM native image, [StaticFX](https://github.com/HebiRobotics/StaticFX), and `jpackage`.

## Games

* 

## Components, Libraries, Tools

* **xdsswar** shared [a JavaFX PDF viewer built with JuxPDF](https://www.reddit.com/r/JavaFX/comments/1yetwlu/javafx_pdf_viewer_using_juxpdf/) on Reddit. The source code is available in the [jux-pdf-viewer repository on GitHub](https://github.com/xdsswar/jux-pdf-viewer). Seems "yet another PDF viewer for JavaFX" is a returning topic here ;-)
* **lazystone** shared [a CSS layout manager for JavaFX and Swing](https://www.reddit.com/r/foojay/comments/1yed7dg/css_layout_manager_for_javafx_and_swingand/) on Reddit: Hopje is a Java port of the Taffy layout engine, so components can be laid out with standard CSS. It is covered by the same tests as the original, and the author states that AI was used quite a lot in the port. The source code is available on [GitLab](https://gitlab.com/fx-labs/hopje), and release 0.16.1.0 is available on Maven Central.
* **Clemens Lanthaler** shared updates on two libraries:
  * [LibRawFX](https://github.com/lanthale/LibRawFX): updated to LibRaw 0.22.3, with direct extraction of embedded previews from RAW files for much faster browsing of large folders, a new 16-bit development interface, a ProPhoto color mode, and several speed and settings fixes.
  * [LibHeifFX](https://github.com/lanthale/LibHeifFX): version 1.5.0 updates to libheif 1.23.7 and supports 16-bit/HDR images, image sequences, and auxiliary images. It now ships platform-specific JARs, and `--enable-preview` is no longer needed as FFM is final since JDK 22.

* **ThreeSixty404**, the author of MaterialFX, shared [LibreFX, a distribution of OpenJFX 27](https://www.reddit.com/r/JavaFX/comments/1ygnz6w/there_is_a_new_javafx_in_town/) on Reddit, with changes OpenJFX does not have (yet). Version 27.3 is on Maven Central. Text now looks like native GTK 4 and DirectWrite text, with shaping, kerning, and variable fonts. On Linux it runs natively on Wayland through the GTK 4 glass from Thiago Sayão's jfx-wayland, and `StageStyle.EXTENDED` windows get rounded corners and a shadow. Module names and packages are the same as OpenJFX, only the Maven group changes. Feedback from macOS users is welcome.

## Podcasts, Videos, Books

*

## Conferences, Presentations

*

## Tutorials

* **Sombriks** published [STate-Oriented REactivity with JavaFX Samples](https://sombriks.com.br/blog/0104-state-oriented-reactivity-with-javafx/): a reactivity technique called "STORE", demonstrated with a button counter, a login form backed by property-based models, and a debounced remote data service, including TestFX examples.
* **Adrian De Leon** published [Making the Build Enforce the Rules When an AI Writes Most of Your Java](https://foojay.io/today/build-enforced-rules-for-ai-written-java/) on Foojay: how Editora, an open-source JavaFX editor largely written with Claude Code, turns its key rules into build checks, including NullAway null-checking, architecture tests, and performance budgets.

## Miscellaneous

* **Dirk Lemmermann** shared [the Maven Central "Insights" numbers](https://bsky.app/profile/dlemmermann.bsky.social/post/3n45wo7io4s2d) for everything published open source via `com.dlsc` on Bluesky: "_Are these numbers good? I got no sense of the numbers popular frameworks have._"

## JFX Central

* New content on JFX Central:
  * Libraries: [FxPilot](https://www.jfx-central.com/libraries/fxpilot): Lets AI agents inspect, drive and test a running JavaFX application
    through MCP.
