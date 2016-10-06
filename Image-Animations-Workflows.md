The [Image Slides](https://github.com/gitpitch/gitpitch/wiki/Image-Slides) section of this Wiki introduced techniques for working with both [inline](https://github.com/gitpitch/gitpitch/wiki/Image-Slides#inline) and [background](https://github.com/gitpitch/gitpitch/wiki/Image-Slides#background) images.

Background images are also a very effective tool for presenting sequences of images to demonstrate workflows or simple animations. For example, assume you have a series of 5 images, `img00.png`, `img01.png`...`img04.png`, that combined in order, describe a workflow or animation for your presentation.  

The most succinct and effective way to present this image-based workflow in a GitPitch presentation is to use a series of [background](https://github.com/gitpitch/gitpitch/wiki/Image-Slides#background) images as follows:

```
#HSLIDE

## Introducing Workflow

#VSLIDE?image=assets/img0.png
<!-- .slide: data-background-transition="none" -->
#VSLIDE?image=assets/img1.png
<!-- .slide: data-background-transition="none" -->
#VSLIDE?image=assets/img2.png
<!-- .slide: data-background-transition="none" -->
#VSLIDE?image=assets/img3.png
<!-- .slide: data-background-transition="none" -->
#VSLIDE?image=assets/img4.png
<!-- .slide: data-background-transition="none" -->
```

> The use of the `data-background-transition=none` comment fragment ensures that the transition between each image in your workflow occurs without screen flicker or delay.
 