Did we miss anything? Is there anything you want to have included in one of the next overviews? Let us know via links@jfx-central.com.

## Core

* 

## SceneBuilder

* 

## Applications

* [**Frank Delporte** wrote about understanding music with MelodyMatrix](https://webtechie.be/post/understanding-music-with-melodymatrix-seeing-how-chords-are-related/): the article looks at how chords are related and the open-source Kotlin definitions behind the views that show those relations. 

## Games

* 

## Components, Libraries, Tools

* **Maran23** shared [ShadFX, ExtendedTable and SvgNode](https://www.reddit.com/r/JavaFX/comments/1yns2oy/i_open_sourced_a_few_javafx_libraries_shadfx_a/) on Reddit: three open source JavaFX libraries that started in customer projects about three years ago.
  * ShadFX is a theme inspired by shadcn/ui: pick one primary color and get a matching light or dark stylesheet, optionally using the OS colors. Font size and spacing (compact, default, spacious) scale everything along. It's almost completely WCAG 2.2 AA compliant, and went through over 100 AI review cycles before release.
  * ExtendedTable offers `TableView` and `TreeTableView` with a fast built-in filter, tree lines, fixed columns and validation, inspired by AG Grid.
  * SvgNode renders SVG paths directly for sharp, well-aligned icons at any size, with Material Design, Bootstrap and Font Awesome icon libraries as plain Java enums.
  
  Along the way, the author also fixed several JavaFX bugs upstream, such as `refresh()` recreating all cells of a `TableView` and missing horizontal virtualization of table cells. Everything works with GraalVM native image.
* **Frank Delporte** published [SheetMusic4j 0.1.0](https://webtechie.be/post/sheetmusic4j-0.1.0-musescore/) on webtechie.be: a release of the Java(FX) library for rendering and interacting with sheet music, which now can import MuseScore files (`.mscz` and `.mscx`) via the `ScoreFile` facade. Besides MuseScore, the library supports MusicXML, MIDI, ABC, Guitar Pro and LilyPond. The release also compares the rendering with MuseScore's output for every sample file, and the MusicXML sample match improved from 43% to 71% for notes and signs, and from 75% to 89% for the full image. The release contains some breaking changes, such as the view classes moving to the `com.sheetmusic4j.fxviewer.view` package.
* **PlatypusScared5629** published [RXControls 12](https://www.reddit.com/r/JavaFX/comments/1yqh06y/i_rewrote_rxcontrols_from_scratch_130_javafx/) on Reddit: a from-scratch rewrite of the open source library with 130+ controls and layouts for JavaFX 17 and later, now on Maven Central. It includes a Kanban board, masonry wall, editable dashboard, command palette, date and time pickers, self-validating forms, virtualized views, 70+ page transitions, and skins for Modena and every AtlantaFX theme. The repository contains RXSampler with live examples.

## Podcasts, Videos, Books

*

## Conferences, Presentations

*

## Tutorials

*

## Miscellaneous

*

## JFX Central

* 
