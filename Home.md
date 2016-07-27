LoadingDrawable is a cool animation loading library. The project uses the strategy mode, 
LoadingRenderer responsible for the relevant measurements and draw.

### LoadingDrawable is Lightweight and Efficiency

LoadingDrawable tries to be very lightweight and Efficiency. Unlike a View, LoadingDrawable does not have any facility to receive events or otherwise interact with the user. Besides, LoadingDrawable without aggressive API, there is no dependence on the container, easy to configure, easy to universal, high rendering efficiency. And I will try to optimize the memory consumption of LoadingDrawable.

### LoadingDrawable Libraries

The following content show a brief overview of LoadingDrawable
* It can be used as the background of View or content of ImageView
* LoadingView(extends ImageView) easy to use with LoadingRenderer. E.g: mLoadingView.setLoadingRenderer(loadingRenderer)
* LoadingRenderer is used for measuring and drawing the LoadingDrawable. note:
LoadingRenderer is the core
* LoadingRenderer only can be created by their builder. 

