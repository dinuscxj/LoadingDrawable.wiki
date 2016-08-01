Builder class for MaterialLoadingRenderer objects. Provides a convenient way to set the various fields of a MaterialLoadingRenderer. <br/>
Example:
```java
LoadingRenderer loadingRenderer = new MaterialLoadingRenderer.Builder(this)
        .setWidth((int) DensityUtil.dip2px(this, 50))
        .setHeight((int) DensityUtil.dip2px(this, 50))
        .setCenterRadius((int) DensityUtil.dip2px(this, 10))
        .setStrokeWidth((int) DensityUtil.dip2px(this, 4))
        .setColors(new int[]{Color.GRAY, Color.RED, Color.GREEN})
        .build();    
```
### setWidth
public Builder setWidth(int width) <br/><br/>
Sets the width of the LoadingDrawable which applys the LoadingRenderer.
### setHeight
public Builder setHeight(int height) <br/><br/>
Sets the height of the LoadingDrawable which applys the LoadingRenderer.
### setStrokeWidth
public Builder setStrokeWidth(int strokeWidth)

### setCenterRadius
public Builder setCenterRadius(int centerRadius)

### setColors
public Builder setColors(int[] colors)