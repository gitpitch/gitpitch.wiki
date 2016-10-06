The [Image Slides](https://github.com/gitpitch/gitpitch/wiki/Image-Slides) section of this Wiki introduced techniques for working with both [inline](https://github.com/gitpitch/gitpitch/wiki/Image-Slides#inline) and [background](https://github.com/gitpitch/gitpitch/wiki/Image-Slides#background) images in GitPitch slideshow presentations.

Background images are also a very effective tool for presenting sequences of images to demonstrate workflows or simple animations. For example, assume you have a series of 5 images: `img00.png`, `img01.png`...`img04.png`. These images combined in order, describe a workflow or animation for your presentation.  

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

> The use of the `data-background-transition=none` comment fragment ensures that the transition between each image in your workflow occurs seamlessly, without screen flicker or other distractions.

Note, you can also achieve a similar result using a sequence of [inline](https://github.com/gitpitch/gitpitch/wiki/Image-Slides#inline) images:

```
#HSLIDE

## Introducing Workflow

#VSLIDE
<!-- .slide: data-background-transition="none" -->
![0](image=assets/img0.png)
#VSLIDE
<!-- .slide: data-background-transition="none" -->
![1](image=assets/img1.png)
#VSLIDE
<!-- .slide: data-background-transition="none" -->
![2](image=assets/img2.png)
#VSLIDE
<!-- .slide: data-background-transition="none" -->
![3](image=assets/img3.png)
#VSLIDE
<!-- .slide: data-background-transition="none" -->
![4](image=assets/img4.png)
```

There are a number of advantages to using [background](https://github.com/gitpitch/gitpitch/wiki/Image-Slides#background) over [inline](https://github.com/gitpitch/gitpitch/wiki/Image-Slides#inline) images:

1. The background image approach uses more concise Markdown syntax.
1. The background image approach renders images larger, fullscreen.

That said, always use the approach that best meets the needs of your specific presentation.

> It is recommended to set the `background-size` [configuration property](https://github.com/gitpitch/gitpitch/wiki/Background-Setting#background-image-scaling) in your **PITCHME.yaml** to a value of `cover` when rendering image based workflows.


 
