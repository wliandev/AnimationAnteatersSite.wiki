## Hosting Images on Imgur.com

Github will host a project page up to 1 GB for free. Animationanteaters.com is and should stay a small website intended to be more like a billboard/portfolio than a blog. Try to be conservative about making posts/pages. However, there are no major restrictions on how many posts or pages you can make because the main way you can conserve space is to host website images on Imgur.com instead of hosting them locally. The website's galleries and banners make up the bulk of the website's size. 

You can check the /AnimationAnteaters/ folder size by right-clicking and viewing its Properties. Looking through /AnimationAnteaters/, you may notice that the only images hosted locally in /assets/img/ are the favicons. This is to make editing them easier.

Upload website images to the Animation Anteaters Imgur account and add them to the appropriate album. Gallery images go into their year's album, and banners/widgets go into the Website album. 

The links that appear when you click on an image from the Imgur's Images page will be very important in the next few sections. 

![Picture of imgur links][imgur links]

In _config.yml and under site settings, I changed urlimg to:
> urlimg: 'https://i.imgur.com/'

Now throughout the website files, images just need to be specified like this:
> w7TNLVX.png

This is the end of the direct link on Imgur. The template finds the image by plugging this to the end of the urlimg link you specified in _config.yml.

## Gallery Thumbnails

To use a gallery you need a thumbnail and a big image. Upload the big image to Imgur. Imgur has a thumbnail version of images at directlinkb.jpg. Explore image sizes below the direct links, and see how the direct links change. Usually, a letter or two (like b for big square), is added to the end. 

We use this in _includes/gallery like so:

> {% capture thumb_url %}{{split_url[0]}}b.{{split_url[1]}}{% endcapture %}

[imgur links]: https://i.imgur.com/8RKrHy1.png