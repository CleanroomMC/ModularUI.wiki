Here we want to create a UI that only exist on the client side.

## 1. Creating the screen
First we need a new screen class which extends `ModularScreen`. Intellij immidiatly asks us to add a constructor and to override `buildUI()`.
```java
public class TutorialScreen extends ModularScreen {

    // these two strings are used to identify this screen. For owner you can use the mod id and 
    // for name you can use anything that fits the purpose of the screen
    public TutorialScreen(@NotNull String owner, @NotNull String name) {
        super(owner, name);
    }

    @Override
    public ModularPanel buildUI(GuiContext context) {
        return null;
    }
}
```

The `buildUI` is where the fun happens. Here you must create the main `ModularPanel` and it's widget tree. This method is called from the `ModularScreen` constructor. You should NOT call it by yourself.

Let's create a `ModularPanel`. For that you can use the normal constructor or you call `ModularPanel.default()`. You can also create a custom panel class for more customization.
The `default()` method automatically sets the size to 176 x 166 and centers it in the screen. A default background texture is given by the assigned `Theme`, but you can set your own with `.background()` if you want.
```java
public class TutorialScreen extends ModularScreen {

    // simplify constructor 
    public TutorialScreen() {
        super("tutorial_mod", "tutorial_screen");
    }

    @Override
    public ModularPanel buildUI(GuiContext context) {
        ModularPanel panel = ModularPanel.defaultPanel(context);
        // create widget tree here
        return panel;
    }
}
```

From now on we will only look at the `buildUI` method.
For now lets put a title at the top of the panel. For that we'll use `.child()` and pass a widget to it. To create a text widget we can use `IKey.str().asWidget`. (Note: You can create a translated string with `IKey.lang()`).
We also want to set the postion, for that we chain `.top()` and `.left()` on ANY widegt which implements `IPositioned`. We don't need to set a size since `TextWidget` calculates it on its own. But you can limit the width for example and the text will automatically wrap, if necessary.
```java
public ModularPanel buildUI(GuiContext context) {
    ModularPanel panel = ModularPanel.defaultPanel(context);
    panel.child(IKey.str("My first screen").asWidget()
                .top(7).left(7));
    return panel;
}
```


