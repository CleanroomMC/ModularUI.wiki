In the `IPositioned ` class (which is implemented by `Widget` class) you'll find a lot of setter methods to set position and size.

## Positoning
There are 4 differently named methods for position: `top()`, `left()`, `bottom()` and `right()`. They all have the same overloads and do the same thing except for different sides.\
Let's look at a example with `top()`.
```java
new Widget().top(5);
```
This leaves 5 pixels between the top border of the widget and it's relative. I'm saying relative and not parent here because you can set the relative to any area (or widget) which is in a layer above it with `.relative(<Area or Widget>)`. Passing null will make it relative to the whole screen. <br>
You can also have a relative distance to the relatives top by passing a float value (usually between 0 and 1). \
Lets take a look at all variatioms for `top()`.

```java
top(int y)     // for distance in pixels
topRel(float y)   // this and all following is relative distance
topRelOffset(float y, int offset)
topRelAnchor(float y, float anchor)
topRel(float y, int offset, float anchor)
top(float y, int offset, float anchor, Unit.Measure measure) // you wont need thos
```
The `offset` paramter will first calculate the relative distance and then add the offset in pixels. \
The `anchor` parameter determines at which part of the widget the distance will be calculated. For example using `top(0.5f, 0f)` will put the top side of the widget in the vertical center. With `top(0.5f, 0.5f)` the widgets center will be in the center and with `top(0.5f, 1f)` the widgets bottom will be in the center. By default the relative distance value is equal to the anchor. So `top(0.5f)` will center the widget vertically. \
On the last method you will find a `measure` paramter. This is used to manually specify if the distance should be calculated in pixels or relative. But you most likely will never need it. Note: `anchor` has no effect on distance in pixels. \
You will also find two `pos(x, y)` methods in `IPositioned`. They both simply call `.top(y).left(x)`. One method is for float and one for int. \
By default widgets are positioned at `top(0).left(0)`.

## Sizing
Additionally there are the methods `width()` and `height()` to specify the size. For relative size there is `widthRel(float width)` and `heightRel(float height)`. `size(w, h)` and `sizeRel(float w, float h)` also exists. \
If you want to automatically calculate the size of a parent widget by using `coverChildren`, but that might not always as expected. \
If no size is specified `getDefaultWidth()` or `getDefaultHeight()` is called on the widget. 

![grafik](https://github.com/CleanroomMC/ModularUI/assets/45517902/ab173431-1509-414c-8db4-4545c985a9bd)

## Combining size and postion
You can combine postion and size calls, but there are restrictions. A dimension (x and y) has three components: start, end and size. For x that would be left, right and width. You don't need to specify any components, but you must not specify more than two components. Doing it anyways will result in a crash. It doesn't matter which components you specify. Combining any components works pretty much as expected. For example doing `.left(5).right(5)` will leave 5 pixels on the left and right side. The width will be calculated automatically. \

## Margin and padding
There are also methods for margin and padding, but you usually won't need them.


