`Builder` class for `WhorlLoadingRenderer` objects. Provides a convenient way to set the various fields of a `WhorlLoadingRenderer`. <br/>
Example:
```java
LoadingRenderer loadingRenderer = new WhorlLoadingRenderer.Builder(this)
        .setWidth((int) DensityUtil.dip2px(this, 50))
        .setHeight((int) DensityUtil.dip2px(this, 50))
        .setCenterRadius((int) DensityUtil.dip2px(this, 10))
        .setStrokeWidth((int) DensityUtil.dip2px(this, 4))
        .setDuration(1333)
        .setColors(new int[]{Color.GREEN, Color.RED, Color.GRAY})
        .build();   
```
### setWidth
public `Builder` setWidth(int width) <br/><br/>
Sets the width in px of the `LoadingDrawable` which apply this `LoadingRenderer`.

### setHeight
public `Builder` setHeight(int height) <br/><br/>
Sets the height in px of the `LoadingDrawable` which apply this `LoadingRenderer`.

### setStrokeWidth
public `Builder` setStrokeWidth(int strokeWidth) <br/><br/>
Sets the stroke width of the progress spinner in pixels.

### setCenterRadius
public `Builder` setCenterRadius(int centerRadius) <br/><br/>
Sets the inner radius in px of the circle the progress spinner arc traces.

### setDuration
public `Builder` setDuration(int duration) <br/><br/>
The length of the animation, in milliseconds. If this value is negative or zero will be ignored.

### setColors
public `Builder` setColors(int colors) <br/><br/>
Sets the colors the progress spinner nest between.
