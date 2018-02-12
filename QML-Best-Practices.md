This page provides an overview of best practices for working on Cura's (or Cura plugins) interface.

For now, it's just a simple list:

- Use `UM.Theme.getColor()` and `UM.Theme.getSize()` in order to make any custom UI components inherit theme values.
- Use `UM.Theme.getStyle()` to apply default styles for components (such as buttons). Note, however, that this method will soon be depreciated as Qt.Controls 2.x does not use style elements on components.
- Use `Math.floor()` in conjunction with `UM.Theme.getSize()` and any kind of text to ensure that text is rendered properly. Failure to do this will result in strange font weight and kerning.
- Use QT's `Label` instead of `Text` as it provides better results with respect to scaling and aligning type.
- Use curly brackets on the same line as the property to which that block belongs. This is recommend practice per Qt guidelines, and typical in JavaScript as well. It also helps visually to associate the following lines with their parent. For example:
    ```
    // bad
    anchors
    {
        top: parent.top
        left: foo.right
    }

    // good
    anchors {
        top: parent.top
        left: foo.right
    }
    ```