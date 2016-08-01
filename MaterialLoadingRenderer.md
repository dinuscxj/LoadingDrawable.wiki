This page shows the builder you can use to create the MaterialLoadingRenderer. <br/>
E.g:
```java
LoadingRenderer loadingRenderer = new MaterialLoadingRenderer.Builder(this)
                .setWidth((int) DensityUtil.dip2px(this, 50))
                .setHeight((int) DensityUtil.dip2px(this, 50))
                .setCenterRadius((int) DensityUtil.dip2px(this, 10))
                .setStrokeWidth((int) DensityUtil.dip2px(this, 4))
                .setColors(new int[] {Color.GRAY, Color.RED, Color.GREEN})
                .build();
```