[[images/gp-banner.jpg]]

There are three ways to embed code within a GitPitch slideshow presentation:

1. Use Markdown Code Blocks
1. Use GitPitch [GIST Slides](Gist-Slides)
1. Use GitPitch [Image Slides](Image-Slides)

This page introduces Markdown code blocks for GitPitch developers. The [GitHub Help](https://help.github.com/articles/creating-and-highlighting-code-blocks/) explains the basic creation of code blocks in markdown. The end result will look something like this:

```Javascript
// jQuery
$('button').click(function(){
    $('h1, h2, p').addClass('blue')
    $('div').removeClass('important')
    $('h3').toggleClass('error')
    $('#foo').attr('alt', 'Lorem Ipsum')
});
```

Code syntax highlighting is enabled by default for all Markdown code blocks within GitPitch presentations. GitPitch syntax highlighting is powered by [highlight.js](https://highlightjs.org/) which offers support for 162 languages and 74 distinct visual styles.

The default highlighting style used by GitPitch for dark-themed presentations is `github-gist`, and for light-themed presentations it's `hybrid`. However, a GitPitch developer can override this default and customize the syntax highlighting style for any presentation. See the [Highlight Setting](Highlight-Setting) page for further details. 


 

