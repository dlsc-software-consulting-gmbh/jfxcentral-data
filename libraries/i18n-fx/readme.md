i18n-fx provides locale-aware versions of the JavaFX controls. A `ResourcefulButton`, `ResourcefulLabel`,
`ResourcefulTableColumn` or `ResourcefulMenuItem` reads its text, graphic, tooltip, CSS style and accessibility
text from a resource bundle, and updates them when the locale of the stage that owns it changes. Bundles can be
JSON, XML, Java classes or properties files.

![The file explorer demo in French](featured.png)

## Example

A stage subclass names the locales it supports:

```java
public class MyStage extends LocalizableStage
{
    @Override
    public Locale[] getAvailableLocales()
    {
        return new Locale[]{ Locale.ROOT, Locale.FRANCE };
    }
}
```

Its bundle, `MyStageBundle.json`, holds the properties of each component, and `MyStageBundle_fr.json` holds the
French ones:

```json
{
    "okButton":
    {
        "type": "dev.javai18n.fx.ButtonBasePropertyBundle",
        "Text": "OK"
    }
}
```

A component is created from a resource, which names the stage and the key:

```java
MyStage myStage = MyStage.create();
ResourcefulButton okButton = ResourcefulButton.create(new Resource(myStage, "okButton"));
```

Calling `myStage.setBundleLocale(Locale.FRANCE)` updates every component attached to the stage on the JavaFX
Application Thread.

## Features

- Resourceful versions of the buttons, labels, text inputs, lists, tables, trees, panes, menus, tabs and tooltips.
- Bundles follow the class hierarchy: a subclass's bundle overrides its superclass's, key by key.
- FXML support through controller injection, and locale changes that reach Swing content inside a `SwingNode`.
- Works on the class path and the module path.

## Getting it

```xml
<dependency>
    <groupId>dev.javai18n</groupId>
    <artifactId>i18n-fx</artifactId>
    <version>2.0.0</version>
</dependency>
```

Requires Java 25 or later. The test sources include a file explorer demo that switches locale at runtime
(`mvn test-compile -Prun-demo`). Guides and the API reference are at [javai18n.dev](https://javai18n.dev/libraries/fx/).
