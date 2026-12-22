Techsenger ShellFX is a platform for building medium-sized and large JavaFX applications based on a unified architecture
of MVVM components. Each window is structured as a tree of components, each with its own lifecycle. ShellFX provides
abstract classes for the main component types: windows, tabs, areas, pages, dialogs, and popups. Together, they form a
consistent foundation for building complex application interfaces.

ShellFX is built according to the KISS principle. We aimed to keep it as simple as possible — with no magic and
no overly complex solutions. For example, the platform is based on a slightly extended classic MVVM pattern and provides
components for the core parts of an application. The main idea was to allow developers to start working with the
platform within a single day, and we believe this goal has been achieved.

Key features:

* A unified architecture across the entire platform, based on an extended classic MVVM pattern, with built-in component
  lifecycle management and persistent configuration.
* A comprehensive set of ready-to-use components, including 10 dialogs covering common application needs, from alerts
  and text input to file selection and advanced color picking.
* Flexible workspace models and layouts, ranging from browser-like tabbed workspaces to IDE-style docking layouts.
* Support for inline dialogs and popups with window-level and tab-level scopes.
* Designed for dynamic environments, with mechanisms that allow plugins to add and remove functionality at runtime.
* Built-in DevTools for inspecting both the component tree and the underlying JavaFX scene graph.
* Consistent visual appearance across the application, with all windows and dialogs following the same theme rather
  than relying on native operating system dialogs.
* Extensive customization capabilities, including inheritance, overriding and replacing default implementations, as
  well as custom CSS stylesheets and icons.
* Seven built-in themes (four dark and three light), with automatic window styling and access to all colors in the
  theme palettes.
* Multilingual support, with localization resources (.properties files) available in 37 languages.
* Well suited for medium-sized and large JavaFX applications with complex UI structures and evolving requirements.

ShellFX is built on top of the [PatternFX](https://github.com/techsenger/patternfx) framework. For an example of an
application built with ShellFX, see [GreyWolf](https://github.com/techsenger/greywolf), an integrated file management
environment.