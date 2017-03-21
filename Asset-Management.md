[[images/gp-banner.jpg]]

GitPitch slideshow presentations often rely on visual assets such as architecture diagrams, charts, background images, logos and in some cases even video. With the exception of video, these are the same types of assets often found within traditional Git **README** and **Wikis**.

However it is important to understand that GitHub, GitLab and Bitbucket are not designed or intended to be used as CDNs for binary assets, especially large assets such as video.

If your GitPitch slideshow presentation has a dependency on large binary assets we *strongly encourage* linking to your assets hosted on dedicated file hosting services, such as [Dropbox](https://www.dropbox.com/), [Box](https://www.box.com/), [iCloud](http://www.apple.com/ie/icloud/), or video hosting services such as [YouTube](https://youtube.com) or [Vimeo](https://vimeo.com).

You might also want to consider using dedicated CDN services for your images and videos such as [Amazon CloudFront](https://aws.amazon.com/cloudfront/) or [Cloudinary](http://cloudinary.com/) that offer generous free plans at the time of writing. 

Regardless of where you host your assets we recommend using `size optimized` assets for use on the Web, such as compressed, lossless image formats etc. To help you do just that we have released a simple command line tool on GitHub called the `asset-optimizer` which you can use to quickly optimize all of your slideshow presentation assets.

The `asset-optimizer` tool is documented and available [here](https://github.com/gitpitch/asset-optimizer). Alternatively, check out the excellent `png` and `jpeg` image compression service at [tinypng.com](https://tinypng.com).
