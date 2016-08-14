`Builder` class for `SwapLoadingRenderer` objects. Provides a convenient way to set the various fields of a `SwapLoadingRenderer`. <br/>
Example:
```java
LoadingRenderer loadingRenderer = new SwapLoadingRenderer.Builder(this)
        .setWidth((int) DensityUtil.dip2px(this, 150))
        .setHeight((int) DensityUtil.dip2px(this, 40))
        .setColors(new int[] {Color.GRAY, Color.CYAN})
        .setBallRadius(DensityUtil.dip2px(this, 10))
        .setBallCount(5)
        .setBallMoveXOffsets(DensityUtil.dip2px(this, 20))
        .setBallQuadCoefficient(0.04f)
        .setDuration(4000)
        .build();
```
### setWidth
public `Builder` setWidth(int width) <br/><br/>
Sets the width in px of the `LoadingDrawable` which apply this `LoadingRenderer`.

### setHeight
public `Builder` setHeight(int height) <br/><br/>
Sets the height in px of the `LoadingDrawable` which apply this `LoadingRenderer`.

### setDuration
public `Builder` setDuration(int duration) <br/><br/>
The length of the animation, in milliseconds. If this value is negative or zero will be ignored.

### setStrokeWidth
public `Builder` setStrokeWidth(int strokeWidth) <br/><br/>
Sets the stroke width in px of these hollow rings. If this value is negative or zero will be ignored. 

### setBallRadius
public `Builder` setBallRadius(int ballRadius) <br/><br/>
Sets the radius in px of these balls. If this value is negative or zero will be ignored. 

### setBallInterval
public `Builder` setBallInterval(int ballInterval) <br/><br/>
Sets the distance in px of between these balls. If this value is negative or zero will be ignored. 

### setBallCount
public `Builder` setBallCount(int ballCount) <br/><br/>
Sets the count of these balls. If this value is negative or zero will be ignored. 

### setColor
public `Builder` setColor(int color) <br/><br/>
Sets the color of these balls. If this value is zero will be ignored. 